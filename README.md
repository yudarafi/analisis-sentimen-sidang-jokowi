# Analisis Sentimen Opini Publik terhadap Polemik Ijazah Sarjana Jokowi

Analisis sentimen komentar Instagram pada unggahan Detik.com terkait polemik ijazah sarjana Jokowi setelah sidang 5 November 2026, menggunakan model IndoBERT dan metode Latent Dirichlet Allocation (LDA).

## Kelompok 04, Kelas 2025 INT

| Nama | NIM |
|---|---|
| Muhammad Zaki | 25031554091 |
| Muhammad Rafi Pratama | 25031554035 |
| Tabrizzi Aqlia | 25031554008 |
| Hammam Arifyanto | 25031554112 |

## Struktur Repositori

```
.
├── scraping_instagram.ipynb          # Pengambilan data komentar
├── 01_preprocessing_kel04_revised.ipynb
├── 02_indobert_kel04_revised.ipynb
├── 03_lda_kel04_revised.ipynb
├── data/
│   └── comments_final.csv            # Data komentar mentah
└── output/
    ├── comments_preprocessed.csv
    ├── dataset_labeled_1600.csv
    ├── kappa_overlap_200.csv
    └── comments_with_sentiment.csv
```

## Cara Menjalankan

Jalankan notebook secara berurutan mulai dari 01 sampai 03. Notebook 02 membutuhkan GPU untuk fine-tuning IndoBERT.
