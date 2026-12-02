Sistem Rekomendasi Parfum Berbasis Content-Based Filtering dengan Preferensi Notes dan Konteks Cuaca

Repositori ini berisi kode program skripsi "Pengembangan Sistem Rekomendasi Parfum Berbasis Content-Based Filtering dengan Integrasi Preferensi Notes dan Konteks Cuaca". Sistem merekomendasikan lima parfum berdasarkan notes yang dimasukkan pengguna dan pilihan cuaca (panas atau dingin).

Aplikasi: https://rekomparfum.streamlit.app/
Dataset: Fragrantica.com Fragrance Dataset (Kaggle), berkas fra_cleaned.csv (24.063 parfum, 18 kolom)
Cara Kerja Sistem
Representasi aroma. Top notes, middle notes, base notes, dan main accords setiap parfum digabungkan, dinormalisasi, lalu diubah menjadi vektor TF-IDF (kosakata 1.270 kata).
Kemiripan aroma. Masukan pengguna diubah menjadi vektor TF-IDF dan dibandingkan dengan seluruh parfum menggunakan Cosine Similarity.
Kategori cuaca. Setiap main accord dipetakan ke kategori panas, dingin, atau netral, lalu diberi bobot sesuai urutannya (accord pertama berbobot 5, accord kelima berbobot 1).
Skor gabungan. Skor akhir merupakan jumlah empat komponen berbobot:
Komponen	Bobot	Keterangan
Kemiripan aroma	0,7	Cosine Similarity antara masukan dan profil aroma parfum
Kesesuaian cuaca	0,2	Kesesuaian main accords dengan cuaca pilihan
Rating	0,05	Peringkat persentil Rating Value
Jumlah rating	0,05	Peringkat persentil Rating Count

Apabila pengguna tidak memilih cuaca, bobot kesesuaian cuaca dibagi ulang secara proporsional ke tiga komponen lainnya.

Struktur Repositori
parfum/
├── app.py                 # Aplikasi Streamlit
├── requirements.txt       # Daftar pustaka Python aplikasi
├── tfidf.pkl              # Model TF-IDF (kosakata dan nilai IDF)
├── tfidf_matrix.pkl       # Matriks TF-IDF 24.063 × 1.270
├── data.pkl               # Data hasil preprocessing, label cuaca, dan komponen skor
├── notebook/
│   └── skripsi_rekomendasi_parfum.ipynb   # Pengolahan data, pemodelan, dan evaluasi
├── docs/
│   ├── halaman-utama.png
│   └── hasil-rekomendasi.png
└── README.md

Berkas .pkl dihasilkan oleh bagian 15 pada notebook dan dimuat oleh app.py tanpa pelatihan ulang.

Menjalankan Aplikasi secara Lokal
bash
git clone https://github.com/Frenethicc/parfum.git
cd parfum
pip install -r requirements.txt
streamlit run app.py
Membuat Ulang Berkas Model
Unduh fra_cleaned.csv dari Kaggle.
Buka notebook/skripsi_rekomendasi_parfum.ipynb di Google Colab, lalu sesuaikan file_path pada bagian 2 dengan lokasi berkas.
Jalankan seluruh sel. Bagian 15 menyimpan tfidf.pkl, tfidf_matrix.pkl, dan data.pkl.
Salin ketiga berkas tersebut ke folder yang sama dengan app.py.
Hasil Evaluasi

Evaluasi dilakukan secara offline dengan membandingkan sistem cosine saja dan sistem skor gabungan.

Pengujian	Cosine Saja	Skor Gabungan
Hit Rate@5, masukan 3 notes (cuaca sesuai label)	0,4516	0,4733
MRR, masukan 3 notes (cuaca sesuai label)	0,3509	0,3661
Weather Consistency@5, cuaca panas	48,57%	71,24%
Weather Consistency@5, cuaca dingin	61,33%	89,33%
Mean Similarity@5, cuaca panas	0,5386	0,5152
Mean Similarity@5, cuaca dingin	0,5386	0,5037

Perbedaan Hit Rate@5 signifikan berdasarkan uji McNemar (p-value < 0,001). Keunggulan Hit Rate@5 hanya berlaku ketika pilihan cuaca sesuai dengan karakter parfum target; dengan pilihan cuaca acak atau berlawanan, Hit Rate@5 sistem skor gabungan lebih rendah karena sistem mengutamakan kesesuaian cuaca.

Teknologi

Python, Pandas, NumPy, SciPy, Scikit-learn (TfidfVectorizer, cosine_similarity), Streamlit, Google Colaboratory, dan Streamlit Community Cloud.

Penulis

Khoerul Umam Atsabit, 22.11.5250, S1 Informatika, Universitas Amikom Yogyakarta, 2026
