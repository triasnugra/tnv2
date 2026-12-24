# Audit gerbang kualitas Mesin 2 v2

Dibuat 2026-12-24T10:51:38.848Z. Biaya: 0.15% per trade pulang-pergi.

## A. Audit retrospektif (IN-SAMPLE, bukan bukti)

> Aturan v2 dirancang setelah melihat jurnal ini, jadi angka di bawah pasti terlihat lebih baik daripada kenyataan ke depan. Hanya tiga gerbang yang bisa ditiru dari kolom tersimpan (tren searah, jarak entry, validitas); gerbang basi/BTC/batas harian butuh data candle dan tidak ikut. Sinyal sehari saling berkorelasi, jadi jumlah sinyal jauh lebih besar daripada jumlah sampel independen (hitungan minggu).

Minggu independen di data ini: 12. Interval bootstrap per minggu dengan kurang dari ~12 minggu tidak bisa diandalkan; lihat Wilson dan jumlah TP/SL mentah.

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| Semua sinyal v1 (setelah dedupe) | 551 | 295 | 90/153 | 37% [31%-43%] | +0.12 | [-0.11, +0.37] | +36.75 | 31.6 |
| Lolos gerbang (tiruan) | 92 | 71 | 30/25 | 55% [42%-67%] | +0.54 | [+0.20, +0.82] | +38.47 | 8.3 |
| Ditolak gerbang (tiruan) | 459 | 224 | 60/128 | 32% [26%-39%] | -0.01 | [-0.24, +0.25] | -1.72 | 33.3 |

### Per alasan penolakan (satu sinyal bisa punya lebih dari satu alasan)

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| ENTRY_TERLALU_JAUH | 379 | 152 | 45/81 | 36% [28%-44%] | +0.08 | [-0.20, +0.33] | +11.50 | 16.2 |
| MELAWAN_TREN_TANPA_KONFLUENSI | 200 | 132 | 27/84 | 24% [17%-33%] | -0.20 | [-0.42, +0.12] | -26.24 | 34.3 |

Bacaan jujur: bandingkan baris "Ditolak" dengan "Lolos". Bila yang ditolak memang jauh lebih buruk, hipotesis H3/H5 masuk akal untuk diuji ke depan. Belum lebih dari itu.

## B. Audit forward (keputusan gerbang dicatat sebelum hasil ada)

- Kandidat v1 yang punya keputusan gerbang: 423 (selesai 373, terisi 210 dari syarat 150; minggu 9 dari 20)

**TERKUNCI.** Perbandingan lolos vs ditolak disembunyikan sampai syarat evaluasi terpenuhi, supaya gerbang tidak diubah-ubah berdasarkan hasil sementara. `--peek` tersedia tetapi hasilnya TIDAK SAH.
