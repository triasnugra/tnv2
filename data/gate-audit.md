# Audit gerbang kualitas Mesin 2 v2

Dibuat 2026-12-16T15:55:36.418Z. Biaya: 0.15% per trade pulang-pergi.

## A. Audit retrospektif (IN-SAMPLE, bukan bukti)

> Aturan v2 dirancang setelah melihat jurnal ini, jadi angka di bawah pasti terlihat lebih baik daripada kenyataan ke depan. Hanya tiga gerbang yang bisa ditiru dari kolom tersimpan (tren searah, jarak entry, validitas); gerbang basi/BTC/batas harian butuh data candle dan tidak ikut. Sinyal sehari saling berkorelasi, jadi jumlah sinyal jauh lebih besar daripada jumlah sampel independen (hitungan minggu).

Minggu independen di data ini: 11. Interval bootstrap per minggu dengan kurang dari ~12 minggu tidak bisa diandalkan; lihat Wilson dan jumlah TP/SL mentah.

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| Semua sinyal v1 (setelah dedupe) | 485 | 264 | 81/136 | 37% [31%-44%] | +0.14 | [-0.13, +0.41] | +36.95 | 31.6 |
| Lolos gerbang (tiruan) | 86 | 66 | 27/23 | 54% [40%-67%] | +0.52 | [+0.17, +0.82] | +34.65 | 8.3 |
| Ditolak gerbang (tiruan) | 399 | 198 | 54/113 | 32% [26%-40%] | +0.01 | [-0.25, +0.30] | +2.31 | 33.3 |

### Per alasan penolakan (satu sinyal bisa punya lebih dari satu alasan)

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| ENTRY_TERLALU_JAUH | 328 | 136 | 43/71 | 38% [29%-47%] | +0.13 | [-0.14, +0.38] | +17.97 | 9.2 |
| MELAWAN_TREN_TANPA_KONFLUENSI | 173 | 118 | 23/77 | 23% [16%-32%] | -0.23 | [-0.46, +0.12] | -27.11 | 34.3 |

Bacaan jujur: bandingkan baris "Ditolak" dengan "Lolos". Bila yang ditolak memang jauh lebih buruk, hipotesis H3/H5 masuk akal untuk diuji ke depan. Belum lebih dari itu.

## B. Audit forward (keputusan gerbang dicatat sebelum hasil ada)

- Kandidat v1 yang punya keputusan gerbang: 357 (selesai 312, terisi 179 dari syarat 150; minggu 8 dari 20)

**TERKUNCI.** Perbandingan lolos vs ditolak disembunyikan sampai syarat evaluasi terpenuhi, supaya gerbang tidak diubah-ubah berdasarkan hasil sementara. `--peek` tersedia tetapi hasilnya TIDAK SAH.
