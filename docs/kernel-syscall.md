# Syscall ts_mark

Dokumen ini menjelaskan syscall tambahan `ts_mark`: apa fungsinya, kenapa dibuat, bagian kernel yang diubah, dan cara memastikan syscall benar-benar berjalan.

## Apa itu system call

Program biasa berjalan di *user space* dan tidak boleh langsung mengakses bagian dalam kernel. Untuk meminta layanan kernel, program memanggil **system call**. Aplikasi ini sudah memakai banyak syscall bawaan Linux, misalnya `fork()` untuk membuat proses, `kill()` untuk mengirim `SIGSTOP`/`SIGCONT`, dan `timer_create()` untuk timer quantum.

`ts_mark` adalah syscall **baru** yang ditambahkan proyek ini ke source kernel Linux. Kernel lalu dikompilasi ulang dan dipakai di WSL 2, sehingga aplikasi bisa memanggilnya seperti syscall lain.

## Fungsi ts_mark di proyek ini

Setiap kali scheduler memberi giliran ke sebuah proses, aplikasi memanggil:

```c
syscall(454, pid, slice_ms);   /* ts_mark(pid, slice_ms) */
```

Di dalam kernel, `ts_mark`:

1. Memeriksa argumen. PID harus positif dan `slice_ms` harus 1 sampai 10000.
2. Menambah penghitung global secara atomik (`atomic_long_inc_return`).
3. Menulis catatan ke log kernel: PID pemanggil, PID target, jatah giliran, dan total penghitung.
4. Mengembalikan nilai penghitung terbaru ke aplikasi.

Dengan begitu kernel menjadi pencatat independen untuk setiap pergantian giliran. Catatan di `dmesg` bisa dicocokkan dengan baris `Giliran` yang dicetak aplikasi.

| Bagian | Arti |
| --- | --- |
| `pid` | PID proses yang mendapat giliran. Harus positif. |
| `slice_ms` | Jatah giliran dalam milidetik, 1 sampai 10000. |
| Berhasil | Mengembalikan nilai penghitung kernel setelah bertambah (selalu lebih dari 0). |
| Argumen salah | `syscall()` mengembalikan -1 dengan `errno == EINVAL`. |
| Syscall tidak ada | Pada kernel tanpa patch, `errno == ENOSYS`. |

## Peran syscall dalam proyek

Scheduler Round Robin, timer, dan signal berjalan di user space. `ts_mark` menambahkan sisi kernel ke alur tersebut:

- **Catatan dari kernel.** Setiap pergantian giliran tercatat oleh kernel sendiri, terpisah dari keluaran aplikasi. Catatan ini bisa dibandingkan dengan baris `Giliran` untuk memastikan urutan dan jatah giliran benar.
- **Penghitung tunggal.** Penghitung disimpan di kernel dan bertambah secara atomik, sehingga tetap konsisten walaupun dipanggil dari beberapa proses atau CPU.
- **Contoh lengkap jalur syscall.** Proyek ini memperlihatkan seluruh langkah menambah syscall: menulis fungsi kernel, mendaftarkannya di tabel syscall, mengompilasi dan mem-boot kernel, lalu memanggilnya dari program C.

## Bagian kernel yang diubah

Patch lengkap: [kernel/patches/0001-add-ts_mark-syscall.patch](../kernel/patches/0001-add-ts_mark-syscall.patch). Patch ini dibuat otomatis oleh [kernel/patches/apply-ts-mark.sh](../kernel/patches/apply-ts-mark.sh) dan mengubah empat file di source kernel:

| File di source kernel | Perubahan |
| --- | --- |
| `kernel/ts_mark.c` | File baru berisi implementasi syscall (salinan [kernel/ts_mark.c](../kernel/ts_mark.c)) |
| `kernel/Makefile` | Menambah `obj-y += ts_mark.o` agar file ikut dikompilasi |
| `arch/x86/entry/syscalls/syscall_64.tbl` | Mendaftarkan `454 common ts_mark sys_ts_mark` |
| `include/linux/syscalls.h` | Menambah prototipe `sys_ts_mark` |

Inti implementasinya:

```c
SYSCALL_DEFINE2(ts_mark, pid_t, pid, unsigned int, slice_ms)
{
	long total;

	if (pid <= 0 || slice_ms == 0 || slice_ms > TS_MARK_MAX_SLICE_MS)
		return -EINVAL;

	total = atomic_long_inc_return(&ts_mark_total);
	pr_info_ratelimited("ts_mark: caller=%d target=%d slice=%u ms total=%ld\n",
			    current->pid, pid, slice_ms, total);
	return total;
}
```

`SYSCALL_DEFINE2` adalah makro kernel untuk mendefinisikan syscall dengan dua argumen. Penghitung memakai tipe atomik agar aman bila dipanggil bersamaan dari beberapa CPU.

## Cara aplikasi memakai syscall

