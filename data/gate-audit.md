# Audit gerbang kualitas Mesin 2 v2

Dibuat 2026-12-30T23:55:54.720Z. Biaya: 0.15% per trade pulang-pergi.

## A. Audit retrospektif (IN-SAMPLE, bukan bukti)

> Aturan v2 dirancang setelah melihat jurnal ini, jadi angka di bawah pasti terlihat lebih baik daripada kenyataan ke depan. Hanya tiga gerbang yang bisa ditiru dari kolom tersimpan (tren searah, jarak entry, validitas); gerbang basi/BTC/batas harian butuh data candle dan tidak ikut. Sinyal sehari saling berkorelasi, jadi jumlah sinyal jauh lebih besar daripada jumlah sampel independen (hitungan minggu).

Minggu independen di data ini: 12. Interval bootstrap per minggu dengan kurang dari ~12 minggu tidak bisa diandalkan; lihat Wilson dan jumlah TP/SL mentah.

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| Semua sinyal v1 (setelah dedupe) | 594 | 307 | 91/159 | 36% [31%-43%] | +0.10 | [-0.13, +0.34] | +31.82 | 31.6 |
| Lolos gerbang (tiruan) | 96 | 72 | 30/25 | 55% [42%-67%] | +0.52 | [+0.19, +0.79] | +37.62 | 8.3 |
| Ditolak gerbang (tiruan) | 498 | 235 | 61/134 | 31% [25%-38%] | -0.02 | [-0.25, +0.22] | -5.80 | 33.3 |

### Per alasan penolakan (satu sinyal bisa punya lebih dari satu alasan)

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| ENTRY_TERLALU_JAUH | 414 | 159 | 46/85 | 35% [27%-44%] | +0.06 | [-0.20, +0.31] | +9.41 | 16.2 |
| MELAWAN_TREN_TANPA_KONFLUENSI | 221 | 140 | 27/88 | 23% [17%-32%] | -0.22 | [-0.42, +0.07] | -30.23 | 34.3 |

Bacaan jujur: bandingkan baris "Ditolak" dengan "Lolos". Bila yang ditolak memang jauh lebih buruk, hipotesis H3/H5 masuk akal untuk diuji ke depan. Belum lebih dari itu.

## B. Audit forward (keputusan gerbang dicatat sebelum hasil ada)

- Kandidat v1 yang punya keputusan gerbang: 466 (selesai 422, terisi 222 dari syarat 150; minggu 9 dari 20)

**TERKUNCI.** Perbandingan lolos vs ditolak disembunyikan sampai syarat evaluasi terpenuhi, supaya gerbang tidak diubah-ubah berdasarkan hasil sementara. `--peek` tersedia tetapi hasilnya TIDAK SAH.
