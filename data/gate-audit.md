# Audit gerbang kualitas Mesin 2 v2

Dibuat 2026-12-30T02:57:07.226Z. Biaya: 0.15% per trade pulang-pergi.

## A. Audit retrospektif (IN-SAMPLE, bukan bukti)

> Aturan v2 dirancang setelah melihat jurnal ini, jadi angka di bawah pasti terlihat lebih baik daripada kenyataan ke depan. Hanya tiga gerbang yang bisa ditiru dari kolom tersimpan (tren searah, jarak entry, validitas); gerbang basi/BTC/batas harian butuh data candle dan tidak ikut. Sinyal sehari saling berkorelasi, jadi jumlah sinyal jauh lebih besar daripada jumlah sampel independen (hitungan minggu).

Minggu independen di data ini: 12. Interval bootstrap per minggu dengan kurang dari ~12 minggu tidak bisa diandalkan; lihat Wilson dan jumlah TP/SL mentah.

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| Semua sinyal v1 (setelah dedupe) | 594 | 303 | 91/156 | 37% [31%-43%] | +0.12 | [-0.12, +0.35] | +35.20 | 31.6 |
| Lolos gerbang (tiruan) | 96 | 72 | 30/25 | 55% [42%-67%] | +0.52 | [+0.19, +0.79] | +37.62 | 8.3 |
| Ditolak gerbang (tiruan) | 498 | 231 | 61/131 | 32% [26%-39%] | -0.01 | [-0.24, +0.24] | -2.42 | 33.3 |

### Per alasan penolakan (satu sinyal bisa punya lebih dari satu alasan)

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| ENTRY_TERLALU_JAUH | 414 | 155 | 46/82 | 36% [28%-45%] | +0.08 | [-0.18, +0.33] | +12.79 | 16.2 |
| MELAWAN_TREN_TANPA_KONFLUENSI | 221 | 137 | 27/86 | 24% [17%-33%] | -0.20 | [-0.41, +0.08] | -27.90 | 34.3 |

Bacaan jujur: bandingkan baris "Ditolak" dengan "Lolos". Bila yang ditolak memang jauh lebih buruk, hipotesis H3/H5 masuk akal untuk diuji ke depan. Belum lebih dari itu.

## B. Audit forward (keputusan gerbang dicatat sebelum hasil ada)

- Kandidat v1 yang punya keputusan gerbang: 466 (selesai 415, terisi 218 dari syarat 150; minggu 9 dari 20)

**TERKUNCI.** Perbandingan lolos vs ditolak disembunyikan sampai syarat evaluasi terpenuhi, supaya gerbang tidak diubah-ubah berdasarkan hasil sementara. `--peek` tersedia tetapi hasilnya TIDAK SAH.
