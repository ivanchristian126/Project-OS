# Laporan Hasil Eksekusi

File ini dibuat oleh scripts/run_report.sh dari eksekusi nyata.
Jalankan ulang skrip setelah ada perubahan kode.

Baris pencatatan kernel hanya terisi bila skrip dijalankan pada
kernel hasil modifikasi. Lihat docs/kernel-syscall.md.

## Lingkungan Pengujian

| Keterangan | Nilai |
| --- | --- |
| Waktu | 2026-12-07T13:14:36+07:00 |
| Host | MSI |
| Kernel | 6.6.87.2-microsoft-standard-WSL2-tsmark+ |
| Arsitektur | x86_64 |
| Jumlah inti | 16 |
| Compiler | gcc (Ubuntu 15.2.0-16ubuntu1) 15.2.0 |
| Versi aplikasi | Time Sharing System v1.0.0 |

## Skenario Simulasi

### Satu proses

Perintah:

```bash
./build/timesharing -p 1 -q 100 -w 200
```

Keluaran:

```text
Time Sharing System v1.0.0
Konfigurasi: 1 proses, quantum 100 ms, beban 200 ms per proses.
Fitur kernel: syscall ts_mark nomor 454 tersedia
1 proses anak dibuat, penjadwalan Round Robin dimulai.
Tekan Ctrl+C untuk menghentikan simulasi lebih awal.
Giliran 1: proses 1 (pid 1436) jatah 100 ms, sisa 200 ms
    [worker 1] pid 1436 mulai, beban 200 ms
    [worker 1] pid 1436 progres 20%
    [worker 1] pid 1436 progres 40%
Giliran 2: proses 1 (pid 1436) jatah 100 ms, sisa 100 ms
    [worker 1] pid 1436 progres 60%
    [worker 1] pid 1436 progres 80%
Giliran 3: proses 1 (pid 1436) jatah 100 ms, sisa 0 ms
    [worker 1] pid 1436 progres 100%
    [worker 1] pid 1436 beban selesai
  proses 1 selesai setelah 3 giliran

Laporan hasil simulasi
proses  pid      giliran  waktu(ms)  selesai(ms)  status
1       1436     3        203        204          selesai
Total pergantian giliran: 3
Proses selesai: 1 dari 1
Proses gagal: 0
Giliran tercatat kernel: 3
Durasi simulasi: 204 ms
```

Kode keluar: 0

### Tiga proses dengan nilai default

Perintah:

```bash
./build/timesharing -p 3 -q 100 -w 500
```

Keluaran:

```text
Time Sharing System v1.0.0
Konfigurasi: 3 proses, quantum 100 ms, beban 500 ms per proses.
Fitur kernel: syscall ts_mark nomor 454 tersedia
3 proses anak dibuat, penjadwalan Round Robin dimulai.
Tekan Ctrl+C untuk menghentikan simulasi lebih awal.
Giliran 1: proses 1 (pid 1438) jatah 100 ms, sisa 500 ms
    [worker 1] pid 1438 mulai, beban 500 ms
    [worker 1] pid 1438 progres 20%
Giliran 2: proses 2 (pid 1439) jatah 100 ms, sisa 500 ms
    [worker 2] pid 1439 mulai, beban 500 ms
Giliran 3: proses 3 (pid 1440) jatah 100 ms, sisa 500 ms
    [worker 3] pid 1440 mulai, beban 500 ms
Giliran 4: proses 1 (pid 1438) jatah 100 ms, sisa 400 ms
    [worker 1] pid 1438 progres 40%
Giliran 5: proses 2 (pid 1439) jatah 100 ms, sisa 400 ms
    [worker 2] pid 1439 progres 20%
Giliran 6: proses 3 (pid 1440) jatah 100 ms, sisa 400 ms
    [worker 3] pid 1440 progres 20%
Giliran 7: proses 1 (pid 1438) jatah 100 ms, sisa 300 ms
    [worker 1] pid 1438 progres 60%
Giliran 8: proses 2 (pid 1439) jatah 100 ms, sisa 300 ms
    [worker 2] pid 1439 progres 40%
Giliran 9: proses 3 (pid 1440) jatah 100 ms, sisa 300 ms
    [worker 3] pid 1440 progres 40%
Giliran 10: proses 1 (pid 1438) jatah 100 ms, sisa 200 ms
    [worker 1] pid 1438 progres 80%
Giliran 11: proses 2 (pid 1439) jatah 100 ms, sisa 200 ms
    [worker 2] pid 1439 progres 60%
Giliran 12: proses 3 (pid 1440) jatah 100 ms, sisa 200 ms
    [worker 3] pid 1440 progres 60%
Giliran 13: proses 1 (pid 1438) jatah 100 ms, sisa 100 ms
    [worker 1] pid 1438 progres 100%
Giliran 14: proses 2 (pid 1439) jatah 100 ms, sisa 100 ms
    [worker 2] pid 1439 progres 80%
Giliran 15: proses 3 (pid 1440) jatah 100 ms, sisa 100 ms
    [worker 3] pid 1440 progres 80%
Giliran 16: proses 1 (pid 1438) jatah 100 ms, sisa 0 ms
    [worker 1] pid 1438 beban selesai
  proses 1 selesai setelah 6 giliran
Giliran 17: proses 2 (pid 1439) jatah 100 ms, sisa 0 ms
    [worker 2] pid 1439 progres 100%
    [worker 2] pid 1439 beban selesai
  proses 2 selesai setelah 6 giliran
Giliran 18: proses 3 (pid 1440) jatah 100 ms, sisa 0 ms
    [worker 3] pid 1440 progres 100%
    [worker 3] pid 1440 beban selesai
  proses 3 selesai setelah 6 giliran

Laporan hasil simulasi
proses  pid      giliran  waktu(ms)  selesai(ms)  status
1       1438     6        501        1510         selesai
2       1439     6        502        1513         selesai
3       1440     6        502        1516         selesai
Total pergantian giliran: 18
Proses selesai: 3 dari 3
Proses gagal: 0
Giliran tercatat kernel: 18
Durasi simulasi: 1516 ms
```

