# Audit gerbang kualitas Mesin 2 v2

Dibuat 2026-12-18T22:20:41.382Z. Biaya: 0.15% per trade pulang-pergi.

## A. Audit retrospektif (IN-SAMPLE, bukan bukti)

> Aturan v2 dirancang setelah melihat jurnal ini, jadi angka di bawah pasti terlihat lebih baik daripada kenyataan ke depan. Hanya tiga gerbang yang bisa ditiru dari kolom tersimpan (tren searah, jarak entry, validitas); gerbang basi/BTC/batas harian butuh data candle dan tidak ikut. Sinyal sehari saling berkorelasi, jadi jumlah sinyal jauh lebih besar daripada jumlah sampel independen (hitungan minggu).

Minggu independen di data ini: 11. Interval bootstrap per minggu dengan kurang dari ~12 minggu tidak bisa diandalkan; lihat Wilson dan jumlah TP/SL mentah.

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| Semua sinyal v1 (setelah dedupe) | 505 | 279 | 87/144 | 38% [32%-44%] | +0.14 | [-0.11, +0.40] | +40.20 | 31.6 |
| Lolos gerbang (tiruan) | 89 | 69 | 28/25 | 53% [40%-66%] | +0.50 | [+0.16, +0.78] | +34.57 | 8.3 |
| Ditolak gerbang (tiruan) | 416 | 210 | 59/119 | 33% [27%-40%] | +0.03 | [-0.22, +0.29] | +5.63 | 33.3 |

### Per alasan penolakan (satu sinyal bisa punya lebih dari satu alasan)

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| ENTRY_TERLALU_JAUH | 341 | 142 | 44/76 | 37% [29%-46%] | +0.10 | [-0.17, +0.35] | +14.73 | 10.1 |
| MELAWAN_TREN_TANPA_KONFLUENSI | 182 | 125 | 27/79 | 25% [18%-35%] | -0.17 | [-0.41, +0.17] | -21.60 | 34.3 |

Bacaan jujur: bandingkan baris "Ditolak" dengan "Lolos". Bila yang ditolak memang jauh lebih buruk, hipotesis H3/H5 masuk akal untuk diuji ke depan. Belum lebih dari itu.

## B. Audit forward (keputusan gerbang dicatat sebelum hasil ada)

- Kandidat v1 yang punya keputusan gerbang: 377 (selesai 336, terisi 194 dari syarat 150; minggu 8 dari 20)

**TERKUNCI.** Perbandingan lolos vs ditolak disembunyikan sampai syarat evaluasi terpenuhi, supaya gerbang tidak diubah-ubah berdasarkan hasil sementara. `--peek` tersedia tetapi hasilnya TIDAK SAH.
