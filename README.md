# infranexia-sentiment-analysis
# 📡 Infranexia B2B Sentiment Analysis Pipeline

Sebuah *pipeline Machine Learning end-to-end* untuk melakukan ekstraksi dan analisis sentimen terhadap **Infranexia** (entitas *wholesale fiber connectivity* dari PT Telkom Indonesia). 

Proyek ini bertujuan untuk memetakan sentimen pasar modal, media bisnis, dan pandangan profesional industri terhadap strategi ekspansi infrastruktur *fiber optic* dan *data center* Telkom.

---

## 🎯 Latar Belakang Proyek
Menganalisis sentimen untuk entitas B2B (Business-to-Business) memerlukan pendekatan yang berbeda dari analisis produk B2C. Publikasi terkait Infranexia lebih banyak beredar di portal berita bisnis dan diskusi industri korporat. Proyek ini mengotomatiskan pengumpulan data berita tersebut dan menggunakan model kecerdasan buatan (*Natural Language Processing*) berbahasa Indonesia untuk mengklasifikasikan sentimen secara presisi.

## ✨ Fitur Utama
*   **Automated Web Scraping:** Ekstraksi judul dan metrik publikasi berita korporat secara *real-time* menggunakan antarmuka RSS Google News.
*   **Smart Fallback Mechanism:** Sistem simulasi data otomatis yang menjaga *pipeline* tetap berjalan mulus meskipun tidak ada berita *live* pada saat dieksekusi.
*   **Robust Text Preprocessing:** Pembersihan data teks tingkat lanjut (penghapusan URL, karakter khusus, dan *case folding*).
*   **Contextual Sentiment Classification:** Implementasi model **IndoBERT** (`w11wo/indonesian-roberta-base-sentiment-classifier`) dari Hugging Face untuk membaca nuansa kalimat bahasa Indonesia (Positif, Negatif, Netral).
*   **Data Visualization:** Pembuatan *Bar Chart* untuk distribusi sentimen dan *Word Cloud* untuk ekstraksi topik/kata kunci utama.

---

## 🛠️ Teknologi & Library
Proyek ini dibangun di lingkungan **Google Colab** menggunakan ekosistem Python:
*   `Transformers` (Hugging Face) & `PyTorch` - *Core AI Model*
*   `BeautifulSoup4` & `Requests` - *Web Scraping*
*   `Pandas` - *Data Manipulation*
*   `Matplotlib` & `Seaborn` - *Data Visualization*
*   `WordCloud` - *Topic Modeling Display*

---

## 🚀 Cara Menjalankan Proyek (Quick Start)

> **Catatan:** Sangat disarankan untuk menjalankan *script* ini melalui **Google Colab** agar tidak perlu melakukan instalasi dependensi secara lokal dan proses unduhan model AI lebih cepat.

1.  *Clone repository* ini ke dalam *workspace* Anda:
    ```bash
    git clone [https://github.com/USERNAME_ANDA/NAMA_REPOSITORY.git](https://github.com/USERNAME_ANDA/NAMA_REPOSITORY.git)
    ```
2.  Buka *file* `.ipynb` menggunakan Google Colab.
3.  Jalankan *Cell* pertama untuk menginstal seluruh dependensi:
    ```python
    !pip install requests beautifulsoup4 lxml pandas transformers torch wordcloud
    ```
4.  Jalankan *cell* berikutnya secara berurutan (Mulai dari *Scraping* $\rightarrow$ *Preprocessing* $\rightarrow$ *Modeling* $\rightarrow$ *Visualization*).

---

## 📊 Hasil dan Output
*Script* akan secara otomatis menghasilkan:
1.  **File CSV (`hasil_analisis_sentimen_infranexia.csv`):** Berisi data mentah berita, tautan sumber, teks bersih, dan label prediksi sentimen yang siap diintegrasikan dengan *dashboard* analitik lain (seperti SAP atau Tableau).
2.  **Grafik Distribusi (Bar Chart):** Visualisasi perbandingan volume berita bersentimen positif, negatif, dan netral.
3.  **Topik Utama (Word Cloud):** Peta visual kata kunci yang paling sering dibahas terkait infrastruktur Infranexia.

---

## 👤 Author
**Faisal Surya Saputra**

*Terbuka untuk diskusi mengenai rekayasa data, implementasi AI, maupun optimalisasi infrastruktur digital.*