Kode penghubungnya ada di [src/kernel_bridge/kernel_bridge.c](../src/kernel_bridge/kernel_bridge.c).

1. **Saat program mulai**, `kernel_bridge_probe()` memanggil `ts_mark(getpid(), 1)` satu kali untuk memeriksa apakah syscall tersedia. Hasilnya ditampilkan di baris `Fitur kernel`.
2. **Di setiap giliran**, `kernel_bridge_mark(pid, jatah)` dipanggil tepat sebelum proses dilanjutkan dengan `SIGCONT`.
3. **Di laporan akhir**, jumlah panggilan yang berhasil ditampilkan sebagai `Giliran tercatat kernel`.

Bila kernel tidak memiliki `ts_mark`, aplikasi menampilkan alasannya lalu tetap menjalankan simulasi tanpa pencatatan kernel.

## Nomor syscall 454

Nomor **454** adalah nomor kosong pertama setelah syscall terakhir di kernel WSL 6.6.87.2 (`453 map_shadow_stack`). Nomor ini disimpan di [include/ts_syscall.h](../include/ts_syscall.h) dan harus sama dengan tabel syscall kernel yang di-boot.

Di kernel Linux 6.7 ke atas, nomor 454 sudah dipakai syscall lain (`futex_wake`). Jika kernel proyek dibangun dari source versi lain, `apply-ts-mark.sh` otomatis memilih nomor kosong berikutnya dan memperbarui `include/ts_syscall.h`. Setelah itu aplikasi harus di-build ulang dengan `make -B all syscall-test`.

## Memverifikasi syscall

Setelah [kernel proyek terpasang](kernel-wsl.md), jalankan dari folder proyek:

```bash
uname -r
make -B all syscall-test
./build/ts_mark_test
./build/timesharing -p 3 -q 50 -w 200
sudo dmesg | grep 'ts_mark:' | tail -10
```

Yang diperiksa:

1. `uname -r` berakhiran `-tsmark+`.
2. `ts_mark_test` menampilkan lima baris `OK` dan `Semua pemeriksaan syscall lulus.` Program ini menguji dua panggilan valid (penghitung harus naik) dan tiga panggilan yang harus ditolak dengan `EINVAL`: slice 0, PID -1, dan slice di atas 10000.
3. Di laporan simulasi, `Giliran tercatat kernel` sama dengan `Total pergantian giliran`.
4. Baris `dmesg` cocok dengan baris `Giliran` di aplikasi.

## Membaca log kernel

Contoh dari satu sesi di WSL:

```text
[ 1650.256158] ts_mark: caller=1737 target=1362 slice=100 ms total=111   <- ts_mark_test, panggilan valid 1
[ 1650.256188] ts_mark: caller=1737 target=1362 slice=250 ms total=112   <- ts_mark_test, panggilan valid 2
[ 1650.265704] ts_mark: caller=1743 target=1368 slice=1 ms total=113     <- pemeriksaan awal aplikasi
[ 1650.266242] ts_mark: caller=1743 target=1369 slice=50 ms total=114    <- Giliran 1, proses 1
[ 1650.316447] ts_mark: caller=1743 target=1370 slice=50 ms total=115    <- Giliran 2, proses 2
[ 1650.366572] ts_mark: caller=1743 target=1371 slice=50 ms total=116    <- Giliran 3, proses 3
```

| Kolom | Arti |
| --- | --- |
| `[ 1650.26 ]` | Waktu sejak kernel boot (detik). Selisih antarbaris sekitar 50 ms, sama dengan quantum. |
| `caller` | PID pemanggil menurut kernel (PID global). |
| `target` | PID yang dikirim aplikasi, yaitu PID proses yang mendapat giliran. |
| `slice` | Jatah giliran yang dikirim aplikasi. |
| `total` | Jumlah semua panggilan valid sejak kernel boot. |

Kenapa `caller` berbeda dari `target` padahal pemeriksaan awal mengirim PID aplikasi sendiri? Distro WSL berjalan di dalam *PID namespace* sendiri. Program di Ubuntu melihat PID versi namespace (misalnya 1368), sedangkan `current->pid` di kernel adalah PID global (1743). Keduanya merujuk ke proses yang sama.

Kernel membatasi frekuensi pesan log (`pr_info_ratelimited`), sehingga pada simulasi besar jumlah baris di `dmesg` bisa lebih sedikit daripada jumlah panggilan. Angka yang akurat ada di `total` dan di `Giliran tercatat kernel`.

## File terkait

- [kernel/ts_mark.c](../kernel/ts_mark.c): implementasi syscall
- [kernel/patches/apply-ts-mark.sh](../kernel/patches/apply-ts-mark.sh): pemasang syscall ke source kernel
- [kernel/tests/ts_mark_test.c](../kernel/tests/ts_mark_test.c): program uji
- [src/kernel_bridge/kernel_bridge.c](../src/kernel_bridge/kernel_bridge.c): pemanggil dari aplikasi
