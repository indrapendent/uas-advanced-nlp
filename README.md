# Asisten Tanya-Jawab (QA) Layanan Pelanggan E-Commerce

**Nama / NIM:** Indra Permana / 251012000124  
**Mata Kuliah:** Ujian Akhir Semester (UAS) Advanced NLP  
**Domain:** Layanan Pelanggan E-Commerce  

---

## Deskripsi Proyek
Repositori ini berisi kode, dataset, hasil evaluasi, dan laporan UAS Advanced NLP mengenai pembangunan asisten tanya-jawab (*question answering*) berbahasa Indonesia untuk domain layanan pelanggan *e-commerce*. Eksperimen membandingkan dua pendekatan model pada GPU NVIDIA T4 di Google Colab:

1. **Transformer (`google/mt5-small`)** — model *encoder-decoder* multibahasa (5 *epoch*).
2. **Fine-tuned LLM (`Qwen/Qwen2.5-1.5B-Instruct` + QLoRA)** — model *decoder-only* dengan kuantisasi 4-bit NF4 dan adaptor LoRA (`r=16`, `lora_alpha=32`, 3 *epoch*).

*(Catatan: Baseline seq2seq RNN/GRU/LSTM dan deployment Ollama lokal tidak diujikan dalam perbandingan akhir ini.)*

---

## Ringkasan Hasil Evaluasi (50 Sampel Data Uji)

| Model | Loss | ROUGE-L | BERTScore F1 | Skor Manual (1-5) | Latensi / sampel |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Transformer (`google/mt5-small`)** | Val: `3.2799` | `0.0944` | `0.6879` | `1.63` | **`0.981 detik`** |
| **LLM + LoRA (`Qwen2.5-1.5B-Instruct`)** | Train: `1.1317` | **`0.1670`** | **`0.7351`** | **`3.00`** | `5.083 detik` |

* Skor manual dihitung dari 30 sampel pertama (rata-rata kebenaran, kelancaran, dan relevansi pada skala 1-5).
* Metrik tambahan `Qwen2.5-1.5B + LoRA`: ROUGE-1 = `0.2185`, ROUGE-2 = `0.0404`, ROUGE-Lsum = `0.1676`.

---

## Isi Repositori

* `UAS_nlp.ipynb` — Notebook Google Colab lengkap (preprocessing, training, dan evaluasi).
* `data.csv` — Dataset sintetik FAQ *e-commerce* (500 pasang `question` dan `answer`, dibagi 80/10/10).
* `hasil_evaluasi_ecommerce.csv` — Prediksi kedua model beserta jawaban referensi pada 50 data uji.
* `UAS Advanced NLP - Indra Permana - 251012000124.pdf` — Laporan akhir lengkap beserta grafik visualisasi.

---

## Cara Menjalankan
1. Buka file `.ipynb` di **Google Colab**.
2. Ubah *runtime* ke GPU: **Runtime** → **Change runtime type** → **T4 GPU**.
3. Unggah `data.csv` ke direktori kerja Colab atau Google Drive sesuai path pada sel *load data*.
4. Jalankan seluruh sel secara berurutan.
