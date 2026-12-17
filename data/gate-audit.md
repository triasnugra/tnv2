# Audit gerbang kualitas Mesin 2 v2

Dibuat 2026-12-17T16:51:25.216Z. Biaya: 0.15% per trade pulang-pergi.

## A. Audit retrospektif (IN-SAMPLE, bukan bukti)

> Aturan v2 dirancang setelah melihat jurnal ini, jadi angka di bawah pasti terlihat lebih baik daripada kenyataan ke depan. Hanya tiga gerbang yang bisa ditiru dari kolom tersimpan (tren searah, jarak entry, validitas); gerbang basi/BTC/batas harian butuh data candle dan tidak ikut. Sinyal sehari saling berkorelasi, jadi jumlah sinyal jauh lebih besar daripada jumlah sampel independen (hitungan minggu).

Minggu independen di data ini: 11. Interval bootstrap per minggu dengan kurang dari ~12 minggu tidak bisa diandalkan; lihat Wilson dan jumlah TP/SL mentah.

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| Semua sinyal v1 (setelah dedupe) | 494 | 274 | 86/140 | 38% [32%-45%] | +0.15 | [-0.11, +0.42] | +42.38 | 31.6 |
| Lolos gerbang (tiruan) | 88 | 68 | 28/24 | 54% [41%-67%] | +0.52 | [+0.18, +0.81] | +35.58 | 8.3 |
| Ditolak gerbang (tiruan) | 406 | 206 | 58/116 | 33% [27%-41%] | +0.03 | [-0.22, +0.31] | +6.80 | 33.3 |

### Per alasan penolakan (satu sinyal bisa punya lebih dari satu alasan)

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| ENTRY_TERLALU_JAUH | 333 | 140 | 44/74 | 37% [29%-46%] | +0.12 | [-0.15, +0.36] | +16.80 | 9.2 |
| MELAWAN_TREN_TANPA_KONFLUENSI | 177 | 123 | 26/78 | 25% [18%-34%] | -0.18 | [-0.42, +0.19] | -22.50 | 34.3 |

Bacaan jujur: bandingkan baris "Ditolak" dengan "Lolos". Bila yang ditolak memang jauh lebih buruk, hipotesis H3/H5 masuk akal untuk diuji ke depan. Belum lebih dari itu.

## B. Audit forward (keputusan gerbang dicatat sebelum hasil ada)

- Kandidat v1 yang punya keputusan gerbang: 365 (selesai 328, terisi 189 dari syarat 150; minggu 8 dari 20)

**TERKUNCI.** Perbandingan lolos vs ditolak disembunyikan sampai syarat evaluasi terpenuhi, supaya gerbang tidak diubah-ubah berdasarkan hasil sementara. `--peek` tersedia tetapi hasilnya TIDAK SAH.
