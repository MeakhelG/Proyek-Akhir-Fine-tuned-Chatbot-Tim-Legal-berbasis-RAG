# Proyek Akhir: Fine-tuned Chatbot Tim Legal berbasis RAG ✨

## 📑 Deskripsi
Proyek ini adalah submission untuk penilaian praktik Generative AI pada kelas di Dicoding dan IDCamp 2025. Fokus utama proyek ini adalah membangun Asisten Hukum AI yang cerdas menggunakan model **Qwen**. Model ini dilatih lebih lanjut menggunakan metode **GRPO (Generative Reward Policy Optimization)** agar mampu melakukan penalaran (*reasoning*) sebelum menjawab. Proyek ini juga mengimplementasikan sistem **Advanced RAG** yang dilengkapi dengan teknik *HyDE*, *Cross-Encoder Reranker*, dan *fallback* pencarian internet untuk memastikan akurasi hukum yang tinggi.

## 🗂 Struktur Proyek
* `Fine-tuning_submission_PGABL_Meakhel-Gunawan.ipynb`: File untuk proses Supervised Fine-Tuning (SFT) model.
* `GRPO_submission_PGABL_Meakhel-Gunawan.ipynb`: File untuk proses pelatihan reasoning dengan GRPO.
* `RAG_submission_PGABL_Meakhel-Gunawan.ipynb`: File utama pipeline Advanced RAG dan evaluasi interaktif.
* `link_huggingface.txt`: File berisi tautan (URL) menuju model hasil *fine-tuning* yang telah diunggah ke Hugging Face Hub.
* `requirements.txt`: Daftar *library* pendukung yang dibutuhkan untuk menjalankan lingkungan proyek ini.
* `README.md`: File dokumentasi proyek.

## 🚀 Cara Menjalankan Proyek
1. **Persiapan Lingkungan:** Sangat disarankan untuk menjalankan proyek ini menggunakan platform cloud dengan GPU (seperti Kaggle atau Google Colab) karena membutuhkan VRAM untuk inferensi model.
2. **Instalasi Dependensi:** Jalankan instalasi *library* yang ada di bagian atas tiap file `.ipynb` atau install melalui `pip install -r requirements.txt`.
3. **Jalankan Notebook:** Lakukan eksekusi *cell* secara berurutan (*Run All*). Tunggu hingga proses *loading* model dan Reranker selesai.
4. **Uji Coba Interaktif:** Pada tahap akhir *notebook*, sistem akan memunculkan *prompt* `input()`. Masukkan pertanyaan terkait hukum ketenagakerjaan Indonesia (contoh: aturan upah lembur), dan sistem akan menjabarkan proses berpikirnya (`<think>`) sebelum memberikan jawaban final.

## 🧠 Kesimpulan Singkat
Penerapan pelatihan **GRPO** terbukti sukses membuat model AI mampu menghasilkan tahapan penalaran logis (`<think>`) secara mandiri, sehingga menekan risiko halusinasi. Dipadukan dengan arsitektur **Advanced RAG** (menggunakan HyDE untuk memperluas kueri dan model *Cross-Encoder* untuk menyaring dokumen), sistem ini mampu merujuk pada pasal-pasal PDF lokal dengan sangat akurat, atau melakukan *fallback* otomatis ke mesin pencari internet jika diperlukan.