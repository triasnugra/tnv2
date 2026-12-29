# Audit gerbang kualitas Mesin 2 v2

Dibuat 2026-12-29T16:27:33.760Z. Biaya: 0.15% per trade pulang-pergi.

## A. Audit retrospektif (IN-SAMPLE, bukan bukti)

> Aturan v2 dirancang setelah melihat jurnal ini, jadi angka di bawah pasti terlihat lebih baik daripada kenyataan ke depan. Hanya tiga gerbang yang bisa ditiru dari kolom tersimpan (tren searah, jarak entry, validitas); gerbang basi/BTC/batas harian butuh data candle dan tidak ikut. Sinyal sehari saling berkorelasi, jadi jumlah sinyal jauh lebih besar daripada jumlah sampel independen (hitungan minggu).

Minggu independen di data ini: 12. Interval bootstrap per minggu dengan kurang dari ~12 minggu tidak bisa diandalkan; lihat Wilson dan jumlah TP/SL mentah.

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| Semua sinyal v1 (setelah dedupe) | 587 | 302 | 90/156 | 37% [31%-43%] | +0.11 | [-0.13, +0.35] | +33.23 | 31.6 |
| Lolos gerbang (tiruan) | 94 | 72 | 30/25 | 55% [42%-67%] | +0.52 | [+0.19, +0.79] | +37.62 | 8.3 |
| Ditolak gerbang (tiruan) | 493 | 230 | 60/131 | 31% [25%-38%] | -0.02 | [-0.25, +0.23] | -4.39 | 33.3 |

### Per alasan penolakan (satu sinyal bisa punya lebih dari satu alasan)

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| ENTRY_TERLALU_JAUH | 409 | 154 | 45/82 | 35% [28%-44%] | +0.07 | [-0.20, +0.32] | +10.82 | 16.2 |
| MELAWAN_TREN_TANPA_KONFLUENSI | 218 | 137 | 27/86 | 24% [17%-33%] | -0.20 | [-0.41, +0.08] | -27.90 | 34.3 |

Bacaan jujur: bandingkan baris "Ditolak" dengan "Lolos". Bila yang ditolak memang jauh lebih buruk, hipotesis H3/H5 masuk akal untuk diuji ke depan. Belum lebih dari itu.

## B. Audit forward (keputusan gerbang dicatat sebelum hasil ada)

- Kandidat v1 yang punya keputusan gerbang: 459 (selesai 414, terisi 217 dari syarat 150; minggu 9 dari 20)

**TERKUNCI.** Perbandingan lolos vs ditolak disembunyikan sampai syarat evaluasi terpenuhi, supaya gerbang tidak diubah-ubah berdasarkan hasil sementara. `--peek` tersedia tetapi hasilnya TIDAK SAH.
