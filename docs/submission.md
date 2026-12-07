# Daftar Periksa Pengumpulan

Ketentuan tugas: kumpulkan **kode, executable, dan video** dalam satu file zip ke Binusmaya. Jika ukurannya melebihi batas, unggah ke OneDrive kampus dan lampirkan link-nya.

Semua perintah dijalankan dari folder proyek di Ubuntu yang sudah boot ke kernel proyek (`uname -r` berakhiran `-tsmark+`). Untuk penyiapan kernel, lihat [kernel-wsl.md](kernel-wsl.md).

## 1. Pastikan build dan uji lulus

```bash
bash build.sh -B all syscall-test
make check
./build/ts_mark_test
```

Harus muncul `14 dari 14 skenario lulus` dan `Semua pemeriksaan syscall lulus.` Jika ada `FAIL` atau `GAGAL`, perbaiki dulu sebelum lanjut.

## 2. Perbarui bukti hasil eksekusi

```bash
bash scripts/collect-env.sh   # versi kernel, distro, compiler -> docs/kernel-env.txt
bash scripts/run_report.sh    # hasil eksekusi nyata -> docs/report.md
```

Periksa `docs/report.md`: baris `Kernel` harus berakhiran `-tsmark+`, dan di setiap skenario `Giliran tercatat kernel` sama dengan `Total pergantian giliran`.

Commit kedua file tersebut.

## 3. Buat paket kode dan executable

```bash
bash scripts/package.sh
```

Skrip membangun ulang dari awal, menjalankan semua uji, lalu membuat:

- `dist/time-sharing-system-<versi>-<tanggal>.zip`
- `dist/time-sharing-system-<versi>-<tanggal>.tar.gz`

Skrip menolak membuat paket bila ada uji yang gagal atau laporan belum diisi. File `.zip` hanya dibuat bila perintah `zip` terpasang (`sudo apt install zip`).

Isi paket:

| Bagian | Keterangan |
| --- | --- |
| `include/`, `src/` | Kode sumber aplikasi |
| `kernel/` | Kode syscall, skrip patch, file patch, program uji syscall |
| `tests/`, `scripts/` | Uji unit, uji skenario, skrip pendukung |
| `docs/` | Dokumentasi, catatan lingkungan, laporan hasil |
| `build/timesharing` | Executable aplikasi |
| `build/ts_mark_test` | Executable uji syscall |
| `Makefile`, `build.sh`, `README.md` | Build automation dan panduan |

## 4. Rekam video

Ikuti [demo-script.md](demo-script.md). Durasi 5 sampai 10 menit, berisi demo program dan penjelasan cara kerja kode.

## 5. Gabungkan video ke zip

Paket dari `package.sh` belum berisi video. Salin video ke folder `dist`, lalu tambahkan ke zip. Contoh bila video bernama `demo.mp4`:

```bash
cp "/mnt/c/Users/chris/Videos/demo.mp4" dist/
cd dist
zip time-sharing-system-*.zip demo.mp4
unzip -l time-sharing-system-*.zip | tail -5
cd ..
```

Jika zip terlalu besar untuk Binusmaya, unggah video ke OneDrive kampus, lalu sertakan link-nya saat mengumpulkan (misalnya di kolom komentar atau file `video-link.txt` di dalam zip).

Folder `dist/` tidak ikut ke Git, jadi file zip hasilnya aman berada di sana.

## 6. Formulir deklarasi AI

Dokumen AoL menyertakan **Artificial Intelligence Use Declaration Form**. Isi sesuai penggunaan AI yang sebenarnya dan kumpulkan bersama tugas. Konfirmasikan ke dosen bila ragu tentang tipe penggunaan AI yang berlaku.

## Pemeriksaan terakhir

- [ ] `make check` lulus 14 dari 14
- [ ] `./build/ts_mark_test` lulus pada kernel proyek
- [ ] `docs/report.md` dibuat ulang di kernel proyek dan sudah di-commit
- [ ] `docs/kernel-env.txt` berisi versi kernel dan compiler, sudah di-commit
- [ ] Tidak ada proses tertinggal setelah Ctrl+C (`ps -ef | grep '[t]imesharing'` kosong)
- [ ] Video 5 sampai 10 menit, ada demo dan penjelasan kode
- [ ] Zip berisi kode, executable, dan video (atau link OneDrive)
- [ ] Paket dibuat ulang setelah commit terakhir
- [ ] Formulir deklarasi AI sudah diisi
