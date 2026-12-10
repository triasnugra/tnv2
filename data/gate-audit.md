# Audit gerbang kualitas Mesin 2 v2

Dibuat 2026-12-10T08:10:41.262Z. Biaya: 0.15% per trade pulang-pergi.

## A. Audit retrospektif (IN-SAMPLE, bukan bukti)

> Aturan v2 dirancang setelah melihat jurnal ini, jadi angka di bawah pasti terlihat lebih baik daripada kenyataan ke depan. Hanya tiga gerbang yang bisa ditiru dari kolom tersimpan (tren searah, jarak entry, validitas); gerbang basi/BTC/batas harian butuh data candle dan tidak ikut. Sinyal sehari saling berkorelasi, jadi jumlah sinyal jauh lebih besar daripada jumlah sampel independen (hitungan minggu).

Minggu independen di data ini: 10. Interval bootstrap per minggu dengan kurang dari ~12 minggu tidak bisa diandalkan; lihat Wilson dan jumlah TP/SL mentah.

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| Semua sinyal v1 (setelah dedupe) | 430 | 237 | 72/119 | 38% [31%-45%] | +0.16 | [-0.13, +0.45] | +37.27 | 31.6 |
| Lolos gerbang (tiruan) | 76 | 60 | 24/20 | 55% [40%-68%] | +0.53 | [+0.17, +0.86] | +31.91 | 5.1 |
| Ditolak gerbang (tiruan) | 354 | 177 | 48/99 | 33% [26%-41%] | +0.03 | [-0.25, +0.35] | +5.36 | 33.3 |

### Per alasan penolakan (satu sinyal bisa punya lebih dari satu alasan)

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| ENTRY_TERLALU_JAUH | 293 | 119 | 39/59 | 40% [31%-50%] | +0.19 | [-0.09, +0.44] | +22.82 | 9.2 |
| MELAWAN_TREN_TANPA_KONFLUENSI | 150 | 109 | 21/70 | 23% [16%-33%] | -0.22 | [-0.47, +0.18] | -23.74 | 34.2 |

Bacaan jujur: bandingkan baris "Ditolak" dengan "Lolos". Bila yang ditolak memang jauh lebih buruk, hipotesis H3/H5 masuk akal untuk diuji ke depan. Belum lebih dari itu.

## B. Audit forward (keputusan gerbang dicatat sebelum hasil ada)

- Kandidat v1 yang punya keputusan gerbang: 302 (selesai 256, terisi 152 dari syarat 150; minggu 7 dari 20)

**TERKUNCI.** Perbandingan lolos vs ditolak disembunyikan sampai syarat evaluasi terpenuhi, supaya gerbang tidak diubah-ubah berdasarkan hasil sementara. `--peek` tersedia tetapi hasilnya TIDAK SAH.
