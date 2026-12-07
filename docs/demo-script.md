# Naskah Video Demo

Ketentuan tugas: video **5 sampai 10 menit** yang berisi demo program **dan** penjelasan cara kerja kode. Naskah ini menargetkan sekitar 9 menit dan disusun mengikuti tiga bagian rubrik:

| Rubrik | Bobot | Bagian video |
| --- | --- | --- |
| 1. Instalasi sistem operasi | 30% | Bagian 2 |
| 2. Program dan syscall terintegrasi ke kernel | 40% | Bagian 4, 5, 6, 7 |
| 3. Menjelaskan cara kerja program | 30% | Bagian 3, dan narasi di semua bagian |

## Persiapan

- **Perekam:** WSL tidak punya desktop, jadi rekam dari Windows memakai OBS Studio atau Xbox Game Bar (Win+G).
- **Terminal:** Windows Terminal dengan font besar (minimal 16 pt), satu jendela, resolusi 1280x720 atau lebih.
- **Editor kode:** VS Code dengan ekstensi WSL (`code .` dari folder proyek), atau tampilkan potongan kode lewat terminal dengan perintah `sed -n` di bagian 3.
- Pastikan WSL sudah boot ke kernel proyek (`uname -r` berakhiran `-tsmark+`).
- Jalankan sekali sebelum merekam agar tidak ada error mendadak:

```bash
cd "/mnt/c/Users/chris/Documents/Project Cawu 6/OS"
bash build.sh -B all syscall-test && make check && ./build/ts_mark_test
clear
```

- Ketik password sudo sekali sebelum merekam (`sudo true`) supaya `sudo dmesg` tidak meminta password di tengah video.

## 1. Pembukaan (0:00–0:30)

Sebutkan nama kelompok, anggota, dan judul proyek. Satu kalimat tujuan:

> Kami membuat simulasi time sharing Round Robin dengan proses nyata, memakai signal dan timer, dan menambahkan system call baru `ts_mark` ke kernel Linux.

## 2. Instalasi OS dan lingkungan (0:30–1:45) · Rubrik 1

Tunjukkan bahwa Linux, compiler, dan kernel hasil modifikasi benar-benar terpasang.

PowerShell:

```powershell
wsl -l -v
```

> Ubuntu berjalan di WSL versi 2, yaitu kernel Linux asli di dalam VM ringan Hyper-V.

Ubuntu:

```bash
cat /etc/os-release | head -2
gcc --version | head -1
make --version | head -1
uname -r
cat /mnt/c/Users/chris/.wslconfig
nm ~/kernel/wsl-6.6.87.2/vmlinux | grep -w __x64_sys_ts_mark
cat docs/kernel-env.txt
```

Poin yang disampaikan:

- `uname -r` berakhiran `-tsmark+`, artinya yang berjalan adalah kernel yang kami compile sendiri, bukan kernel bawaan.
- `.wslconfig` mengarahkan WSL ke file `bzImage` hasil build kami.
- `nm vmlinux` membuktikan fungsi syscall `ts_mark` ada di dalam image kernel.

Jika punya rekaman atau screenshot saat `wsl --install` dan saat compile kernel, selipkan 10 sampai 15 detik di sini.

## 3. Penjelasan kode (1:45–4:30) · Rubrik 3

Buka file satu per satu. Jika memakai terminal, perintah `sed -n` di bawah menampilkan bagian yang dibahas.

**a. Proses anak** (`src/runtime/worker.c`)

```bash
sed -n '75,89p;108,127p' src/runtime/worker.c
```

> `fork()` membuat proses anak. Anak langsung `raise(SIGSTOP)` agar tidak jalan sebelum diberi giliran. Induk menunggu dengan `waitpid(WUNTRACED)` sampai anak benar-benar berhenti. Beban kerja anak diukur dengan `CLOCK_PROCESS_CPUTIME_ID`, yaitu waktu CPU milik proses itu sendiri, yang tidak bertambah saat sedang di-stop.

**b. Signal dan timer** (`src/runtime/runtime_signals.c`)

```bash
sed -n '66,90p;132,144p' src/runtime/runtime_signals.c
```

> Kami memasang handler untuk `SIGALRM` (quantum habis), `SIGCHLD` (anak selesai), dan `SIGINT`/`SIGTERM` (Ctrl+C). `SA_NOCLDSTOP` dipakai agar `SIGSTOP` tidak dianggap anak selesai. Signal diblokir dulu, lalu ditunggu dengan `sigsuspend()` supaya tidak ada signal yang hilang. Timer dibuat dengan `timer_create` dan mengirim `SIGALRM` setelah satu quantum.

**c. Round Robin** (`src/scheduler/round_robin.c`)

```bash
sed -n '32,60p' src/scheduler/round_robin.c
```

> `rr_next` mengambil proses terdepan dari antrean FIFO, `rr_requeue` mengembalikannya ke ekor, dan `rr_slice_ms` memberi satu quantum atau sisa beban bila lebih kecil.

**d. Loop utama** (`src/main.c`)

