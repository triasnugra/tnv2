# Audit gerbang kualitas Mesin 2 v2

Dibuat 2027-01-02T13:21:47.871Z. Biaya: 0.15% per trade pulang-pergi.

## A. Audit retrospektif (IN-SAMPLE, bukan bukti)

> Aturan v2 dirancang setelah melihat jurnal ini, jadi angka di bawah pasti terlihat lebih baik daripada kenyataan ke depan. Hanya tiga gerbang yang bisa ditiru dari kolom tersimpan (tren searah, jarak entry, validitas); gerbang basi/BTC/batas harian butuh data candle dan tidak ikut. Sinyal sehari saling berkorelasi, jadi jumlah sinyal jauh lebih besar daripada jumlah sampel independen (hitungan minggu).

Minggu independen di data ini: 13. Interval bootstrap per minggu dengan kurang dari ~12 minggu tidak bisa diandalkan; lihat Wilson dan jumlah TP/SL mentah.

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| Semua sinyal v1 (setelah dedupe) | 630 | 323 | 95/167 | 36% [31%-42%] | +0.10 | [-0.11, +0.33] | +33.43 | 31.6 |
| Lolos gerbang (tiruan) | 104 | 75 | 32/26 | 55% [42%-67%] | +0.54 | [+0.25, +0.81] | +40.50 | 8.3 |
| Ditolak gerbang (tiruan) | 526 | 248 | 63/141 | 31% [25%-38%] | -0.03 | [-0.24, +0.20] | -7.07 | 33.3 |

### Per alasan penolakan (satu sinyal bisa punya lebih dari satu alasan)

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| ENTRY_TERLALU_JAUH | 438 | 169 | 48/90 | 35% [27%-43%] | +0.05 | [-0.20, +0.29] | +9.27 | 16.2 |
| MELAWAN_TREN_TANPA_KONFLUENSI | 233 | 147 | 27/94 | 22% [16%-31%] | -0.24 | [-0.45, +0.03] | -35.54 | 38.8 |

Bacaan jujur: bandingkan baris "Ditolak" dengan "Lolos". Bila yang ditolak memang jauh lebih buruk, hipotesis H3/H5 masuk akal untuk diuji ke depan. Belum lebih dari itu.

## B. Audit forward (keputusan gerbang dicatat sebelum hasil ada)

- Kandidat v1 yang punya keputusan gerbang: 502 (selesai 454, terisi 238 dari syarat 150; minggu 10 dari 20)

**TERKUNCI.** Perbandingan lolos vs ditolak disembunyikan sampai syarat evaluasi terpenuhi, supaya gerbang tidak diubah-ubah berdasarkan hasil sementara. `--peek` tersedia tetapi hasilnya TIDAK SAH.
