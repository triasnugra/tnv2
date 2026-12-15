# Audit gerbang kualitas Mesin 2 v2

Dibuat 2026-12-15T10:58:43.212Z. Biaya: 0.15% per trade pulang-pergi.

## A. Audit retrospektif (IN-SAMPLE, bukan bukti)

> Aturan v2 dirancang setelah melihat jurnal ini, jadi angka di bawah pasti terlihat lebih baik daripada kenyataan ke depan. Hanya tiga gerbang yang bisa ditiru dari kolom tersimpan (tren searah, jarak entry, validitas); gerbang basi/BTC/batas harian butuh data candle dan tidak ikut. Sinyal sehari saling berkorelasi, jadi jumlah sinyal jauh lebih besar daripada jumlah sampel independen (hitungan minggu).

Minggu independen di data ini: 10. Interval bootstrap per minggu dengan kurang dari ~12 minggu tidak bisa diandalkan; lihat Wilson dan jumlah TP/SL mentah.

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| Semua sinyal v1 (setelah dedupe) | 472 | 259 | 77/135 | 36% [30%-43%] | +0.12 | [-0.16, +0.40] | +30.18 | 31.6 |
| Lolos gerbang (tiruan) | 82 | 65 | 26/23 | 53% [39%-66%] | +0.50 | [+0.17, +0.82] | +32.70 | 8.3 |
| Ditolak gerbang (tiruan) | 390 | 194 | 51/112 | 31% [25%-39%] | -0.01 | [-0.29, +0.28] | -2.52 | 33.3 |

### Per alasan penolakan (satu sinyal bisa punya lebih dari satu alasan)

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| ENTRY_TERLALU_JAUH | 322 | 134 | 42/70 | 38% [29%-47%] | +0.13 | [-0.16, +0.38] | +17.04 | 9.2 |
| MELAWAN_TREN_TANPA_KONFLUENSI | 165 | 116 | 21/77 | 21% [14%-31%] | -0.27 | [-0.51, +0.09] | -31.01 | 34.3 |

Bacaan jujur: bandingkan baris "Ditolak" dengan "Lolos". Bila yang ditolak memang jauh lebih buruk, hipotesis H3/H5 masuk akal untuk diuji ke depan. Belum lebih dari itu.

## B. Audit forward (keputusan gerbang dicatat sebelum hasil ada)

- Kandidat v1 yang punya keputusan gerbang: 344 (selesai 305, terisi 174 dari syarat 150; minggu 7 dari 20)

**TERKUNCI.** Perbandingan lolos vs ditolak disembunyikan sampai syarat evaluasi terpenuhi, supaya gerbang tidak diubah-ubah berdasarkan hasil sementara. `--peek` tersedia tetapi hasilnya TIDAK SAH.
