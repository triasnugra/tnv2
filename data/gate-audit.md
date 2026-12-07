# Audit gerbang kualitas Mesin 2 v2

Dibuat 2026-12-07T07:26:14.972Z. Biaya: 0.15% per trade pulang-pergi.

## A. Audit retrospektif (IN-SAMPLE, bukan bukti)

> Aturan v2 dirancang setelah melihat jurnal ini, jadi angka di bawah pasti terlihat lebih baik daripada kenyataan ke depan. Hanya tiga gerbang yang bisa ditiru dari kolom tersimpan (tren searah, jarak entry, validitas); gerbang basi/BTC/batas harian butuh data candle dan tidak ikut. Sinyal sehari saling berkorelasi, jadi jumlah sinyal jauh lebih besar daripada jumlah sampel independen (hitungan minggu).

Minggu independen di data ini: 9. Interval bootstrap per minggu dengan kurang dari ~12 minggu tidak bisa diandalkan; lihat Wilson dan jumlah TP/SL mentah.

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| Semua sinyal v1 (setelah dedupe) | 416 | 233 | 70/118 | 37% [31%-44%] | +0.15 | [-0.15, +0.43] | +34.73 | 31.6 |
| Lolos gerbang (tiruan) | 74 | 59 | 24/19 | 56% [41%-70%] | +0.56 | [+0.20, +0.87] | +32.93 | 4.1 |
| Ditolak gerbang (tiruan) | 342 | 174 | 46/99 | 32% [25%-40%] | +0.01 | [-0.28, +0.32] | +1.80 | 33.3 |

### Per alasan penolakan (satu sinyal bisa punya lebih dari satu alasan)

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| ENTRY_TERLALU_JAUH | 282 | 116 | 37/59 | 39% [29%-49%] | +0.17 | [-0.13, +0.42] | +19.26 | 9.2 |
| MELAWAN_TREN_TANPA_KONFLUENSI | 144 | 109 | 21/70 | 23% [16%-33%] | -0.22 | [-0.47, +0.18] | -23.74 | 34.2 |

Bacaan jujur: bandingkan baris "Ditolak" dengan "Lolos". Bila yang ditolak memang jauh lebih buruk, hipotesis H3/H5 masuk akal untuk diuji ke depan. Belum lebih dari itu.

## B. Audit forward (keputusan gerbang dicatat sebelum hasil ada)

- Kandidat v1 yang punya keputusan gerbang: 287 (selesai 242, terisi 148 dari syarat 150; minggu 6 dari 20)

**TERKUNCI.** Perbandingan lolos vs ditolak disembunyikan sampai syarat evaluasi terpenuhi, supaya gerbang tidak diubah-ubah berdasarkan hasil sementara. `--peek` tersedia tetapi hasilnya TIDAK SAH.
