IDN Search

Mesin pencari berita berbahasa Indonesia berbasis web. Pengguna mengetik kata kunci, lalu sistem menampilkan artikel IDN Times yang paling relevan menggunakan TF-IDF dan Cosine Similarity.

Proyek ini dibuat untuk pembelajaran dan tidak berafiliasi dengan IDN Times. Hak cipta artikel dan logo tetap milik pemiliknya.

Fitur
Pencarian berita yang diurutkan berdasarkan skor relevansi
Saran judul otomatis saat mengetik, dengan debounce 250 ms
Navigasi keyboard pada daftar saran (↑, ↓, Enter, Esc)
Tampilan responsif untuk desktop dan ponsel
Status antarmuka untuk kondisi memuat, hasil kosong, dan galat
Evaluasi pencarian berupa precision, recall, dan F1-score pada setiap kueri
Teknologi
Bagian	Teknologi
Frontend	HTML, CSS, JavaScript (tanpa framework), Fetch API
Backend	Python, Flask, Flask-CORS
Pengolahan teks	Sastrawi, scikit-learn
Pengolahan data	pandas, NumPy, openpyxl
Konfigurasi deployment	Vercel
Cara Kerja
Kueri diubah ke huruf kecil dan tanda bacanya dihapus.
Stopword dihapus dan setiap kata diubah ke bentuk dasar dengan Sastrawi.
Kueri dan artikel diubah menjadi vektor TF-IDF.
Kemiripan keduanya dihitung dengan Cosine Similarity.
Artikel dengan skor di atas 0 ditampilkan dari yang tertinggi, maksimal 20 hasil di halaman web.
Menjalankan di Komputer Lokal

Pastikan Python 3 dan Git sudah terpasang.

bash
git clone https://github.com/nurulsakhila/IDN_Search.git
cd IDN_Search
python -m venv venv

Aktifkan virtual environment:

bash
# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate

Pasang dependensi dan jalankan aplikasi:

bash
pip install -r requirements.txt
python app.py

Buka http://localhost:5000 di browser.

API
GET /search
Parameter	Wajib	Keterangan
q	Ya	Kata kunci pencarian
n	Tidak	Jumlah hasil maksimal, bawaan 50

Contoh: /search?q=uang&n=20

Bentuk respons (nilai hanya ilustrasi):

json
{
  "query": "uang",
  "total": 1,
  "results": [
    {
      "rank": 1,
      "judul": "Judul artikel",
      "tanggal": "11 Mar 2026, 12:15 WIB",
      "url": "https://www.idntimes.com/...",
      "preview": "Cuplikan isi artikel...",
      "score": 0.1234
    }
  ],
  "precision": 0.5,
  "recall": 0.5,
  "f1_score": 0.5,
  "tp": 1,
  "fp": 1,
  "fn": 1
}
GET /suggest

Mengembalikan maksimal 6 judul yang memuat teks pada parameter q (minimal 2 karakter).

Contoh: /suggest?q=transfer

Struktur Proyek
text
IDN_Search/
├── app.py                     # Server Flask, pencarian, dan evaluasi
├── google-merah.html          # Halaman web (HTML, CSS, JavaScript)
├── berita_siap_search.xlsx    # 50 artikel yang sudah dipraproses
├── hasil_crawling_news.xlsx   # 999 baris data hasil crawling
├── requirements.txt           # Daftar dependensi Python
└── vercel.json                # Konfigurasi deployment Vercel
Keterbatasan
Pencarian baru mencakup 50 artikel, belum seluruh data hasil crawling.
Penilaian relevansi manual baru tersedia untuk kueri uang. Untuk kueri lain, artikel dianggap relevan jika memuat salah satu kata kueri, sehingga skor evaluasinya bukan ukuran kualitas yang sebenarnya.
Matriks TF-IDF dihitung ulang pada setiap pencarian.