```bash
sed -n '94,156p' src/main.c
```

> Satu putaran: pilih proses, catat ke kernel dengan `ts_mark`, kirim `SIGCONT`, nyalakan timer, tunggu signal, kirim `SIGSTOP`, lalu proses kembali ke antrean atau dicatat selesai.

**e. Syscall di kernel** (`kernel/ts_mark.c` dan patch)

```bash
cat kernel/ts_mark.c
grep -n ts_mark kernel/patches/0001-add-ts_mark-syscall.patch | head
sed -n '23,26p;66,84p' src/kernel_bridge/kernel_bridge.c
```

> `SYSCALL_DEFINE2` mendefinisikan syscall dengan dua argumen: PID dan jatah giliran. Kernel memvalidasi argumen, menambah penghitung atomik, dan menulis log. Syscall didaftarkan sebagai nomor 454 di `syscall_64.tbl`. Aplikasi memanggilnya lewat `syscall(454, pid, slice)` di setiap giliran.

## 4. Build dan pengujian (4:30–5:15) · Rubrik 2

```bash
bash build.sh -B all syscall-test
make check
```

> Build memakai `build.sh` dan Makefile, tanpa warning. `make check` menjalankan 14 skenario: unit test antrean dan Round Robin, uji proses anak, uji kegagalan timer, simulasi 1 sampai 16 proses, dan penolakan input tidak valid.

## 5. Demo simulasi Round Robin (5:15–6:45) · Rubrik 2

```bash
./build/timesharing -p 3 -q 50 -w 200
```

Tunjuk dan jelaskan:

- `Fitur kernel: syscall ts_mark nomor 454 tersedia`
- Baris `Giliran` berputar 1 → 2 → 3 → 1, dan baris progres worker hanya muncul saat proses itu sedang mendapat giliran.
- Tabel akhir: setiap proses mendapat 4 giliran × 50 ms = 200 ms. Kolom `selesai(ms)` berbeda karena proses 1 selalu dilayani pertama di setiap putaran.
- `Giliran tercatat kernel` sama dengan `Total pergantian giliran`.

Bandingkan pengaruh quantum:

```bash
./build/timesharing -p 3 -q 50 -w 400
./build/timesharing -p 3 -q 200 -w 400
```

> Beban sama, quantum berbeda. Dengan quantum 50 ms pergantian giliran sekitar 27 kali, dengan 200 ms hanya sekitar 9 kali. Quantum kecil membuat proses lebih cepat mendapat giliran (lebih responsif) tetapi lebih sering berganti; quantum yang sangat besar membuat Round Robin mendekati FCFS.

Kadang sebuah proses butuh satu giliran pendek tambahan di akhir. Ini karena timer mengukur waktu jam, sedangkan proses berhenti berdasarkan waktu CPU miliknya, dan ada sedikit selisih akibat overhead pergantian.

Input interaktif dan validasi (singkat):

```bash
./build/timesharing          # isi lewat prompt, Enter = nilai bawaan
./build/timesharing -p 0     # ditolak, kode keluar 2
```

## 6. Bukti syscall di kernel (6:45–7:45) · Rubrik 2

```bash
./build/ts_mark_test
./build/timesharing -p 3 -q 50 -w 200
sudo dmesg | grep 'ts_mark:' | tail -10
```

> Program uji memastikan syscall mengembalikan penghitung yang terus naik dan menolak argumen salah dengan `EINVAL`. Di `dmesg`, nilai `target` dan `slice` sama dengan PID dan jatah di baris `Giliran`, dan jarak waktu antarbaris sekitar 50 ms, sama dengan quantum.

Bila ditanya kenapa `caller` berbeda dari PID di Ubuntu: distro WSL berjalan di PID namespace sendiri, sedangkan kernel mencatat PID global. Lihat [kernel-syscall.md](kernel-syscall.md#membaca-log-kernel).

## 7. Ctrl+C dan pembersihan proses (7:45–8:30) · Rubrik 2

```bash
./build/timesharing -p 8 -q 100 -w 2000
```

Tekan Ctrl+C di tengah simulasi, lalu:

```bash
echo $?
ps -ef | grep '[t]imesharing'
```

> Kode keluar 130 menandakan dihentikan lewat signal. `ps` tidak menampilkan apa pun, artinya semua proses anak sudah dihentikan dan di-`wait`, tidak ada yang tertinggal atau menjadi zombie.

## 8. Penutup (8:30–9:00)

Buka `docs/report.md` sekilas sebagai bukti hasil eksekusi nyata di kernel proyek. Sebutkan pembagian tugas anggota kelompok.

## Catatan rekaman

- Jangan memotong bagian compile dan test, biarkan terlihat lulus tanpa error.
- Jika satu perintah gagal saat merekam, ulangi bagian itu saja lalu sambung saat editing.
- Jaga durasi di bawah 10 menit. Bila kelebihan, persingkat bagian 5 (input interaktif) dan bagian 7.
- Simpan video di luar folder repository. Cara menggabungkannya ke paket ada di [submission.md](submission.md).
