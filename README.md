# Rekomendasi Parfum Berdasarkan Notes dan Cuaca

Kode program skripsi saya di Program Studi Informatika Universitas AMIKOM Yogyakarta:
**Pengembangan Sistem Rekomendasi Parfum Berbasis Content-Based Filtering dengan Integrasi Preferensi Notes dan Konteks Cuaca**.

Pengguna memasukkan *notes* parfum yang disukai (misalnya `vanilla oud`) dan memilih cuaca panas atau dingin. Sistem lalu menampilkan lima parfum yang aromanya paling mirip dan cocok dengan cuaca tersebut.

Aplikasi: https://rekomparfum.streamlit.app/

## Data

Data yang digunakan adalah [Fragrantica.com Fragrance Dataset](https://www.kaggle.com/datasets/olgagmiufana1/fragrantica-com-fragrance-dataset) dari Kaggle (berkas `fra_cleaned.csv`, 24.063 parfum). Berkas CSV tidak disimpan di repositori ini, silakan unduh langsung dari Kaggle.

## Isi Repositori

| Berkas | Keterangan |
|---|---|
| `app.py` | Aplikasi Streamlit |
| `requirements.txt` | Pustaka Python yang dibutuhkan aplikasi |
| `tfidf.pkl` | Model TF-IDF |
| `tfidf_matrix.pkl` | Matriks TF-IDF seluruh parfum |
| `data.pkl` | Data parfum yang sudah diproses, termasuk label cuaca dan skor komponen |
| `notebook/rekomendasi_parfum.ipynb` | Notebook pengolahan data, pemodelan, dan evaluasi |

Ketiga berkas `.pkl` dibuat oleh bagian terakhir notebook, kemudian dimuat oleh `app.py`.

## Cara Kerja Singkat

Profil aroma setiap parfum dibentuk dari *top notes*, *middle notes*, *base notes*, dan *main accords*, lalu diubah menjadi vektor TF-IDF. Masukan pengguna dibandingkan dengan seluruh parfum menggunakan Cosine Similarity.

Setiap parfum juga diberi label cuaca (panas, dingin, atau netral) dari *main accords*-nya. Urutan akhir ditentukan oleh skor gabungan dengan bobot berikut:

| Komponen | Bobot |
|---|---|
| Kemiripan aroma | 0,7 |
| Kesesuaian cuaca | 0,2 |
| Rating | 0,05 |
| Jumlah rating | 0,05 |

Penjelasan lengkap, termasuk alasan pemilihan bobot dan hasil evaluasinya, ada di naskah skripsi.

## Menjalankan Secara Lokal

```bash
git clone https://github.com/Frenethicc/parfum.git
cd parfum
pip install -r requirements.txt
streamlit run app.py
```

## Penulis

Khoerul Umam Atsabit (22.11.5250)
Dosen pembimbing: Anna Baita, M.Kom.