Kode keluar: 0

### Empat proses dengan quantum kecil

Perintah:

```bash
./build/timesharing -p 4 -q 20 -w 200
```

Keluaran:

```text
Time Sharing System v1.0.0
Konfigurasi: 4 proses, quantum 20 ms, beban 200 ms per proses.
Fitur kernel: syscall ts_mark nomor 454 tersedia
4 proses anak dibuat, penjadwalan Round Robin dimulai.
Tekan Ctrl+C untuk menghentikan simulasi lebih awal.
Giliran 1: proses 1 (pid 1442) jatah 20 ms, sisa 200 ms
    [worker 1] pid 1442 mulai, beban 200 ms
Giliran 2: proses 2 (pid 1443) jatah 20 ms, sisa 200 ms
    [worker 2] pid 1443 mulai, beban 200 ms
Giliran 3: proses 3 (pid 1444) jatah 20 ms, sisa 200 ms
    [worker 3] pid 1444 mulai, beban 200 ms
Giliran 4: proses 4 (pid 1445) jatah 20 ms, sisa 200 ms
    [worker 4] pid 1445 mulai, beban 200 ms
Giliran 5: proses 1 (pid 1442) jatah 20 ms, sisa 180 ms
    [worker 1] pid 1442 progres 20%
Giliran 6: proses 2 (pid 1443) jatah 20 ms, sisa 180 ms
    [worker 2] pid 1443 progres 20%
Giliran 7: proses 3 (pid 1444) jatah 20 ms, sisa 180 ms
Giliran 8: proses 4 (pid 1445) jatah 20 ms, sisa 180 ms
Giliran 9: proses 1 (pid 1442) jatah 20 ms, sisa 160 ms
Giliran 10: proses 2 (pid 1443) jatah 20 ms, sisa 160 ms
Giliran 11: proses 3 (pid 1444) jatah 20 ms, sisa 160 ms
    [worker 3] pid 1444 progres 20%
Giliran 12: proses 4 (pid 1445) jatah 20 ms, sisa 160 ms
    [worker 4] pid 1445 progres 20%
Giliran 13: proses 1 (pid 1442) jatah 20 ms, sisa 140 ms
    [worker 1] pid 1442 progres 40%
Giliran 14: proses 2 (pid 1443) jatah 20 ms, sisa 140 ms
    [worker 2] pid 1443 progres 40%
Giliran 15: proses 3 (pid 1444) jatah 20 ms, sisa 140 ms
Giliran 16: proses 4 (pid 1445) jatah 20 ms, sisa 140 ms
Giliran 17: proses 1 (pid 1442) jatah 20 ms, sisa 120 ms
Giliran 18: proses 2 (pid 1443) jatah 20 ms, sisa 120 ms
Giliran 19: proses 3 (pid 1444) jatah 20 ms, sisa 120 ms
    [worker 3] pid 1444 progres 40%
Giliran 20: proses 4 (pid 1445) jatah 20 ms, sisa 120 ms
    [worker 4] pid 1445 progres 40%
Giliran 21: proses 1 (pid 1442) jatah 20 ms, sisa 100 ms
    [worker 1] pid 1442 progres 60%
Giliran 22: proses 2 (pid 1443) jatah 20 ms, sisa 100 ms
    [worker 2] pid 1443 progres 60%
Giliran 23: proses 3 (pid 1444) jatah 20 ms, sisa 100 ms
Giliran 24: proses 4 (pid 1445) jatah 20 ms, sisa 100 ms
Giliran 25: proses 1 (pid 1442) jatah 20 ms, sisa 80 ms
Giliran 26: proses 2 (pid 1443) jatah 20 ms, sisa 80 ms
Giliran 27: proses 3 (pid 1444) jatah 20 ms, sisa 80 ms
    [worker 3] pid 1444 progres 60%
Giliran 28: proses 4 (pid 1445) jatah 20 ms, sisa 80 ms
    [worker 4] pid 1445 progres 60%
Giliran 29: proses 1 (pid 1442) jatah 20 ms, sisa 60 ms
    [worker 1] pid 1442 progres 80%
Giliran 30: proses 2 (pid 1443) jatah 20 ms, sisa 60 ms
    [worker 2] pid 1443 progres 80%
Giliran 31: proses 3 (pid 1444) jatah 20 ms, sisa 60 ms
Giliran 32: proses 4 (pid 1445) jatah 20 ms, sisa 60 ms
Giliran 33: proses 1 (pid 1442) jatah 20 ms, sisa 40 ms
Giliran 34: proses 2 (pid 1443) jatah 20 ms, sisa 40 ms
Giliran 35: proses 3 (pid 1444) jatah 20 ms, sisa 40 ms
    [worker 3] pid 1444 progres 80%
Giliran 36: proses 4 (pid 1445) jatah 20 ms, sisa 40 ms
    [worker 4] pid 1445 progres 80%
Giliran 37: proses 1 (pid 1442) jatah 20 ms, sisa 20 ms
    [worker 1] pid 1442 progres 100%
Giliran 38: proses 2 (pid 1443) jatah 20 ms, sisa 20 ms
    [worker 2] pid 1443 progres 100%
Giliran 39: proses 3 (pid 1444) jatah 20 ms, sisa 20 ms
Giliran 40: proses 4 (pid 1445) jatah 20 ms, sisa 20 ms
Giliran 41: proses 1 (pid 1442) jatah 20 ms, sisa 0 ms
    [worker 1] pid 1442 beban selesai
  proses 1 selesai setelah 11 giliran
Giliran 42: proses 2 (pid 1443) jatah 20 ms, sisa 0 ms
    [worker 2] pid 1443 beban selesai
  proses 2 selesai setelah 11 giliran
Giliran 43: proses 3 (pid 1444) jatah 20 ms, sisa 0 ms
    [worker 3] pid 1444 progres 100%
    [worker 3] pid 1444 beban selesai
  proses 3 selesai setelah 11 giliran
Giliran 44: proses 4 (pid 1445) jatah 20 ms, sisa 0 ms
    [worker 4] pid 1445 progres 100%
    [worker 4] pid 1445 beban selesai
  proses 4 selesai setelah 11 giliran

Laporan hasil simulasi
proses  pid      giliran  waktu(ms)  selesai(ms)  status
1       1442     11       202        824          selesai
2       1443     11       201        825          selesai
3       1444     11       202        826          selesai
4       1445     11       202        827          selesai
Total pergantian giliran: 44
Proses selesai: 4 dari 4
Proses gagal: 0
Giliran tercatat kernel: 44
Durasi simulasi: 828 ms
```

