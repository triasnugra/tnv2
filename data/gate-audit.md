# Audit gerbang kualitas Mesin 2 v2

Dibuat 2027-01-01T23:59:32.125Z. Biaya: 0.15% per trade pulang-pergi.

## A. Audit retrospektif (IN-SAMPLE, bukan bukti)

> Aturan v2 dirancang setelah melihat jurnal ini, jadi angka di bawah pasti terlihat lebih baik daripada kenyataan ke depan. Hanya tiga gerbang yang bisa ditiru dari kolom tersimpan (tren searah, jarak entry, validitas); gerbang basi/BTC/batas harian butuh data candle dan tidak ikut. Sinyal sehari saling berkorelasi, jadi jumlah sinyal jauh lebih besar daripada jumlah sampel independen (hitungan minggu).

Minggu independen di data ini: 13. Interval bootstrap per minggu dengan kurang dari ~12 minggu tidak bisa diandalkan; lihat Wilson dan jumlah TP/SL mentah.

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| Semua sinyal v1 (setelah dedupe) | 614 | 316 | 94/162 | 37% [31%-43%] | +0.12 | [-0.10, +0.34] | +36.58 | 31.6 |
| Lolos gerbang (tiruan) | 101 | 74 | 31/26 | 54% [42%-67%] | +0.52 | [+0.23, +0.79] | +38.53 | 8.3 |
| Ditolak gerbang (tiruan) | 513 | 242 | 63/136 | 32% [26%-38%] | -0.01 | [-0.22, +0.22] | -1.96 | 33.3 |

### Per alasan penolakan (satu sinyal bisa punya lebih dari satu alasan)

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| ENTRY_TERLALU_JAUH | 428 | 165 | 48/87 | 36% [28%-44%] | +0.07 | [-0.17, +0.31] | +12.30 | 16.2 |
| MELAWAN_TREN_TANPA_KONFLUENSI | 229 | 142 | 27/89 | 23% [17%-32%] | -0.21 | [-0.42, +0.06] | -30.33 | 34.3 |

Bacaan jujur: bandingkan baris "Ditolak" dengan "Lolos". Bila yang ditolak memang jauh lebih buruk, hipotesis H3/H5 masuk akal untuk diuji ke depan. Belum lebih dari itu.

## B. Audit forward (keputusan gerbang dicatat sebelum hasil ada)

- Kandidat v1 yang punya keputusan gerbang: 486 (selesai 439, terisi 231 dari syarat 150; minggu 10 dari 20)

**TERKUNCI.** Perbandingan lolos vs ditolak disembunyikan sampai syarat evaluasi terpenuhi, supaya gerbang tidak diubah-ubah berdasarkan hasil sementara. `--peek` tersedia tetapi hasilnya TIDAK SAH.
