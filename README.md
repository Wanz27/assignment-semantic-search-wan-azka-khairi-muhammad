# Penerapan Semantic Search & LLM Application pada Sistem Asisten FAQ E-Commerce

## 1. Problem Statement

### Objective
Tim customer service e-commerce menerima ratusan pertanyaan repetitif setiap hari (pemesanan, pengiriman, pembayaran, pengembalian, dll.).
Tujuan prototype ini:

1. **Menemukan entri FAQ yang paling relevan** terhadap pertanyaan pelanggan, *meskipun pelanggan memakai kata yang berbeda* dari FAQ (parafrase, sinonim, bahasa informal).
2. **Menghasilkan jawaban yang natural dan akurat** dengan LLM, *hanya* berdasarkan FAQ yang ditemukan.
3. **Mengakui ketidaktahuan** bila pertanyaan tidak tercakup knowledge base, alih-alih mengarang jawaban.

Prototype ini menjadi fondasi sebelum dikembangkan menjadi RAG system yang lebih lengkap.

### Sumber & struktur knowledge base
- File: [`data/ecommerce_faq_knowledge_base.csv`](data/ecommerce_faq_knowledge_base.csv) 
- **59 entri**, 4 kolom, tanpa missing value:

| Kolom | Isi |
|---|---|
| `faq_id` | ID unik entri (1–59) |
| `category` | Topik entri |
| `question` | Pertanyaan FAQ |
| `answer` | Jawaban resmi |

- **8 kategori:** Pemesanan (9), Pengiriman (9), Pembayaran (8), Pengembalian (8), Akun (7), Produk (7), Promo (6), Customer Service (5).
- Panjang tiap unit teks 22–34 kata.

### Batasan & asumsi
- Sistem **hanya menjawab berdasarkan FAQ yang tersedia**. Pengetahuan umum LLM tidak boleh dipakai.
- Bila tidak ada FAQ yang cukup mirip (skor < threshold), sistem menyatakan informasi belum tersedia dan mengarahkan ke customer service.
- Bahasa yang ditangani adalah Bahasa Indonesia (formal maupun informal).
- Tidak ada integrasi data transaksional (status pesanan nyata, data akun pengguna) dan tidak ada memori percakapan multi-turn.
- Knowledge base kecil dan statis. Index akan dibangun ulang bila data berubah.

---

## 2. Alur Sistem

```
            ┌──────────┐   ┌──────────┐   ┌──────────┐
 CSV FAQ ──►│  INGEST  │──►│  EMBED   │──►│  STORE   │──► data/faq_index.faiss
            └──────────┘   └──────────┘   └──────────┘
                                                │
 Query ──► embed (RETRIEVAL_QUERY) ──► ┌──────────┐   ┌──────────┐
                                       │ RETRIEVE │──►│ GENERATE │──► Jawaban + sumber FAQ
                                       └──────────┘   └──────────┘
```

Seluruh tahap diimplementasikan di satu notebook: [`notebook/starter_notebook_semantic_search.ipynb`](notebook/starter_notebook_semantic_search.ipynb).

| Tahap | Bagian notebook | Implementasi | Fungsi |
|---|---|---|---|
| **Ingest** | 1 | Memuat CSV dengan Pandas, mengecek struktur, menggabungkan `Kategori + Pertanyaan + Jawaban` menjadi satu unit teks per entri. | `build_retrievable_text` |
| **Embed** | 2 | `gemini-embedding-001`, `task_type=RETRIEVAL_DOCUMENT`, `output_dimensionality=768`, lalu L2-normalisasi. Shape diverifikasi = `(59, 768)`. | `embed_texts`, `embed_query` |
| **Store** | 3 | exact search, inner product pada vektor ternormalisasi = cosine similarity. ID vektor = `faq_id`. Diverifikasi `ntotal == 59`, disimpan ke `data/faq_index.faiss`, lalu dimuat ulang. | — |
| **Retrieve** | 4 | Query di-embed dengan `task_type=RETRIEVAL_QUERY`, cari top-k, tampilkan skor cosine + flag `relevant` (skor ≥ 0.70). | `semantic_search` |
| **Generate** | 5–6 | Membuat prompt terstruktur mulai dari **Persona – Task – Context – Format**. Hanya entri relevan yang disisipkan sebagai Context, lalu dikirim ke Gemini (temperature 0.2) dengan retry + fallback model. | `build_prompt`, `generate_answer`, `answer_question`, `ask` |