Kode keluar: 0

### Enam belas proses

Perintah:

```bash
./build/timesharing -p 16 -q 20 -w 60
```

Keluaran:

```text
Time Sharing System v1.0.0
Konfigurasi: 16 proses, quantum 20 ms, beban 60 ms per proses.
Fitur kernel: syscall ts_mark nomor 454 tersedia
16 proses anak dibuat, penjadwalan Round Robin dimulai.
Tekan Ctrl+C untuk menghentikan simulasi lebih awal.
Giliran 1: proses 1 (pid 1447) jatah 20 ms, sisa 60 ms
    [worker 1] pid 1447 mulai, beban 60 ms
    [worker 1] pid 1447 progres 20%
Giliran 2: proses 2 (pid 1448) jatah 20 ms, sisa 60 ms
    [worker 2] pid 1448 mulai, beban 60 ms
    [worker 2] pid 1448 progres 20%
Giliran 3: proses 3 (pid 1449) jatah 20 ms, sisa 60 ms
    [worker 3] pid 1449 mulai, beban 60 ms
    [worker 3] pid 1449 progres 20%
Giliran 4: proses 4 (pid 1450) jatah 20 ms, sisa 60 ms
    [worker 4] pid 1450 mulai, beban 60 ms
    [worker 4] pid 1450 progres 20%
Giliran 5: proses 5 (pid 1451) jatah 20 ms, sisa 60 ms
    [worker 5] pid 1451 mulai, beban 60 ms
    [worker 5] pid 1451 progres 20%
Giliran 6: proses 6 (pid 1452) jatah 20 ms, sisa 60 ms
    [worker 6] pid 1452 mulai, beban 60 ms
    [worker 6] pid 1452 progres 20%
Giliran 7: proses 7 (pid 1453) jatah 20 ms, sisa 60 ms
    [worker 7] pid 1453 mulai, beban 60 ms
    [worker 7] pid 1453 progres 20%
Giliran 8: proses 8 (pid 1454) jatah 20 ms, sisa 60 ms
    [worker 8] pid 1454 mulai, beban 60 ms
    [worker 8] pid 1454 progres 20%
Giliran 9: proses 9 (pid 1455) jatah 20 ms, sisa 60 ms
    [worker 9] pid 1455 mulai, beban 60 ms
    [worker 9] pid 1455 progres 20%
Giliran 10: proses 10 (pid 1456) jatah 20 ms, sisa 60 ms
    [worker 10] pid 1456 mulai, beban 60 ms
    [worker 10] pid 1456 progres 20%
Giliran 11: proses 11 (pid 1457) jatah 20 ms, sisa 60 ms
    [worker 11] pid 1457 mulai, beban 60 ms
    [worker 11] pid 1457 progres 20%
Giliran 12: proses 12 (pid 1458) jatah 20 ms, sisa 60 ms
    [worker 12] pid 1458 mulai, beban 60 ms
    [worker 12] pid 1458 progres 20%
Giliran 13: proses 13 (pid 1459) jatah 20 ms, sisa 60 ms
    [worker 13] pid 1459 mulai, beban 60 ms
    [worker 13] pid 1459 progres 20%
Giliran 14: proses 14 (pid 1460) jatah 20 ms, sisa 60 ms
    [worker 14] pid 1460 mulai, beban 60 ms
    [worker 14] pid 1460 progres 20%
Giliran 15: proses 15 (pid 1461) jatah 20 ms, sisa 60 ms
    [worker 15] pid 1461 mulai, beban 60 ms
    [worker 15] pid 1461 progres 20%
Giliran 16: proses 16 (pid 1462) jatah 20 ms, sisa 60 ms
    [worker 16] pid 1462 mulai, beban 60 ms
    [worker 16] pid 1462 progres 20%
Giliran 17: proses 1 (pid 1447) jatah 20 ms, sisa 40 ms
    [worker 1] pid 1447 progres 40%
    [worker 1] pid 1447 progres 60%
Giliran 18: proses 2 (pid 1448) jatah 20 ms, sisa 40 ms
    [worker 2] pid 1448 progres 40%
    [worker 2] pid 1448 progres 60%
Giliran 19: proses 3 (pid 1449) jatah 20 ms, sisa 40 ms
    [worker 3] pid 1449 progres 40%
    [worker 3] pid 1449 progres 60%
Giliran 20: proses 4 (pid 1450) jatah 20 ms, sisa 40 ms
    [worker 4] pid 1450 progres 40%
    [worker 4] pid 1450 progres 60%
Giliran 21: proses 5 (pid 1451) jatah 20 ms, sisa 40 ms
    [worker 5] pid 1451 progres 40%
    [worker 5] pid 1451 progres 60%
Giliran 22: proses 6 (pid 1452) jatah 20 ms, sisa 40 ms
    [worker 6] pid 1452 progres 40%
    [worker 6] pid 1452 progres 60%
Giliran 23: proses 7 (pid 1453) jatah 20 ms, sisa 40 ms
    [worker 7] pid 1453 progres 40%
    [worker 7] pid 1453 progres 60%
Giliran 24: proses 8 (pid 1454) jatah 20 ms, sisa 40 ms
    [worker 8] pid 1454 progres 40%
    [worker 8] pid 1454 progres 60%
Giliran 25: proses 9 (pid 1455) jatah 20 ms, sisa 40 ms
    [worker 9] pid 1455 progres 40%
    [worker 9] pid 1455 progres 60%
Giliran 26: proses 10 (pid 1456) jatah 20 ms, sisa 40 ms
    [worker 10] pid 1456 progres 40%
    [worker 10] pid 1456 progres 60%
Giliran 27: proses 11 (pid 1457) jatah 20 ms, sisa 40 ms
    [worker 11] pid 1457 progres 40%
    [worker 11] pid 1457 progres 60%
Giliran 28: proses 12 (pid 1458) jatah 20 ms, sisa 40 ms
    [worker 12] pid 1458 progres 40%
    [worker 12] pid 1458 progres 60%
Giliran 29: proses 13 (pid 1459) jatah 20 ms, sisa 40 ms
    [worker 13] pid 1459 progres 40%
    [worker 13] pid 1459 progres 60%
Giliran 30: proses 14 (pid 1460) jatah 20 ms, sisa 40 ms
    [worker 14] pid 1460 progres 40%
    [worker 14] pid 1460 progres 60%
Giliran 31: proses 15 (pid 1461) jatah 20 ms, sisa 40 ms
    [worker 15] pid 1461 progres 40%
    [worker 15] pid 1461 progres 60%
Giliran 32: proses 16 (pid 1462) jatah 20 ms, sisa 40 ms
    [worker 16] pid 1462 progres 40%
    [worker 16] pid 1462 progres 60%
Giliran 33: proses 1 (pid 1447) jatah 20 ms, sisa 20 ms
    [worker 1] pid 1447 progres 80%
Giliran 34: proses 2 (pid 1448) jatah 20 ms, sisa 20 ms
    [worker 2] pid 1448 progres 80%
Giliran 35: proses 3 (pid 1449) jatah 20 ms, sisa 20 ms
    [worker 3] pid 1449 progres 80%
Giliran 36: proses 4 (pid 1450) jatah 20 ms, sisa 20 ms
    [worker 4] pid 1450 progres 80%
Giliran 37: proses 5 (pid 1451) jatah 20 ms, sisa 20 ms
    [worker 5] pid 1451 progres 80%
Giliran 38: proses 6 (pid 1452) jatah 20 ms, sisa 20 ms
    [worker 6] pid 1452 progres 80%
Giliran 39: proses 7 (pid 1453) jatah 20 ms, sisa 20 ms
    [worker 7] pid 1453 progres 80%
Giliran 40: proses 8 (pid 1454) jatah 20 ms, sisa 20 ms
    [worker 8] pid 1454 progres 80%
Giliran 41: proses 9 (pid 1455) jatah 20 ms, sisa 20 ms
    [worker 9] pid 1455 progres 80%
Giliran 42: proses 10 (pid 1456) jatah 20 ms, sisa 20 ms
    [worker 10] pid 1456 progres 80%
Giliran 43: proses 11 (pid 1457) jatah 20 ms, sisa 20 ms
    [worker 11] pid 1457 progres 80%
Giliran 44: proses 12 (pid 1458) jatah 20 ms, sisa 20 ms
    [worker 12] pid 1458 progres 80%
Giliran 45: proses 13 (pid 1459) jatah 20 ms, sisa 20 ms
    [worker 13] pid 1459 progres 80%
Giliran 46: proses 14 (pid 1460) jatah 20 ms, sisa 20 ms
    [worker 14] pid 1460 progres 80%
Giliran 47: proses 15 (pid 1461) jatah 20 ms, sisa 20 ms
    [worker 15] pid 1461 progres 80%
Giliran 48: proses 16 (pid 1462) jatah 20 ms, sisa 20 ms
    [worker 16] pid 1462 progres 80%
Giliran 49: proses 1 (pid 1447) jatah 20 ms, sisa 0 ms
    [worker 1] pid 1447 progres 100%
    [worker 1] pid 1447 beban selesai
  proses 1 selesai setelah 4 giliran
Giliran 50: proses 2 (pid 1448) jatah 20 ms, sisa 0 ms
    [worker 2] pid 1448 progres 100%
    [worker 2] pid 1448 beban selesai
  proses 2 selesai setelah 4 giliran
Giliran 51: proses 3 (pid 1449) jatah 20 ms, sisa 0 ms
    [worker 3] pid 1449 progres 100%
    [worker 3] pid 1449 beban selesai
  proses 3 selesai setelah 4 giliran
Giliran 52: proses 4 (pid 1450) jatah 20 ms, sisa 0 ms
    [worker 4] pid 1450 progres 100%
    [worker 4] pid 1450 beban selesai
  proses 4 selesai setelah 4 giliran
Giliran 53: proses 5 (pid 1451) jatah 20 ms, sisa 0 ms
    [worker 5] pid 1451 progres 100%
    [worker 5] pid 1451 beban selesai
  proses 5 selesai setelah 4 giliran
Giliran 54: proses 6 (pid 1452) jatah 20 ms, sisa 0 ms
    [worker 6] pid 1452 progres 100%
    [worker 6] pid 1452 beban selesai
  proses 6 selesai setelah 4 giliran
Giliran 55: proses 7 (pid 1453) jatah 20 ms, sisa 0 ms
    [worker 7] pid 1453 progres 100%
    [worker 7] pid 1453 beban selesai
  proses 7 selesai setelah 4 giliran
Giliran 56: proses 8 (pid 1454) jatah 20 ms, sisa 0 ms
    [worker 8] pid 1454 progres 100%
    [worker 8] pid 1454 beban selesai
  proses 8 selesai setelah 4 giliran
Giliran 57: proses 9 (pid 1455) jatah 20 ms, sisa 0 ms
    [worker 9] pid 1455 progres 100%
    [worker 9] pid 1455 beban selesai
  proses 9 selesai setelah 4 giliran
Giliran 58: proses 10 (pid 1456) jatah 20 ms, sisa 0 ms
    [worker 10] pid 1456 progres 100%
    [worker 10] pid 1456 beban selesai
  proses 10 selesai setelah 4 giliran
Giliran 59: proses 11 (pid 1457) jatah 20 ms, sisa 0 ms
    [worker 11] pid 1457 progres 100%
    [worker 11] pid 1457 beban selesai
  proses 11 selesai setelah 4 giliran
Giliran 60: proses 12 (pid 1458) jatah 20 ms, sisa 0 ms
    [worker 12] pid 1458 progres 100%
    [worker 12] pid 1458 beban selesai
  proses 12 selesai setelah 4 giliran
Giliran 61: proses 13 (pid 1459) jatah 20 ms, sisa 0 ms
    [worker 13] pid 1459 progres 100%
    [worker 13] pid 1459 beban selesai
  proses 13 selesai setelah 4 giliran
Giliran 62: proses 14 (pid 1460) jatah 20 ms, sisa 0 ms
    [worker 14] pid 1460 progres 100%
    [worker 14] pid 1460 beban selesai
  proses 14 selesai setelah 4 giliran
Giliran 63: proses 15 (pid 1461) jatah 20 ms, sisa 0 ms
    [worker 15] pid 1461 progres 100%
    [worker 15] pid 1461 beban selesai
  proses 15 selesai setelah 4 giliran
Giliran 64: proses 16 (pid 1462) jatah 20 ms, sisa 0 ms
    [worker 16] pid 1462 progres 100%
    [worker 16] pid 1462 beban selesai
  proses 16 selesai setelah 4 giliran

Laporan hasil simulasi
proses  pid      giliran  waktu(ms)  selesai(ms)  status
1       1447     4        63         992          selesai
2       1448     4        62         994          selesai
3       1449     4        63         997          selesai
4       1450     4        63         1000         selesai
5       1451     4        63         1003         selesai
6       1452     4        62         1005         selesai
7       1453     4        63         1008         selesai
8       1454     4        63         1011         selesai
9       1455     4        63         1013         selesai
10      1456     4        62         1016         selesai
11      1457     4        63         1019         selesai
12      1458     4        63         1022         selesai
13      1459     4        62         1024         selesai
14      1460     4        62         1027         selesai
15      1461     4        62         1029         selesai
16      1462     4        62         1031         selesai
Total pergantian giliran: 64
Proses selesai: 16 dari 16
Proses gagal: 0
Giliran tercatat kernel: 64
Durasi simulasi: 1032 ms
```

