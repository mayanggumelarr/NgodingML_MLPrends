<p align="center">
  <img src="badge_mlprends_data_cleaning.png" alt="Badge MLPrends - Data Cleaning dengan Pandas" width="220"/>
</p>

<h1 align="center">🦊 MLPrends: Data Cleaning dengan Pandas</h1>

<p align="center">
  Materi + latihan gratis untuk pemula Machine Learning. Belajar bersihin data pakai <b>4 pasangan method pandas</b>.
</p>

---

## 🎯 Kamu Bakal Belajar Apa?

Data di dunia nyata itu jarang bersih. Sebelum dipakai buat machine learning, data harus **dicek dulu, baru dibersihin**. Di sini kamu belajar 4 pasangan method-nya:

| # | Masalah | 1. Cek | 2. Bersihin |
|---|---------|--------|-------------|
| 1 | Data kosong | `df.isna().sum()` | `df.dropna()` / `df.fillna()` |
| 2 | Data duplikat | `df.duplicated()` | `df.drop_duplicates()` |
| 3 | Tipe data salah | `df.info()` | `df.astype()` |
| 4 | Kategori tidak konsisten | `df['kolom'].unique()` | `df.replace()` |

> 💡 Ganti `df` dengan nama variabel DataFrame-mu sendiri ya.

## 📦 Isi Repo

```
mlprends-data-cleaning-pandas/
├── README.md                          ← kamu lagi di sini
├── Materi_Data_Cleaning_Pandas.pdf    ← modul materi (3 halaman)
├── Latihan_Data_Cleaning_Pandas.ipynb ← latihan + 2 study case + dataset + kunci jawaban
└── badge_mlprends_data_cleaning.png   ← badge reward 🏆
```

| File | Fungsi |
|------|--------|
| 📄 **Materi_Data_Cleaning_Pandas.pdf** | Rangkuman materi singkat. Baca ini dulu! |
| 📓 **Latihan_Data_Cleaning_Pandas.ipynb** | Latihan praktik. **Dataset sudah ada di dalam notebook**, jadi tidak perlu download file lain. |
| 🏆 **badge_mlprends.png** | Reward buat kamu yang sudah menyelesaikan semuanya. |

## 🧪 Study Case

1. **🛒 Data Pelanggan Toko Online**: dipandu langkah demi langkah dengan banyak petunjuk.
2. **🎓 Data Nilai Siswa**: petunjuk lebih sedikit, kamu yang memilih method-nya.

Setiap soal punya sel `assert` yang akan menampilkan ✅ kalau jawabanmu benar.

## 🚀 Cara Pakai

### Opsi 1: Google Colab (paling gampang)
1. Buka [colab.research.google.com](https://colab.research.google.com)
2. Pilih **File → Upload notebook**, lalu pilih `Latihan_Data_Cleaning_Pandas.ipynb`
3. Jalankan sel dari atas ke bawah (`Shift + Enter`) dan isi bagian `____`

### Opsi 2: Di komputer sendiri
```bash
git clone https://github.com/<username-kamu>/mlprends-data-cleaning-pandas.git
cd mlprends-data-cleaning-pandas
pip install pandas jupyter
jupyter notebook Latihan_Data_Cleaning_Pandas.ipynb
```

## 🗺️ Alur Belajar yang Disarankan

1. 📄 Baca **PDF materi** (±10 menit)
2. 📓 Kerjakan **Study Case 1** (toko online)
3. 📓 Kerjakan **Study Case 2** (nilai siswa)
4. 🧠 Jawab **kuis cepat** di akhir notebook
5. 🏆 Pasang **badge MLPrends** dan bagikan progresmu!

## ✅ Setelah Ini Kamu Bisa

- Mengecek dan menangani data kosong
- Mendeteksi dan menghapus data duplikat
- Memperbaiki tipe data yang salah
- Menyeragamkan kategori yang penulisannya berbeda-beda

## 💡 Tips

- **Jangan langsung lihat kunci jawaban.** Mentok itu bagian dari belajar!
- Selalu simpan hasilnya ke variabel: `df = df.dropna()`, bukan cuma `df.dropna()`.
- Bersihin **data kosong dulu**, baru ubah tipe data.

## 🏆 Dapat Badge-nya!

Sudah ✅ semua? Selamat! Pakai `badge_mlprends_data_cleaning.png` sebagai tanda kamu berhasil belajar hal baru. Upload ke media sosial dan tag **MLPrends** 🦊

## 🤝 Kontribusi

Nemu typo atau punya ide study case baru? Silakan buka *Issue* atau kirim *Pull Request*.

## 📜 Lisensi

Bebas dipakai untuk belajar dan berbagi. Sertakan kredit **MLPrends** ya 🙏

---

<p align="center">Dibuat dengan ❤️ oleh <b>MLPrends</b> · Belajar ML jadi lebih sederhana</p>