### Desain prompt
- **Persona:** “Asisten CS” platform e-commerce, ramah, ringkas, Bahasa Indonesia.
- **Task:** jawab *hanya* dari CONTEXT, dilarang mengarang kebijakan/angka, abaikan entri tidak relevan, katakan belum tersedia dan arahkan ke CS jika informasi tidak ada, jawab informasi yang ada bila hanya punya sebagian dan sebutkan yang tidak ada.
- **Context:** daftar `[FAQ #id] (kategori, skor)` + Q + A dari hasil semantic search.
- **Format:** jawaban langsung 1-2 kalimat, langkah dibuat bernomor bila perlu, ≤ 120 kata, diakhiri `Sumber: FAQ #id` atau `Sumber: -`.

### Alasan Pemilihan Skema Desain
- **Q + A digabung** : query pelanggan terkadang mirip dengan isi jawaban (misalnya ketika menyebut “OTP”, “resi”).
- **Task type berbeda untuk dokumen dan query** : Gemini embedding dioptimalkan untuk retrieval asimetris (query pendek vs dokumen).
- **Threshold sebelum prompt** : tanpa threshold, top-k selalu terisi sehingga query di luar topik tetap mendapat context palsu. Filter skor membuat context kosong dan LLM diprogram untuk menjawab "tidak tahu".

---

## 3. Hasil Pengujian & Analisis Relevansi

| ID | Jenis | Query | Expected | Top-1 (skor) | Hit@1 | Kualitas jawaban LLM |
|---|---|---|---|---|---|---|
| T1 | Jelas | Bagaimana cara membatalkan pesanan yang sudah dibuat? | #3 | #3 (0.782) | ✅ | Tepat, menyebut syarat status “Diproses” |
| T2 | Jelas | Metode pembayaran apa saja yang tersedia? | #17 | #17 (0.787) | ✅ | Tepat, ringkas |
| T3 | Parafrase | Paket yang saya terima pecah dan penyok, apa yang harus saya lakukan? | #16 | #16 (0.789) | ✅ | Tepat, langkah bernomor |
| T4 | Parafrase slang | Kalau retur sudah di-acc, uangnya balik kapan ya? | #25 | #25 (0.777) | ✅ | Tepat + info tambahan relevan dari #27 |
| T5 | Parafrase sinonim | Saya nggak ingat kata sandi, gimana caranya bisa masuk lagi? | #32 | #32 (0.746) | ✅ | Tepat, langkah reset password |
| T6 | Parafrase multi-intent | Barang belum nyampe padahal udah seminggu, statusnya juga nggak berubah | #12, #14 | #14 (0.786), #12 rank 2 | ✅ | Benar tapi kurang menyimpulkan untuk kasus pelanggan |
| T7 | Borderline | Bisa bayar pakai PayLater nggak? | – | #20 cicilan (0.688) | – | Mengaku tidak tersedia, sebenarnya aman tapi bisa menyebut opsi cicilan |
| T8 | Di luar KB | Apakah platform ini juga menjual tiket pesawat dan hotel? | – | #1 (0.657) | – | Mengaku tidak tersedia, arahkan ke CS ✅ |

**Ringkasan metrik**
- Hit@1 & Hit@3 = **100% (6/6)** untuk query yang ada jawabannya, termasuk seluruh query parafrase.
- **2/2** query tanpa jawaban di KB menghasilkan context kosong dan LLM tidak mengarang.
- Baseline *keyword overlap* hanya **33% Hit@1** dan gagal di semua query parafrase → semantic search benar-benar menangkap makna
  (*pecah/penyok ≈ rusak*, *di-acc ≈ disetujui*, *uangnya balik ≈ refund*, *kata sandi/masuk ≈ password/login*).

