# Audit gerbang kualitas Mesin 2 v2

Dibuat 2026-12-04T07:20:09.400Z. Biaya: 0.15% per trade pulang-pergi.

## A. Audit retrospektif (IN-SAMPLE, bukan bukti)

> Aturan v2 dirancang setelah melihat jurnal ini, jadi angka di bawah pasti terlihat lebih baik daripada kenyataan ke depan. Hanya tiga gerbang yang bisa ditiru dari kolom tersimpan (tren searah, jarak entry, validitas); gerbang basi/BTC/batas harian butuh data candle dan tidak ikut. Sinyal sehari saling berkorelasi, jadi jumlah sinyal jauh lebih besar daripada jumlah sampel independen (hitungan minggu).

Minggu independen di data ini: 9. Interval bootstrap per minggu dengan kurang dari ~12 minggu tidak bisa diandalkan; lihat Wilson dan jumlah TP/SL mentah.

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| Semua sinyal v1 (setelah dedupe) | 397 | 223 | 68/110 | 38% [31%-46%] | +0.18 | [-0.15, +0.49] | +39.07 | 31.6 |
| Lolos gerbang (tiruan) | 73 | 56 | 24/16 | 60% [45%-74%] | +0.64 | [+0.25, +0.97] | +36.04 | 4.1 |
| Ditolak gerbang (tiruan) | 324 | 167 | 44/94 | 32% [25%-40%] | +0.02 | [-0.30, +0.36] | +3.03 | 33.3 |

### Per alasan penolakan (satu sinyal bisa punya lebih dari satu alasan)

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| ENTRY_TERLALU_JAUH | 264 | 109 | 35/54 | 39% [30%-50%] | +0.19 | [-0.14, +0.46] | +20.49 | 9.2 |
| MELAWAN_TREN_TANPA_KONFLUENSI | 140 | 106 | 21/67 | 24% [16%-34%] | -0.19 | [-0.46, +0.22] | -20.63 | 34.2 |

Bacaan jujur: bandingkan baris "Ditolak" dengan "Lolos". Bila yang ditolak memang jauh lebih buruk, hipotesis H3/H5 masuk akal untuk diuji ke depan. Belum lebih dari itu.

## B. Audit forward (keputusan gerbang dicatat sebelum hasil ada)

- Kandidat v1 yang punya keputusan gerbang: 268 (selesai 228, terisi 138 dari syarat 150; minggu 6 dari 20)

**TERKUNCI.** Perbandingan lolos vs ditolak disembunyikan sampai syarat evaluasi terpenuhi, supaya gerbang tidak diubah-ubah berdasarkan hasil sementara. `--peek` tersedia tetapi hasilnya TIDAK SAH.
