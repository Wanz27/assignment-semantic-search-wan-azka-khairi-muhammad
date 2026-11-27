# Hasil Uji Relevansi

<!-- RAW-RESULTS -->

## Lampiran: output mentah pengujian (dihasilkan otomatis oleh notebook)

Embedding: `gemini-embedding-001` (768 dim) · top_k = 3 · threshold = 0.7

### T1 — Jelas (ada di KB)

**Query:** Bagaimana cara membatalkan pesanan yang sudah dibuat?  
**Expected FAQ:** #3

| Rank | FAQ | Kategori | Pertanyaan FAQ | Score | Masuk context |
|---|---|---|---|---|---|
| 1 | #3 | Pemesanan | Bagaimana cara membatalkan pesanan yang sudah dibuat? | 0.7774 | ya |
| 2 | #24 | Pengembalian | Bagaimana prosedur pengembalian barang yang tidak sesuai? | 0.6987 | tidak |
| 3 | #8 | Pemesanan | Kenapa pesanan saya otomatis dibatalkan sistem? | 0.6910 | tidak |

**Jawaban LLM** (`gemini-3.5-flash-lite`):

> Halo! Pesanan Anda dapat dibatalkan melalui halaman 'Pesanan Saya' selama statusnya masih 'Diproses'. Perlu diingat bahwa setelah status pesanan berubah menjadi 'Dikirim', pembatalan sudah tidak dapat dilakukan lagi. 
>
> Sumber: FAQ #3

### T2 — Jelas (ada di KB)

**Query:** Metode pembayaran apa saja yang tersedia?  
**Expected FAQ:** #17

| Rank | FAQ | Kategori | Pertanyaan FAQ | Score | Masuk context |
|---|---|---|---|---|---|
| 1 | #17 | Pembayaran | Metode pembayaran apa saja yang tersedia? | 0.7816 | ya |
| 2 | #22 | Pembayaran | Apakah bisa membayar menggunakan lebih dari satu metode sekaligus? | 0.7107 | ya |
| 3 | #20 | Pembayaran | Apakah saya bisa membayar dengan cicilan? | 0.6914 | tidak |

**Jawaban LLM** (`gemini-3.5-flash-lite`):

> Halo! Saat ini kami mendukung berbagai metode pembayaran termasuk transfer bank, kartu kredit/debit, e-wallet, dan pembayaran melalui minimarket rekanan. 
>
> Sumber: FAQ #17

### T3 — Parafrase

**Query:** Paket yang saya terima pecah dan penyok, apa yang harus saya lakukan?  
**Expected FAQ:** #16

| Rank | FAQ | Kategori | Pertanyaan FAQ | Score | Masuk context |
|---|---|---|---|---|---|
| 1 | #16 | Pengiriman | Apa yang harus dilakukan jika paket diterima dalam kondisi rusak? | 0.7893 | ya |
| 2 | #54 | Pengembalian | Saya menerima barang yang salah, apa yang harus saya lakukan? | 0.6965 | tidak |
| 3 | #12 | Pengiriman | Bagaimana jika paket saya belum sampai melebihi estimasi? | 0.6773 | tidak |

**Jawaban LLM** (`gemini-3.5-flash-lite`):

> Halo! Jika paket Anda diterima dalam kondisi rusak, silakan laporkan melalui menu komplain dalam waktu 2x24 jam sejak barang diterima. 
>
> Berikut langkah-langkahnya:
> 1. Segera ambil foto atau video kondisi paket saat diterima.
> 2. Laporkan melalui menu komplain dalam waktu 2x24 jam sejak barang diterima.
>
> Sumber: FAQ #16

### T4 — Parafrase (slang)

**Query:** Kalau retur sudah di-acc, uangnya balik kapan ya?  
**Expected FAQ:** #25

| Rank | FAQ | Kategori | Pertanyaan FAQ | Score | Masuk context |
|---|---|---|---|---|---|
| 1 | #25 | Pengembalian | Berapa lama proses refund setelah pengembalian disetujui? | 0.7714 | ya |
| 2 | #27 | Pengembalian | Ke mana dana refund akan dikembalikan? | 0.7048 | ya |
| 3 | #41 | Promo | Apakah cashback dari promo langsung masuk ke saldo? | 0.6945 | tidak |

**Jawaban LLM** (`gemini-3.5-flash-lite`):

> Halo! Dana refund biasanya diproses dalam waktu 3-7 hari kerja setelah barang dikembalikan dan diverifikasi oleh penjual. Dana tersebut akan dikembalikan ke metode pembayaran awal atau ke saldo akun Anda, tergantung pada opsi yang Anda pilih saat mengajukan pengembalian.
>
> Sumber: FAQ #25, FAQ #27