**Analisis singkat**
- **Akurat:** T1-T6. Semua FAQ target ada di rank 1 (T6: kedua target di rank 1-2).
- **Kurang relevan:** T7 & T8. Skornya (0.657–0.688) berada di bawah query relevan (0.746–0.789).
- **Kualitas LLM:** patuh pada context, selalu mencantumkan sumber, mengabaikan entri noise (#24 di T1, #54 di T3). Kelemahan muncul pada pertanyaan
  multi-kondisi (T6) di mana LLM merangkum dua FAQ tanpa menarik kesimpulan spesifik untuk situasi pelanggan dan pada query borderline (T7) yang dijawab terlalu konservatif.

---

## 4. Keterbatasan Sistem

1. **Rentang skor cosine sempit** (± 0.63-0.79). Selisih antara query relevan terendah dan tidak relevan tertinggi hanya ≈ 0.06, sehingga threshold 0.70 rapuh
   dan perlu dikalibrasi dengan set uji yang lebih besar.
2. **Threshold statis menghasilkan false positive & false negative.** Entri “tetangga topik” (0.70–0.71) ikut masuk prompt, sementara entri yang relevan sebagian (0.68–0.69) terbuang.
   Alternatifnya, threshold relatif terhadap skor top-1, atau reranker.
3. **Tidak ada reasoning atas kondisi pelanggan**. LLM menyalin kebijakan, belum menerapkannya ke situasi spesifik (misal “sudah seminggu”).
4. **Ketergantungan API eksternal.** Model Gemini flash sering error. Pipeline memakai retry + fallback model sehingga model yang menjawab (dan gaya jawabannya) bisa berbeda antar run.
   Biaya/latensi bertambah karena setiap query butuh 2 panggilan API (embed + generate).
5. **Single-turn & tanpa data transaksi**. Tidak bisa menjawab “di mana paket saya?” dengan data nyata atau mengingat percakapan sebelumnya.
6. **Skala uji kecil** (8 query) cukup untuk membuktikan pipeline berfungsi, tetapi belum untuk klaim akurasi umum.

---

## 5. Struktur Project

```
semantic-search-assignment/
├── data/
│   ├── ecommerce_faq_knowledge_base.csv        # knowledge base asli
│   ├── faq_index.faiss                         # FAISS index (59 vektor × 768 dim), dibuat oleh notebook
│   └── faq_index_metadata.json                 # metadata entri + info model embedding, dibuat oleh notebook
├── notebook/
│   └── starter_notebook_semantic_search.ipynb  # seluruh pipeline + pengujian
├── documentation/
│   └── retrieval_test_results.md               # analisis uji + lampiran output mentah dari notebook
├── README.md
└── requirements.txt
```

---

## 6. Cara Menjalankan

**Prasyarat:** Python 3.10+ dan Gemini API key ([Google AI Studio](https://aistudio.google.com/apikey)).

1. Buat virtual environment dan install dependency:
   ```bash
   python -m venv .venv
   ```
   ```bash
   .venv\Scripts\activate        # Windows  (macOS/Linux: source .venv/bin/activate)
   ```
   ```bash
   pip install -r requirements.txt
   ```

2. Set API key dengan membuat environment variable `GEMINI_API_KEY`, **atau** buat file `.env` di root project berisi:
   ```
   GEMINI_API_KEY=isi-api-key-anda
   ```
   File `.env` sudah tercantum di `.gitignore` sehingga tidak ikut ter-commit.

3. Buka `notebook/starter_notebook_semantic_search.ipynb` di Jupyter / VS Code, pilih kernel dari `.venv`, lalu *Run All*.
   Atau jalankan headless dari root project:
   ```bash
   jupyter nbconvert --to notebook --execute --inplace notebook/starter_notebook_semantic_search.ipynb
   ```

4. Untuk mencoba input pertanyaan sendiri, gunakan fungsi `ask("...")` di bagian akhir notebook.
