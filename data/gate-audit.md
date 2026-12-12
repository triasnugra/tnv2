# Audit gerbang kualitas Mesin 2 v2

Dibuat 2026-12-12T09:19:00.908Z. Biaya: 0.15% per trade pulang-pergi.

## A. Audit retrospektif (IN-SAMPLE, bukan bukti)

> Aturan v2 dirancang setelah melihat jurnal ini, jadi angka di bawah pasti terlihat lebih baik daripada kenyataan ke depan. Hanya tiga gerbang yang bisa ditiru dari kolom tersimpan (tren searah, jarak entry, validitas); gerbang basi/BTC/batas harian butuh data candle dan tidak ikut. Sinyal sehari saling berkorelasi, jadi jumlah sinyal jauh lebih besar daripada jumlah sampel independen (hitungan minggu).

Minggu independen di data ini: 10. Interval bootstrap per minggu dengan kurang dari ~12 minggu tidak bisa diandalkan; lihat Wilson dan jumlah TP/SL mentah.

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| Semua sinyal v1 (setelah dedupe) | 459 | 247 | 74/127 | 37% [30%-44%] | +0.13 | [-0.15, +0.42] | +32.86 | 31.6 |
| Lolos gerbang (tiruan) | 81 | 62 | 24/22 | 52% [38%-66%] | +0.48 | [+0.10, +0.81] | +29.83 | 7.2 |
| Ditolak gerbang (tiruan) | 378 | 185 | 50/105 | 32% [25%-40%] | +0.02 | [-0.27, +0.31] | +3.04 | 33.3 |

### Per alasan penolakan (satu sinyal bisa punya lebih dari satu alasan)

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| ENTRY_TERLALU_JAUH | 312 | 127 | 41/65 | 39% [30%-48%] | +0.16 | [-0.12, +0.39] | +20.50 | 9.2 |
| MELAWAN_TREN_TANPA_KONFLUENSI | 159 | 111 | 21/72 | 23% [15%-32%] | -0.23 | [-0.47, +0.14] | -25.80 | 34.2 |

Bacaan jujur: bandingkan baris "Ditolak" dengan "Lolos". Bila yang ditolak memang jauh lebih buruk, hipotesis H3/H5 masuk akal untuk diuji ke depan. Belum lebih dari itu.

## B. Audit forward (keputusan gerbang dicatat sebelum hasil ada)

- Kandidat v1 yang punya keputusan gerbang: 331 (selesai 287, terisi 162 dari syarat 150; minggu 7 dari 20)

**TERKUNCI.** Perbandingan lolos vs ditolak disembunyikan sampai syarat evaluasi terpenuhi, supaya gerbang tidak diubah-ubah berdasarkan hasil sementara. `--peek` tersedia tetapi hasilnya TIDAK SAH.
