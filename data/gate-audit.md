# Audit gerbang kualitas Mesin 2 v2

Dibuat 2026-12-22T17:55:13.200Z. Biaya: 0.15% per trade pulang-pergi.

## A. Audit retrospektif (IN-SAMPLE, bukan bukti)

> Aturan v2 dirancang setelah melihat jurnal ini, jadi angka di bawah pasti terlihat lebih baik daripada kenyataan ke depan. Hanya tiga gerbang yang bisa ditiru dari kolom tersimpan (tren searah, jarak entry, validitas); gerbang basi/BTC/batas harian butuh data candle dan tidak ikut. Sinyal sehari saling berkorelasi, jadi jumlah sinyal jauh lebih besar daripada jumlah sampel independen (hitungan minggu).

Minggu independen di data ini: 12. Interval bootstrap per minggu dengan kurang dari ~12 minggu tidak bisa diandalkan; lihat Wilson dan jumlah TP/SL mentah.

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| Semua sinyal v1 (setelah dedupe) | 539 | 290 | 89/152 | 37% [31%-43%] | +0.12 | [-0.12, +0.37] | +34.79 | 31.6 |
| Lolos gerbang (tiruan) | 91 | 71 | 30/25 | 55% [42%-67%] | +0.54 | [+0.20, +0.82] | +38.47 | 8.3 |
| Ditolak gerbang (tiruan) | 448 | 219 | 59/127 | 32% [25%-39%] | -0.02 | [-0.26, +0.25] | -3.67 | 33.3 |

### Per alasan penolakan (satu sinyal bisa punya lebih dari satu alasan)

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| ENTRY_TERLALU_JAUH | 369 | 148 | 44/81 | 35% [27%-44%] | +0.06 | [-0.24, +0.32] | +8.54 | 16.2 |
| MELAWAN_TREN_TANPA_KONFLUENSI | 195 | 129 | 27/83 | 25% [17%-33%] | -0.20 | [-0.42, +0.12] | -25.76 | 34.3 |

Bacaan jujur: bandingkan baris "Ditolak" dengan "Lolos". Bila yang ditolak memang jauh lebih buruk, hipotesis H3/H5 masuk akal untuk diuji ke depan. Belum lebih dari itu.

## B. Audit forward (keputusan gerbang dicatat sebelum hasil ada)

- Kandidat v1 yang punya keputusan gerbang: 411 (selesai 359, terisi 205 dari syarat 150; minggu 9 dari 20)

**TERKUNCI.** Perbandingan lolos vs ditolak disembunyikan sampai syarat evaluasi terpenuhi, supaya gerbang tidak diubah-ubah berdasarkan hasil sementara. `--peek` tersedia tetapi hasilnya TIDAK SAH.
