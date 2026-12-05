# Audit gerbang kualitas Mesin 2 v2

Dibuat 2026-12-05T23:56:34.201Z. Biaya: 0.15% per trade pulang-pergi.

## A. Audit retrospektif (IN-SAMPLE, bukan bukti)

> Aturan v2 dirancang setelah melihat jurnal ini, jadi angka di bawah pasti terlihat lebih baik daripada kenyataan ke depan. Hanya tiga gerbang yang bisa ditiru dari kolom tersimpan (tren searah, jarak entry, validitas); gerbang basi/BTC/batas harian butuh data candle dan tidak ikut. Sinyal sehari saling berkorelasi, jadi jumlah sinyal jauh lebih besar daripada jumlah sampel independen (hitungan minggu).

Minggu independen di data ini: 9. Interval bootstrap per minggu dengan kurang dari ~12 minggu tidak bisa diandalkan; lihat Wilson dan jumlah TP/SL mentah.

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| Semua sinyal v1 (setelah dedupe) | 406 | 231 | 70/116 | 38% [31%-45%] | +0.16 | [-0.15, +0.45] | +36.81 | 31.6 |
| Lolos gerbang (tiruan) | 73 | 58 | 24/18 | 57% [42%-71%] | +0.59 | [+0.22, +0.90] | +33.96 | 4.1 |
| Ditolak gerbang (tiruan) | 333 | 173 | 46/98 | 32% [25%-40%] | +0.02 | [-0.28, +0.33] | +2.85 | 33.3 |

### Per alasan penolakan (satu sinyal bisa punya lebih dari satu alasan)

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| ENTRY_TERLALU_JAUH | 273 | 115 | 37/58 | 39% [30%-49%] | +0.18 | [-0.12, +0.42] | +20.31 | 9.2 |
| MELAWAN_TREN_TANPA_KONFLUENSI | 141 | 109 | 21/70 | 23% [16%-33%] | -0.22 | [-0.47, +0.18] | -23.74 | 34.2 |

Bacaan jujur: bandingkan baris "Ditolak" dengan "Lolos". Bila yang ditolak memang jauh lebih buruk, hipotesis H3/H5 masuk akal untuk diuji ke depan. Belum lebih dari itu.

## B. Audit forward (keputusan gerbang dicatat sebelum hasil ada)

- Kandidat v1 yang punya keputusan gerbang: 277 (selesai 240, terisi 146 dari syarat 150; minggu 6 dari 20)

**TERKUNCI.** Perbandingan lolos vs ditolak disembunyikan sampai syarat evaluasi terpenuhi, supaya gerbang tidak diubah-ubah berdasarkan hasil sementara. `--peek` tersedia tetapi hasilnya TIDAK SAH.
