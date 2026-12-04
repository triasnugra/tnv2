# Audit gerbang kualitas Mesin 2 v2

Dibuat 2026-12-04T23:27:49.213Z. Biaya: 0.15% per trade pulang-pergi.

## A. Audit retrospektif (IN-SAMPLE, bukan bukti)

> Aturan v2 dirancang setelah melihat jurnal ini, jadi angka di bawah pasti terlihat lebih baik daripada kenyataan ke depan. Hanya tiga gerbang yang bisa ditiru dari kolom tersimpan (tren searah, jarak entry, validitas); gerbang basi/BTC/batas harian butuh data candle dan tidak ikut. Sinyal sehari saling berkorelasi, jadi jumlah sinyal jauh lebih besar daripada jumlah sampel independen (hitungan minggu).

Minggu independen di data ini: 9. Interval bootstrap per minggu dengan kurang dari ~12 minggu tidak bisa diandalkan; lihat Wilson dan jumlah TP/SL mentah.

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| Semua sinyal v1 (setelah dedupe) | 397 | 229 | 68/116 | 37% [30%-44%] | +0.14 | [-0.17, +0.43] | +32.84 | 31.6 |
| Lolos gerbang (tiruan) | 73 | 58 | 24/18 | 57% [42%-71%] | +0.59 | [+0.22, +0.90] | +33.96 | 4.1 |
| Ditolak gerbang (tiruan) | 324 | 171 | 44/98 | 31% [24%-39%] | -0.01 | [-0.31, +0.32] | -1.12 | 33.3 |

### Per alasan penolakan (satu sinyal bisa punya lebih dari satu alasan)

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| ENTRY_TERLALU_JAUH | 264 | 113 | 35/58 | 38% [28%-48%] | +0.14 | [-0.19, +0.41] | +16.34 | 9.2 |
| MELAWAN_TREN_TANPA_KONFLUENSI | 140 | 109 | 21/70 | 23% [16%-33%] | -0.22 | [-0.47, +0.18] | -23.74 | 34.2 |

Bacaan jujur: bandingkan baris "Ditolak" dengan "Lolos". Bila yang ditolak memang jauh lebih buruk, hipotesis H3/H5 masuk akal untuk diuji ke depan. Belum lebih dari itu.

## B. Audit forward (keputusan gerbang dicatat sebelum hasil ada)

- Kandidat v1 yang punya keputusan gerbang: 268 (selesai 234, terisi 144 dari syarat 150; minggu 6 dari 20)

**TERKUNCI.** Perbandingan lolos vs ditolak disembunyikan sampai syarat evaluasi terpenuhi, supaya gerbang tidak diubah-ubah berdasarkan hasil sementara. `--peek` tersedia tetapi hasilnya TIDAK SAH.
