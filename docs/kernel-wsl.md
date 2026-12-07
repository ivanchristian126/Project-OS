# Memasang kernel proyek di WSL 2

Panduan ini membangun kernel WSL 2 yang sudah ditambah syscall `ts_mark`, lalu membuat Ubuntu WSL mem-boot kernel tersebut. Cukup dilakukan **sekali per komputer**.

| Hal | Keterangan |
| --- | --- |
| Source kernel | [Microsoft WSL2-Linux-Kernel, tag linux-msft-wsl-6.6.87.2](https://github.com/microsoft/WSL2-Linux-Kernel/tree/linux-msft-wsl-6.6.87.2) |
| Hasil akhir | `uname -r` menampilkan `6.6.87.2-microsoft-standard-WSL2-tsmark+` |
| Waktu | Sekitar 20 sampai 60 menit, kebanyakan di tahap compile |
| Ruang disk | Sekitar 15 sampai 20 GB di filesystem Ubuntu |

## 0. Cek apakah sudah terpasang

Ubuntu:

```bash
uname -r
```

Jika sudah berakhiran `-tsmark+`, langkah di bawah tidak perlu diulang. Langsung ke [verifikasi syscall](kernel-syscall.md#memverifikasi-syscall).

## 1. Pasang paket build

Ubuntu:

```bash
sudo apt update
sudo apt install -y build-essential git flex bison dwarves libssl-dev libelf-dev \
  bc cpio qemu-utils rsync kmod zip
```

## 2. Ambil source kernel dan pasang syscall

Jalankan dari **folder proyek** (yang berisi `build.sh`). Source kernel sengaja disimpan di home Ubuntu, bukan di `/mnt/c`, karena build di folder Windows jauh lebih lambat dan bisa gagal.

```bash
project_dir="$PWD"
tree="$HOME/kernel/wsl-6.6.87.2"
mkdir -p "$HOME/kernel"
git clone --depth 1 --branch linux-msft-wsl-6.6.87.2 \
  https://github.com/microsoft/WSL2-Linux-Kernel.git "$tree"
bash "$project_dir/kernel/patches/apply-ts-mark.sh" "$tree"
git -C "$tree" diff --cached --stat
```

Yang dilakukan skrip `apply-ts-mark.sh`:

1. Menyalin `kernel/ts_mark.c` ke source kernel.
2. Mendaftarkan `ts_mark` ke tabel syscall (nomor 454 untuk source ini).
3. Menambah prototipe ke `include/linux/syscalls.h` dan `ts_mark.o` ke `kernel/Makefile`.
4. Menyamakan nomor di `include/ts_syscall.h` milik aplikasi.
5. Menulis ulang [kernel/patches/0001-add-ts_mark-syscall.patch](../kernel/patches/0001-add-ts_mark-syscall.patch).

Cek: keluaran `diff --stat` harus menampilkan **4 file** yang berubah.

## 3. Compile kernel

```bash
cd "$tree"
cp Microsoft/config-wsl .config
./scripts/config --set-str LOCALVERSION "-microsoft-standard-WSL2-tsmark"
make olddefconfig
make -j"$(nproc)"
```

Akhiran `-tsmark` pada `LOCALVERSION` itulah yang membuat kernel ini mudah dikenali di `uname -r`.

Jika compile berhenti dengan salah satu error berikut (biasa terjadi pada GCC versi baru), jalankan perbaikannya dari folder source kernel lalu ulangi `make -j"$(nproc)"`:

- Error `libbpf.c: assignment discards 'const' qualifier` di `resolve_full_path`:
  ```bash
  sed -i '/^static int resolve_full_path(/,/^}/s/^\([[:space:]]*\)char \*next_path;$/\1const char *next_path;/' tools/lib/bpf/libbpf.c
  ```
- Error `cannot use keyword 'false' as enumeration constant` saat membangun `wakemain.c`:
  ```bash
  sed -i 's/^REALMODE_CFLAGS += -ffreestanding$/REALMODE_CFLAGS += -ffreestanding -std=gnu11/' arch/x86/Makefile
  ```

Cek hasil compile:

```bash
make -s kernelrelease                    # 6.6.87.2-microsoft-standard-WSL2-tsmark+
ls -lh arch/x86/boot/bzImage             # file image kernel harus ada
nm vmlinux | grep -w __x64_sys_ts_mark   # harus muncul satu baris
```

Jika baris terakhir kosong, syscall tidak ikut terkompilasi. Ulangi langkah 2.

## 4. Salin kernel dan modul ke Windows

Contoh di bawah memakai profil Windows `chris`. Ganti dengan nama folder profil Windows milikmu (lihat `C:\Users\`).

```bash
dest="/mnt/c/Users/chris/wsl-kernels/tsmark"
mkdir -p "$dest"
make INSTALL_MOD_PATH="$PWD/modules" modules_install
sudo bash Microsoft/scripts/gen_modules_vhdx.sh "$PWD/modules" \
  "$(make -s kernelrelease)" "$dest/modules.vhdx"
cp arch/x86/boot/bzImage "$dest/bzImage"
```

Skrip `gen_modules_vhdx.sh` menolak menimpa file. Jika `modules.vhdx` sudah ada dari percobaan sebelumnya, hapus dulu file itu.

## 5. Arahkan WSL ke kernel baru

PowerShell:

```powershell
notepad "$env:USERPROFILE\.wslconfig"
```

Isi atau tambahkan ke bagian `[wsl2]`:

```ini
[wsl2]
kernel=C:\\Users\\chris\\wsl-kernels\\tsmark\\bzImage
kernelModules=C:\\Users\\chris\\wsl-kernels\\tsmark\\modules.vhdx
```

Garis miring terbalik memang ditulis dobel (`\\`). Simpan pekerjaan di semua distro WSL, lalu restart WSL dari PowerShell:

```powershell
wsl --shutdown
wsl -d Ubuntu
```

Pengaturan `.wslconfig` berlaku untuk **semua distro WSL 2** di komputer tersebut.

## 6. Pastikan kernel baru aktif

Ubuntu:

```bash
uname -r
```

Hasil yang benar: `6.6.87.2-microsoft-standard-WSL2-tsmark+`. Lanjutkan ke [verifikasi syscall](kernel-syscall.md#memverifikasi-syscall).

Jika masih tampil kernel bawaan (tanpa `-tsmark`), periksa lagi path di `.wslconfig`, pastikan file `bzImage` ada di lokasi itu, lalu ulangi `wsl --shutdown`.

## Build ulang setelah mengubah kode syscall

Source kernel sudah tersimpan di `$HOME/kernel/wsl-6.6.87.2`, jadi cukup:

1. Jalankan lagi `apply-ts-mark.sh` dari folder proyek (langkah 2, tanpa `git clone`).
2. `cd "$tree" && make -j"$(nproc)"`. Compile kedua jauh lebih cepat.
3. Ulangi langkah 4 sampai 6. Hapus `modules.vhdx` lama sebelum membuat yang baru.

## Kembali ke kernel bawaan

Hapus baris `kernel=` dan `kernelModules=` dari `.wslconfig` (atau kembalikan nilai lama), lalu jalankan `wsl --shutdown` di PowerShell.
