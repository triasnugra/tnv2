# Audit gerbang kualitas Mesin 2 v2

Dibuat 2027-01-02T19:17:11.794Z. Biaya: 0.15% per trade pulang-pergi.

## A. Audit retrospektif (IN-SAMPLE, bukan bukti)

> Aturan v2 dirancang setelah melihat jurnal ini, jadi angka di bawah pasti terlihat lebih baik daripada kenyataan ke depan. Hanya tiga gerbang yang bisa ditiru dari kolom tersimpan (tren searah, jarak entry, validitas); gerbang basi/BTC/batas harian butuh data candle dan tidak ikut. Sinyal sehari saling berkorelasi, jadi jumlah sinyal jauh lebih besar daripada jumlah sampel independen (hitungan minggu).

Minggu independen di data ini: 13. Interval bootstrap per minggu dengan kurang dari ~12 minggu tidak bisa diandalkan; lihat Wilson dan jumlah TP/SL mentah.

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| Semua sinyal v1 (setelah dedupe) | 630 | 327 | 96/170 | 36% [31%-42%] | +0.10 | [-0.11, +0.32] | +32.23 | 31.6 |
| Lolos gerbang (tiruan) | 104 | 75 | 32/26 | 55% [42%-67%] | +0.54 | [+0.25, +0.81] | +40.50 | 8.3 |
| Ditolak gerbang (tiruan) | 526 | 252 | 64/144 | 31% [25%-37%] | -0.03 | [-0.24, +0.19] | -8.27 | 33.3 |

### Per alasan penolakan (satu sinyal bisa punya lebih dari satu alasan)

| Kelompok | Sinyal | Terisi | TP/SL | Win% [CI 95% Wilson] | R/trade | CI 95% R/trade (bootstrap minggu) | Total R | MaxDD (R) |
|---|---|---|---|---|---|---|---|---|
| ENTRY_TERLALU_JAUH | 438 | 173 | 49/93 | 35% [27%-43%] | +0.05 | [-0.19, +0.27] | +8.07 | 18.7 |
| MELAWAN_TREN_TANPA_KONFLUENSI | 233 | 149 | 28/95 | 23% [16%-31%] | -0.23 | [-0.43, +0.03] | -34.64 | 39.9 |

Bacaan jujur: bandingkan baris "Ditolak" dengan "Lolos". Bila yang ditolak memang jauh lebih buruk, hipotesis H3/H5 masuk akal untuk diuji ke depan. Belum lebih dari itu.

## B. Audit forward (keputusan gerbang dicatat sebelum hasil ada)

- Kandidat v1 yang punya keputusan gerbang: 502 (selesai 458, terisi 242 dari syarat 150; minggu 10 dari 20)

**TERKUNCI.** Perbandingan lolos vs ditolak disembunyikan sampai syarat evaluasi terpenuhi, supaya gerbang tidak diubah-ubah berdasarkan hasil sementara. `--peek` tersedia tetapi hasilnya TIDAK SAH.
