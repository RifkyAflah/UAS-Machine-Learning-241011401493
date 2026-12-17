UAS Machine Learning: K-Means, PCA, dan Q-Learning
Identitas Mahasiswa
Keterangan	Data
Nama	Rifky Aflah Fauzan
NIM	241011401493
Kelas	Reg B
Mata Kuliah	Machine Learning
Deskripsi
Repositori ini berisi pengerjaan Ujian Akhir Semester (UAS) mata kuliah Machine Learning. Notebook menerapkan dan mengevaluasi tiga metode utama:
1. K-Means Clustering untuk mengelompokkan pelanggan kedai kopi berdasarkan jumlah kunjungan dan rata-rata belanja.
2. Principal Component Analysis (PCA) + K-Means untuk mereduksi dimensi dan mengelompokkan smartphone berdasarkan spesifikasinya.
3. Reinforcement Learning – Q-Learning untuk melatih robot menemukan jalur dari titik awal (S) menuju tujuan (G) pada labirin yang memiliki tembok, lubang, dan lumpur.
Pengerjaan juga mencakup implementasi algoritma dan metrik menggunakan NumPy, visualisasi, analisis hasil, eksperimen parameter, serta perbandingan dengan scikit-learn.
Struktur Repositori
Simpan seluruh file berikut dalam satu folder/repository:
uas-machine-learning-241011401493/
├── README.md
├── tugas_UAS.ipynb
├── Kopi_Data.csv
├── Smartphone_Data.csv
└── Maze_Map.csv
Teknologi dan Library
- Python 3
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- scikit-learn (untuk bagian bonus/perbandingan)
Cara Menjalankan
1. Pastikan Python dan Jupyter Notebook sudah terpasang.
2. Simpan tugas_UAS.ipynb bersama ketiga file CSV dalam direktori yang sama.
3. Instal library yang dibutuhkan:
   pip install numpy pandas matplotlib scikit-learn jupyter
4. Buka terminal pada folder proyek, lalu jalankan:
   jupyter notebook
5. Buka tugas_UAS.ipynb dan jalankan seluruh sel secara berurutan dari atas ke bawah.
Catatan: Nama dan lokasi file CSV harus sesuai dengan yang dipanggil pada notebook agar proses pembacaan data berhasil.

Ringkasan Hasil
A. K-Means Clustering – Data Pelanggan Kedai Kopi
- Dataset terdiri dari 120 pelanggan dengan fitur Kunjungan dan Belanja.
- Scaling dilakukan sebelum proses clustering agar perbedaan skala fitur tidak mendominasi perhitungan jarak.
- Pengujian beberapa inisialisasi menunjukkan inertia yang berbeda. Model terbaik dipilih berdasarkan inertia terkecil.
- Jumlah cluster yang dipilih adalah K = 4.
- Silhouette score untuk K = 4 adalah sekitar 0,6325.
- Empat cluster kemudian dianalisis berdasarkan rata-rata kunjungan, rata-rata belanja, dan jumlah pelanggan.
- Model digunakan untuk memprediksi kelompok lima pelanggan baru.
B. PCA + K-Means – Data Smartphone
- Dataset berisi 120 smartphone dan 7 fitur: Harga, RAM, Storage, Kamera, Baterai, Berat, dan Layar.
- PCA dua komponen menghasilkan explained variance:
  - PC1: 44,52%
  - PC2: 34,43%
  - Kumulatif dua komponen: 78,95%
- Dibutuhkan 3 komponen untuk mempertahankan minimal 80% variasi data.
- Clustering pada ruang PCA memilih K = 4, dengan silhouette score sekitar 0,7091.
- Hasil clustering PCA dibandingkan dengan clustering pada tujuh fitur yang sudah di-scaling menggunakan tabel silang.
- Profil cluster dianalisis kembali menggunakan fitur asli agar karakteristik setiap segmen smartphone lebih mudah dijelaskan.
- Model juga digunakan untuk memprediksi segmen empat smartphone baru.
C. Q-Learning – Maze
- Environment menggunakan peta labirin berukuran 7 × 9.
- Robot mempelajari jalur dari S menuju G, dengan perlakuan reward berbeda untuk sel kosong, lumpur, tembok, lubang, dan tujuan.
- Random agent dijalankan sebagai baseline sebanyak 1.000 episode.
- Q-Learning dilatih selama 500 episode dengan parameter utama alpha=0.1, gamma=0.9, epsilon=1.0, epsilon_decay=0.99, dan epsilon_min=0.05.
- Rata-rata reward 50 episode pertama adalah -43,12, sedangkan 50 episode terakhir meningkat menjadi 8,44.
- Pada pengujian, agent semakin sering mencapai goal; kelompok episode 301–350 mencatat 50 keberhasilan mencapai goal dari 50 episode.
- Dilakukan eksperimen tambahan terhadap reward lumpur, learning rate (alpha), dan epsilon_decay.
D. Pemahaman Konsep
Bagian ini membahas perbedaan supervised learning, unsupervised learning, dan reinforcement learning; pemilihan jumlah cluster; informasi yang dipertahankan PCA; exploration dan exploitation; serta pengaruh desain reward terhadap perilaku agent.
E. Bonus – Perbandingan dengan scikit-learn
Implementasi manual dibandingkan dengan library scikit-learn pada data yang sama. Perbandingan mencakup inertia, silhouette score, jumlah iterasi, explained variance, loading PCA, dan pembagian cluster. Perbedaan hasil dapat dipengaruhi oleh metode inisialisasi dan orientasi tanda komponen PCA.
Catatan
- Hasil angka pada ringkasan ini mengikuti output notebook yang telah dijalankan.
- Pastikan notebook disimpan setelah seluruh sel berhasil dijalankan agar output, tabel, dan grafik ikut tersimpan.
- Repository GitHub untuk pengumpulan sebaiknya diatur menjadi Public agar dapat diakses oleh dosen.
Rifky Aflah Fauzan · 241011401493 · Reg B
