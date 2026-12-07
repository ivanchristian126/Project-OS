# Time Sharing System

Simulasi *time sharing* dengan algoritma **Round Robin**, ditulis dalam bahasa C untuk Linux. Proyek AoL mata kuliah Operating Systems (COMP6697).

Program membuat beberapa proses anak sungguhan dengan `fork()`, lalu memberi setiap proses giliran CPU selama satu *quantum*. Pergantian giliran diatur dengan **signal dan timer**: timer mengirim `SIGALRM` saat quantum habis, proses yang sedang jalan dihentikan dengan `SIGSTOP`, lalu proses berikutnya dilanjutkan dengan `SIGCONT`.

Proyek ini juga menambahkan **system call baru bernama `ts_mark` ke kernel Linux**. Setiap kali giliran berganti, program memanggil `ts_mark` sehingga kernel ikut mencatat PID dan jatah waktu giliran tersebut.

## Daftar isi

1. [Cara kerja singkat](#cara-kerja-singkat)
2. [Kesesuaian dengan tugas](#kesesuaian-dengan-tugas)
3. [Struktur proyek](#struktur-proyek)
4. [Menjalankan dengan cepat](#menjalankan-dengan-cepat)
5. [Instalasi dari awal](#instalasi-dari-awal)
6. [Opsi program](#opsi-program)
7. [Membaca hasil simulasi](#membaca-hasil-simulasi)
8. [Pengujian](#pengujian)
9. [Membuat paket pengumpulan](#membuat-paket-pengumpulan)
10. [Masalah yang sering muncul](#masalah-yang-sering-muncul)
11. [Dokumentasi lain](#dokumentasi-lain)

## Cara kerja singkat

```text
timesharing (proses induk, berperan sebagai scheduler)

 1. fork() sebanyak N proses anak   -> tiap anak langsung raise(SIGSTOP), menunggu giliran
 2. ambil proses terdepan dari antrean Round Robin
 3. ts_mark(pid, jatah)             -> kernel mencatat giliran (terlihat di dmesg)
 4. kill(pid, SIGCONT)              -> proses anak mulai/lanjut bekerja
 5. timer_settime(quantum)          -> timer akan mengirim SIGALRM saat quantum habis
 6. sigsuspend() menunggu salah satu signal:
       SIGALRM  = quantum habis
       SIGCHLD  = proses anak selesai
       SIGINT   = pengguna menekan Ctrl+C
 7. kill(pid, SIGSTOP)              -> proses anak dihentikan
 8. belum selesai -> kembali ke ekor antrean
    sudah selesai -> dicatat dan keluar dari antrean
 9. ulangi dari langkah 2 sampai antrean kosong, lalu tampilkan laporan
```

Setiap proses anak menjalankan beban hitung sintetis sampai waktu CPU miliknya mencapai nilai `--workload`. Waktu CPU tidak bertambah saat proses sedang di-`SIGSTOP`, jadi proses hanya maju ketika sedang mendapat giliran.

## Kesesuaian dengan tugas

| Ketentuan tugas | Cara proyek memenuhinya |
| --- | --- |
| Install Linux | Ubuntu di WSL 2, dengan kernel yang dibangun ulang sendiri (alternatif VM: VMware/VirtualBox) |
| Install compiler C | GCC, dibangun lewat `build.sh` dan `Makefile` |
| Time sharing dengan signal dan timer | POSIX timer (`timer_create`) + `SIGALRM`, `SIGSTOP`, `SIGCONT`, `SIGCHLD`, `SIGINT` |
| System call terintegrasi ke kernel (rubrik 2) | Syscall baru `ts_mark` nomor 454, dipasang lewat patch ke source kernel WSL 6.6.87.2 |
| Kode, executable, dan video | `scripts/package.sh` membuat zip berisi kode dan executable; panduan video di [docs/demo-script.md](docs/demo-script.md) |

## Struktur proyek

| Lokasi | Isi |
| --- | --- |
| `src/main.c` | Alur utama: membuat proses, loop Round Robin, laporan akhir |
| `src/scheduler/` | `process_queue.c` (antrean FIFO sirkular) dan `round_robin.c` (aturan giliran) |
| `src/runtime/runtime_signals.c` | Handler signal, timer quantum, `SIGSTOP`/`SIGCONT` |
| `src/runtime/worker.c` | Membuat proses anak, beban kerja, pembersihan proses |
| `src/kernel_bridge/kernel_bridge.c` | Pemanggil syscall `ts_mark` dari aplikasi |
| `src/cli.c` | Membaca opsi terminal atau input interaktif |
| `include/` | Header semua modul; nomor syscall ada di `include/ts_syscall.h` |
| `kernel/ts_mark.c` | Kode syscall `ts_mark` yang dipasang ke kernel |
| `kernel/patches/` | Skrip pemasang syscall dan file patch kernel |
| `kernel/tests/ts_mark_test.c` | Program uji syscall |
| `tests/` | Uji unit dan uji skenario (`make check`) |
| `scripts/` | Catatan lingkungan, laporan hasil, paket pengumpulan |
| `docs/` | Panduan kernel, penjelasan syscall, laporan hasil, naskah video |
| `build.sh`, `Makefile` | Build automation |

## Menjalankan dengan cepat

Bagian ini untuk komputer yang **sudah** memakai kernel proyek. Cek dulu di terminal Ubuntu:

```bash
uname -r
```

Jika hasilnya berakhiran `-tsmark+` (contoh: `6.6.87.2-microsoft-standard-WSL2-tsmark+`), jalankan dari folder proyek:

```bash
bash build.sh -B all syscall-test
./build/ts_mark_test
./build/timesharing -p 3 -q 50 -w 200
```

Hasil yang benar:

- `ts_mark_test` diakhiri `Semua pemeriksaan syscall lulus.`
- Laporan simulasi menunjukkan `Proses selesai: 3 dari 3`, `Proses gagal: 0`
- `Giliran tercatat kernel` sama dengan `Total pergantian giliran`

Jika `uname -r` tidak berakhiran `-tsmark+`, ikuti [Instalasi dari awal](#instalasi-dari-awal).

## Instalasi dari awal

Kebutuhan: Windows 11 x86-64 (Intel/AMD), koneksi internet, akses Administrator, dan ruang disk kosong sekitar 20 GB untuk build kernel.

Perintah ditandai sesuai tempat menjalankannya: **PowerShell** (Windows) atau **Ubuntu** (terminal Linux).

### 1. Pasang Ubuntu di WSL 2

PowerShell sebagai Administrator:

```powershell
wsl --install -d Ubuntu
```

Restart Windows bila diminta, buka **Ubuntu** dari Start menu, lalu buat username dan password Linux. Saat mengetik password, karakternya memang tidak tampil.

Pastikan Ubuntu memakai WSL versi 2:

```powershell
wsl -l -v
```

Kolom VERSION harus **2**. Jika masih 1, jalankan `wsl --set-version Ubuntu 2`.

### 2. Pasang compiler dan ambil proyek

Ubuntu:

```bash
sudo apt update && sudo apt install -y git build-essential zip
cd ~
git clone https://github.com/ivanchristian126/Project-OS.git
cd ~/Project-OS
```

Jika proyek sudah ada di folder Windows, masuk lewat `/mnt/c/...` dan beri tanda kutip bila path memuat spasi, misalnya:

```bash
cd "/mnt/c/Users/chris/Documents/Project Cawu 6/OS"
```

### 3. Pasang kernel yang memiliki syscall ts_mark

Ikuti [docs/kernel-wsl.md](docs/kernel-wsl.md). Ringkasnya: unduh source kernel WSL, pasang syscall dengan `kernel/patches/apply-ts-mark.sh`, compile, lalu arahkan WSL ke kernel baru lewat `.wslconfig`. Proses compile memakan waktu sekitar 20 sampai 60 menit.

Langkah ini cukup dilakukan sekali per komputer. Kalau memakai VM (VMware/VirtualBox) dengan GRUB, gunakan [docs/kernel-setup.md](docs/kernel-setup.md).

### 4. Build dan jalankan

Setelah `uname -r` berakhiran `-tsmark+`, lanjutkan ke [Menjalankan dengan cepat](#menjalankan-dengan-cepat).

## Opsi program

Tanpa opsi, program menanyakan konfigurasi lewat terminal. Tekan Enter untuk memakai nilai bawaan.

```bash
./build/timesharing
```

Dengan opsi:

| Opsi | Fungsi | Rentang | Bawaan |
| --- | --- | --- | --- |
| `-p`, `--processes` | Jumlah proses anak | 1–16 | 3 |
| `-q`, `--quantum` | Jatah waktu per giliran (ms) | 10–2000 | 100 |
| `-w`, `--workload` | Beban waktu CPU tiap proses (ms) | 50–10000 | 500 |
| `-h`, `--help` | Tampilkan bantuan | | |
| `-v`, `--version` | Tampilkan versi | | |

Tekan **Ctrl+C** untuk menghentikan simulasi lebih awal. Semua proses anak tetap dibersihkan.

Kode keluar (cek dengan `echo $?`): `0` sukses, `1` gagal saat berjalan, `2` input tidak valid, `130` dihentikan dengan Ctrl+C.

## Membaca hasil simulasi

Contoh dari `./build/timesharing -p 3 -q 50 -w 200` pada kernel proyek:

```text
Fitur kernel: syscall ts_mark nomor 454 tersedia
3 proses anak dibuat, penjadwalan Round Robin dimulai.
Giliran 1: proses 1 (pid 1369) jatah 50 ms, sisa 200 ms
    [worker 1] pid 1369 mulai, beban 200 ms
    [worker 1] pid 1369 progres 20%
Giliran 2: proses 2 (pid 1370) jatah 50 ms, sisa 200 ms
...
Giliran 10: proses 1 (pid 1369) jatah 50 ms, sisa 50 ms
    [worker 1] pid 1369 beban selesai
  proses 1 selesai setelah 4 giliran
...
Laporan hasil simulasi
proses  pid      giliran  waktu(ms)  selesai(ms)  status
1       1369     4        200        502          selesai
2       1370     4        200        552          selesai
3       1371     4        200        602          selesai
Total pergantian giliran: 12
Proses selesai: 3 dari 3
Proses gagal: 0
Giliran tercatat kernel: 12
Durasi simulasi: 602 ms
```

| Baris / kolom | Arti |
| --- | --- |
| `Fitur kernel` | Hasil pemeriksaan apakah kernel yang berjalan punya `ts_mark` |
| `Giliran N` | Proses yang mendapat CPU, PID-nya, jatah giliran ini, dan perkiraan sisa beban |
| `[worker N] ... progres` | Dicetak oleh proses anak itu sendiri, membuktikan ia hanya maju saat gilirannya |
| `giliran` | Berapa kali proses tersebut mendapat CPU |
| `waktu(ms)` | Total lama giliran yang diberikan ke proses tersebut |
| `selesai(ms)` | Waktu sejak simulasi dimulai sampai proses selesai (*turnaround time*) |
| `Giliran tercatat kernel` | Jumlah panggilan `ts_mark` yang berhasil selama simulasi ini |

Urutannya berputar 1 → 2 → 3 → 1 dan seterusnya. Proses 1 selesai paling awal (502 ms) karena mendapat giliran pertama di setiap putaran. PID dan durasi bisa sedikit berbeda di setiap eksekusi.

Catatan: kolom `sisa` adalah perkiraan scheduler berdasarkan lama giliran, sedangkan proses anak berhenti berdasarkan waktu CPU miliknya. Karena itu kadang terlihat `sisa 0 ms` tetapi proses masih mendapat satu giliran pendek lagi untuk menghabiskan sisa beberapa milidetik.

### Mencocokkan dengan log kernel

```bash
sudo dmesg | grep 'ts_mark:' | tail -10
```

```text
[ 1650.266242] ts_mark: caller=1743 target=1369 slice=50 ms total=114
[ 1650.316447] ts_mark: caller=1743 target=1370 slice=50 ms total=115
[ 1650.366572] ts_mark: caller=1743 target=1371 slice=50 ms total=116
```

`target` dan `slice` sama dengan PID dan jatah pada baris `Giliran`. Penjelasan lengkap tiap kolom ada di [docs/kernel-syscall.md](docs/kernel-syscall.md).

## Pengujian

```bash
make check
```

Menjalankan 14 skenario: uji unit antrean dan Round Robin (29 pemeriksaan), uji proses anak, uji kegagalan timer, lima skenario simulasi (1 sampai 16 proses), lima skenario input tidak valid, dan pemeriksaan `--help`. Hasil yang diharapkan: `14 dari 14 skenario lulus`.

Uji syscall (hanya lulus pada kernel proyek):

```bash
make -B syscall-test && ./build/ts_mark_test
```

## Membuat paket pengumpulan

Jalankan di kernel proyek, berurutan:

```bash
bash scripts/collect-env.sh   # menulis docs/kernel-env.txt
bash scripts/run_report.sh    # menulis docs/report.md dari eksekusi nyata
bash scripts/package.sh       # build ulang, uji, lalu buat zip di folder dist/
```

Zip di `dist/` berisi kode dan executable. Video belum termasuk, jadi tambahkan sendiri sebelum diunggah. Daftar periksa lengkap ada di [docs/submission.md](docs/submission.md).

## Masalah yang sering muncul

| Gejala | Penyebab dan solusi |
| --- | --- |
| `GAGAL: kernel yang berjalan belum memiliki syscall ts_mark` | Kernel proyek belum aktif. Cek `uname -r`, lalu ikuti [docs/kernel-wsl.md](docs/kernel-wsl.md). Simulasi tetap bisa jalan, hanya pencatatan kernel yang dilewati. |
| `uname -r` tidak berakhiran `-tsmark+` setelah setting kernel | Path di `.wslconfig` salah atau WSL belum di-restart. Periksa path, lalu `wsl --shutdown` di PowerShell. |
| `syscall ts_mark nomor 454 gagal dipanggil: Invalid argument` | Program dijalankan di kernel Linux lain (6.7 ke atas) yang memakai nomor 454 untuk syscall berbeda. Jalankan di kernel proyek. |
| `Build proyek ini di Linux` | `build.sh` dijalankan dari Windows. Jalankan dari terminal Ubuntu. |
| `sudo: Authentication failed` | Password yang diminta adalah password user Linux (Ubuntu), bukan password Windows. |

## Dokumentasi lain

| Dokumen | Isi |
| --- | --- |
| [docs/kernel-syscall.md](docs/kernel-syscall.md) | Apa itu syscall `ts_mark`, kenapa dibuat, file kernel yang diubah, cara memverifikasi |
| [docs/kernel-wsl.md](docs/kernel-wsl.md) | Langkah build dan pasang kernel proyek di WSL 2 |
| [docs/kernel-setup.md](docs/kernel-setup.md) | Alternatif: build dan pasang kernel di VM Linux (VMware/VirtualBox) dengan GRUB |
| [docs/report.md](docs/report.md) | Hasil eksekusi nyata, dibuat otomatis oleh `scripts/run_report.sh` |
| [docs/kernel-env.txt](docs/kernel-env.txt) | Versi kernel, distro, dan compiler yang dipakai |
| [docs/demo-script.md](docs/demo-script.md) | Naskah video demo 5 sampai 10 menit |
| [docs/submission.md](docs/submission.md) | Daftar periksa sebelum mengumpulkan |
