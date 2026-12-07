# Alternatif: kernel proyek di VM Linux dengan GRUB

Proyek ini diuji di Ubuntu WSL 2, dengan panduan di [kernel-wsl.md](kernel-wsl.md). Dokumen ini adalah alternatif bila memakai **mesin virtual** (VMware Workstation, VirtualBox, atau KVM) yang boot lewat GRUB.

Jangan membangun dan mem-boot kernel uji di mesin utama. Di VM, kernel yang gagal boot tidak mengganggu sistem kerja dan bisa dipulihkan dari snapshot.

## Spesifikasi VM yang disarankan

| Komponen | Nilai |
| --- | --- |
| Hypervisor | VMware Workstation, VirtualBox 7.x, atau KVM |
| Distribusi | Ubuntu 24.04 LTS atau lebih baru, x86-64 |
| vCPU | Minimal 4 inti |
| RAM | Minimal 8 GB |
| Disk kosong | Minimal 40 GB (build memakai sekitar 25 sampai 30 GB) |
| Akun | Punya akses sudo |

Waktu compile sekitar 30 sampai 90 menit, tergantung jumlah inti. **Buat snapshot VM sebelum reboot ke kernel baru.**

## 1. Pasang paket build

```bash
sudo apt update
sudo apt install -y build-essential libncurses-dev bison flex libssl-dev \
  libelf-dev dwarves bc rsync zstd cpio kmod fakeroot git zip
```

## 2. Unduh source kernel

Pakai versi yang sama atau dekat dengan kernel yang sedang berjalan agar konfigurasi distro bisa dipakai ulang:

```bash
uname -r
```

Contoh di bawah memakai 6.8.12. Ganti dengan versi yang sesuai.

```bash
mkdir -p ~/kernel && cd ~/kernel
curl -LO https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.8.12.tar.xz
tar -xf linux-6.8.12.tar.xz
```

Catat URL dan versi yang diunduh. Nilai ini nanti diisi ke `KERNEL_SOURCE` di `docs/kernel-env.txt`.

## 3. Pasang syscall ts_mark

Dari folder proyek:

```bash
bash kernel/patches/apply-ts-mark.sh ~/kernel/linux-6.8.12
```

Pada kernel 6.7 ke atas, nomor 454 sudah dipakai syscall lain, jadi skrip otomatis memilih nomor kosong berikutnya (misalnya 462 untuk 6.8) dan memperbarui `include/ts_syscall.h`. Commit perubahan nomor itu dan build ulang aplikasi setelah boot ke kernel baru.

Source dari tarball bukan repository git, sehingga skrip tidak bisa membuat file patch. Jika ingin membuat patch, jadikan source sebagai repository git **sebelum** menjalankan skrip:

```bash
cd ~/kernel/linux-6.8.12
git init -q && git add -A && git commit -qm "source asli"
cd -   # kembali ke folder proyek
bash kernel/patches/apply-ts-mark.sh ~/kernel/linux-6.8.12
```

## 4. Konfigurasi

Mulai dari konfigurasi distro yang sudah terbukti bisa boot:

```bash
cd ~/kernel/linux-6.8.12
cp /boot/config-"$(uname -r)" .config
make olddefconfig
```

Matikan info debug dan kunci tanda tangan modul bawaan Ubuntu agar build lebih cepat dan tidak meminta kunci yang tidak tersedia:

```bash
scripts/config --disable DEBUG_INFO
scripts/config --disable DEBUG_INFO_DWARF5
scripts/config --disable SYSTEM_TRUSTED_KEYS
scripts/config --disable MODULE_SIG_KEY
scripts/config --set-str SYSTEM_TRUSTED_KEYS ""
scripts/config --set-str MODULE_SIG_KEY ""
scripts/config --set-str LOCALVERSION "-tsmark"
```

## 5. Compile dan pasang

```bash
make -j"$(nproc)"
nm vmlinux | grep -w __x64_sys_ts_mark   # harus muncul satu baris
sudo make modules_install
sudo make install
sudo update-grub
```

Reboot, buka menu GRUB (**Advanced options for Ubuntu**), lalu pilih kernel berakhiran `-tsmark`. Setelah masuk:

```bash
uname -r
```

Lanjutkan ke [verifikasi syscall](kernel-syscall.md#memverifikasi-syscall).

## Jika kernel baru gagal boot

1. Tahan Shift (BIOS) atau tekan Esc (UEFI) saat VM menyala untuk membuka GRUB.
2. Pilih **Advanced options**, lalu kernel lama.
3. Setelah masuk, hapus kernel bermasalah:

```bash
sudo apt remove --purge linux-image-<versi-gagal>   # untuk kernel dari paket
sudo update-grub
```

Untuk kernel hasil `make install`, hapus file `/boot/vmlinuz-<versi>`, `/boot/initrd.img-<versi>`, dan `/boot/config-<versi>`, lalu `sudo update-grub`.

Jika VM tetap tidak bisa masuk, pulihkan snapshot yang dibuat sebelum reboot.