Kode keluar: 0

## Penolakan Masukan Tidak Valid

### Jumlah proses nol

Perintah:

```bash
./build/timesharing -p 0
```

Keluaran:

```text
Jumlah proses tidak valid: 0. Harus bilangan bulat 1-16.
Time Sharing System v1.0.0
```

Kode keluar: 2

### Quantum bukan angka

Perintah:

```bash
./build/timesharing -q abc
```

Keluaran:

```text
Quantum (ms) tidak valid: abc. Harus bilangan bulat 10-2000.
Time Sharing System v1.0.0
```

Kode keluar: 2

### Opsi tidak dikenal

Perintah:

```bash
./build/timesharing --tidak-ada
```

Keluaran:

```text
Opsi tidak dikenal: --tidak-ada.
Jalankan ./build/timesharing --help untuk daftar opsi.
Time Sharing System v1.0.0
```

Kode keluar: 2

## Hasil Pengujian

### Uji unit antrean dan penjadwal

Perintah:

```bash
make --no-print-directory test
```

Keluaran:

```text
timeout --kill-after=2s 20s ./build/test_queue
Uji antrean proses dan penjadwalan Round Robin
PASS antrean memuat tiga proses
PASS proses keluar sesuai urutan masuk
PASS antrean kosong setelah semua diambil
PASS pid valid diterima
PASS pid duplikat ditolak
PASS pid nol ditolak
PASS antrean terisi penuh
PASS antrean penuh menolak proses baru
PASS proses di tengah dapat dihapus
PASS pid yang sudah dihapus tidak ditemukan
PASS pid terhapus tidak ada di antrean
PASS ukuran antrean berkurang satu
PASS urutan proses lain tetap terjaga
PASS antrean sirkular terisi kembali setelah berputar
PASS entri terdepan benar setelah berputar
PASS satu proses masuk antrean siap
PASS beban 250 ms dengan quantum 100 ms butuh 3 giliran
PASS antrean kosong setelah proses tunggal selesai
PASS satu proses tercatat selesai
PASS giliran berputar sesuai urutan antrean
PASS dua belas pergantian giliran tercatat
PASS empat proses masih menunggu giliran
PASS giliran kedua dan ketiga sesuai urutan
PASS proses yang selesai tidak kembali ke antrean
PASS dua proses tersisa di antrean
PASS proses selesai dilewati pada putaran berikutnya
PASS sisa kecil memakai jatah sisa
PASS sisa besar memakai satu quantum
PASS sisa waktu tidak pernah negatif

29 dari 29 pemeriksaan lulus
timeout --kill-after=2s 20s ./build/test_worker
    [worker 1] pid 1471 mulai, beban 50 ms
    [worker 1] pid 1471 progres 20%
    [worker 1] pid 1471 progres 40%
    [worker 1] pid 1471 progres 60%
    [worker 1] pid 1471 progres 80%
    [worker 1] pid 1471 progres 100%
    [worker 1] pid 1471 beban selesai
Pemeriksaan worker lulus
```

Kode keluar: 0

### Uji skenario aplikasi

Perintah:

```bash
bash tests/run_tests.sh
```

Keluaran:

```text
Membangun aplikasi dan program uji

Uji unit antrean dan penjadwal
PASS uji unit antrean dan round robin
PASS worker menunggu giliran dan dibersihkan
PASS timer gagal menghasilkan exit 1 tanpa anak tersisa

Skenario aplikasi
PASS satu proses
PASS empat proses bergiliran
PASS quantum lebih besar dari beban
PASS jumlah proses maksimum
PASS quantum minimum

Skenario masukan tidak valid
PASS jumlah proses nol ditolak
PASS jumlah proses di atas batas ditolak
PASS quantum bukan angka ditolak
PASS opsi tanpa nilai ditolak
PASS opsi tidak dikenal ditolak
PASS bantuan tersedia

14 dari 14 skenario lulus
```

Kode keluar: 0