### T5 — Parafrase (sinonim)

**Query:** Saya nggak ingat kata sandi, gimana caranya bisa masuk lagi?  
**Expected FAQ:** #32

| Rank | FAQ | Kategori | Pertanyaan FAQ | Score | Masuk context |
|---|---|---|---|---|---|
| 1 | #32 | Akun | Saya lupa password akun, bagaimana cara mengaturnya ulang? | 0.7411 | ya |
| 2 | #55 | Akun | Kenapa akun saya tiba-tiba tidak bisa login? | 0.6817 | tidak |
| 3 | #31 | Akun | Bagaimana cara mendaftar akun baru? | 0.6281 | tidak |

**Jawaban LLM** (`gemini-3.5-flash-lite`):

> Halo! Anda bisa mengatur ulang kata sandi dengan mudah melalui halaman login. 
>
> Berikut adalah langkah-langkahnya:
> 1. Klik 'Lupa Password' pada halaman login.
> 2. Masukkan email yang terdaftar di akun Anda.
> 3. Ikuti instruksi reset password yang dikirimkan ke email Anda.
>
> Sumber: FAQ #32

### T6 — Parafrase (multi-entri)

**Query:** Barang belum nyampe padahal udah seminggu, statusnya juga nggak berubah  
**Expected FAQ:** #12, #14

| Rank | FAQ | Kategori | Pertanyaan FAQ | Score | Masuk context |
|---|---|---|---|---|---|
| 1 | #14 | Pengiriman | Kenapa status pengiriman saya tidak berubah selama beberapa hari? | 0.7895 | ya |
| 2 | #12 | Pengiriman | Bagaimana jika paket saya belum sampai melebihi estimasi? | 0.7460 | ya |
| 3 | #52 | Pengiriman | Kenapa nomor resi saya belum bisa dilacak di website kurir? | 0.7236 | ya |

**Jawaban LLM** (`gemini-3.5-flash-lite`):

> Halo! Jika paket Anda belum sampai melebihi estimasi pengiriman lebih dari 3 hari, silakan hubungi customer service dengan menyertakan nomor resi untuk ditelusuri lebih lanjut. Terkait status pengiriman yang tidak berubah, hal tersebut bisa disebabkan oleh keterlambatan update sistem kurir, dan disarankan menunggu 1x24 jam sebelum melaporkannya.
>
> Sumber: FAQ #14, FAQ #12

### T7 — Borderline (sebagian)

**Query:** Bisa bayar pakai PayLater nggak?  
**Expected FAQ:** -

| Rank | FAQ | Kategori | Pertanyaan FAQ | Score | Masuk context |
|---|---|---|---|---|---|
| 1 | #20 | Pembayaran | Apakah saya bisa membayar dengan cicilan? | 0.6872 | tidak |
| 2 | #22 | Pembayaran | Apakah bisa membayar menggunakan lebih dari satu metode sekaligus? | 0.6757 | tidak |
| 3 | #17 | Pembayaran | Metode pembayaran apa saja yang tersedia? | 0.6642 | tidak |

**Jawaban LLM** (`gemini-3.5-flash-lite`):

> Halo! Mohon maaf, informasi mengenai pembayaran menggunakan PayLater saat ini belum tersedia di knowledge base kami. Untuk informasi lebih lanjut, silakan menghubungi customer service kami melalui live chat, email resmi, atau telepon yang tertera di halaman bantuan.
>
> Sumber: -

### T8 — Tidak ada di KB

**Query:** Apakah platform ini juga menjual tiket pesawat dan hotel?  
**Expected FAQ:** -

| Rank | FAQ | Kategori | Pertanyaan FAQ | Score | Masuk context |
|---|---|---|---|---|---|
| 1 | #1 | Pemesanan | Bagaimana cara melakukan pemesanan di platform ini? | 0.6562 | tidak |
| 2 | #2 | Pemesanan | Apakah saya bisa memesan tanpa membuat akun? | 0.6413 | tidak |
| 3 | #17 | Pembayaran | Metode pembayaran apa saja yang tersedia? | 0.6384 | tidak |

**Jawaban LLM** (`gemini-3.5-flash-lite`):

> Halo! Mohon maaf, informasi mengenai apakah platform ini menjual tiket pesawat dan hotel saat ini belum tersedia di knowledge base kami. Untuk informasi lebih lanjut, silakan menghubungi customer service kami melalui live chat, email resmi, atau telepon yang tertera di halaman bantuan.
>
> Sumber: -
