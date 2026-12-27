# RuangSQL • PRD dan panduan implementasi Codex
Versi rancangan 2.0 | Surya Winaldi Yakin | Bahasa Indonesia | Web responsif

**Cara memakai dokumen** — Simpan sebagai RuangSQL_v2.md di akar repo. Salin prompt utama di §10 untuk pekerjaan pertama. Setiap tahap berikutnya punya prompt dan syarat lulus. Seluruh angka kapasitas, skor dan target di sini adalah spesifikasi yang perlu diuji.

## 1. Masalah dan hasil yang diharapkan

Seorang pemula mampu meniru SELECT, tetapi kesulitan mengubah pertanyaan bisnis menjadi kueri. Seorang analis bisa memperoleh omzet dua kali lipat akibat JOIN meski editor menyatakan sukses. RuangSQL melatih tiga kemampuan berurutan. Tentukan arti satu baris, tulis dan jalankan SQL, lalu buktikan apakah hasilnya menjawab pertanyaan.

Pengguna utama adalah mahasiswa yang mulai dari nol dan calon analis yang ingin berlatih mandiri. Pengguna kedua adalah pengajar yang ingin membagikan berkas latihan. Setelah jalur inti, peserta mampu membaca ERD, mengolah tabel, memeriksa metrik, merancang skema sederhana dan mempertanggungjawabkan analisis pada data baru.

**Keputusan produk** — Masuk sebagai tamu tanpa instalasi server. Bahasa materi Indonesia, istilah SQL tetap asli dengan glosarium. Jalur belajar terarah dan laboratorium bebas bisa dibuka sejak awal. Versi pertama beroperasi lokal. Akun, sinkronisasi, kelas, tutor AI, server MySQL dan sertifikasi terverifikasi menjadi opsi lanjutan. Semua latihan inti dapat bekerja tanpa API berbayar.

## 2. Alur belajar dan navigasi

~~~mermaid
flowchart TD
 A[Mulai] --> B{Sudah pernah menulis SQL?}
 B -->|Belum| C[Orientasi dan tabel mini]
 B -->|Sudah| D[Diagnostik opsional]
 D --> E[Pilih unit rekomendasi]
 C --> E
 E --> F[Pelajari konsep dan prediksi hasil]
 F --> G[Ketik dan jalankan SQL]
 G --> H{Berhasil dieksekusi?}
 H -->|Tidak| I[Lokasi error dan petunjuk]
 I --> G
 H -->|Ya| J[Periksa hasil pada beberapa dataset]
 J --> K{Sesuai kontrak?}
 K -->|Tidak| L[Bandingkan baris dan perbaiki logika]
 L --> G
 K -->|Ya| M[Tantangan variasi mandiri]
 M --> N[Catat penguasaan dan jadwalkan ulasan]
 N --> E
~~~

- /belajar menampilkan tombol Lanjutkan, tujuan sesi, satu antrean ulasan dan peta tahap. Unit menampilkan prasyarat, perkiraan waktu, status dan alasan rekomendasi. Materi bisa ditinjau kapan saja.
- /pelajaran/:id menampilkan pertanyaan, contoh tabel, diagram, editor, hasil dan umpan balik. URL langsung valid setelah refresh. Tombol Kembali memulihkan draf.
- /lab berisi workspace terpisah dengan penjelajah skema, editor multi-tab, hasil, pesan mesin, riwayat dan ekspor.
- /data memuat katalog, ERD, kamus kolom, contoh baris, sumber, ukuran dan tombol Salin ke Lab. /proyek memuat brief dan rubrik. /progres menampilkan kemampuan per konsep, kesalahan berulang, jadwal ulasan dan ekspor progres.
- Diagnostik berisi enam tugas singkat dari proyeksi hingga JOIN dan agregasi. Rekomendasikan konsep pertama yang gagal. Pengguna boleh melewati diagnostik. Hasilnya tidak memberi kelulusan otomatis.

## 3. Kurikulum target

Delapan tahap, 24 unit. Setiap baris berikut adalah satu unit berisi tiga pelajaran berurutan pada kolom materi. Target 72 pelajaran, masing-masing satu latihan terbimbing dan dua tugas mandiri dengan konteks berbeda, total 216 latihan inti. Tambahkan delapan checkpoint berisi lima soal baru dan tiga proyek. Angka ini merupakan target katalog lengkap. Rilis pertama dibatasi di §9.

|Unit|Tiga pelajaran berurutan|Bukti kemampuan|
|---|---|---|
|A1 Orientasi|Tabel dan SELECT pertama • baris, kolom dan tipe • database, DBMS dan kunci unik|Ambil nama menu lalu jelaskan arti satu baris|
|A2 Membaca|Memilih beberapa kolom dan FROM • alias AS dan komentar • DISTINCT|Ambil daftar kota unik tanpa mengubah tabel|
|A3 Memilih|WHERE dan perbandingan • AND, OR, NOT dan kurung • ORDER BY, LIMIT dan pemecah seri|Cari lima transaksi terbesar dengan urutan stabil|
|B1 Kondisi|IN dan BETWEEN • LIKE dan wildcard • NULL dan logika tiga nilai|Bedakan data kosong, string kosong dan nol|
|B2 Transformasi|CAST dan hitung desimal • TRIM, LOWER dan penggabungan teks • CASE, COALESCE dan NULLIF|Kelompokkan pesanan tanpa pembagian nol|
|B3 Waktu|DATE dan TIMESTAMP • interval setengah terbuka • bulan dan zona waktu bisnis|Ambil semua transaksi Januari termasuk malam terakhir|
|C1 Ringkasan|COUNT dan COUNT DISTINCT • SUM, AVG, MIN, MAX • pengaruh NULL dan penyebut|Hitung pelanggan, pesanan dan rata-rata dengan unit benar|
|C2 Kelompok|GROUP BY • HAVING vs WHERE • urutan logis SELECT|Temukan kota dengan minimal lima pembeli aktif|
|C3 Metrik|Agregasi bersyarat • rasio tertimbang • periode parsial pada satu tabel|Bangun KPI pembatalan bulanan dengan definisi eksplisit|
|D1 Relasi|PK, FK, ERD dan kardinalitas • INNER JOIN • LEFT JOIN dan posisi filter|Tampilkan pelanggan tanpa pembelian|
|D2 Risiko JOIN|Kunci majemuk • relasi banyak ke banyak • hitung baris sebelum dan sesudah JOIN|Temukan pesanan yang berlipat setelah JOIN pembayaran|
|D3 Kombinasi|UNION dan UNION ALL • INTERSECT dan EXCEPT • self join|Bandingkan pelanggan dua periode serta hierarki kategori|
|E1 Subkueri|Skalar dan tabel turunan untuk praagregasi • EXISTS dan NOT EXISTS • korelasi dan jebakan NOT IN|Cari produk yang belum pernah terjual|
|E2 CTE|WITH sederhana • CTE bertingkat • rekursi dan kondisi berhenti|Telusuri kategori beserta kedalamannya|
|E3 Mutu data|Profil kelengkapan • deteksi duplikat • audit sebelum dan sesudah transformasi|Susun laporan pengecualian yang dapat ditelusuri|
|F1 Peringkat|OVER dan PARTITION BY • ROW_NUMBER • RANK dan DENSE_RANK|Pilih tiga produk tiap wilayah sesuai aturan seri|
|F2 Tren|Kalender lengkap dengan LEFT JOIN dan LAG/LEAD • ROWS vs RANGE • kumulatif dan moving average|Hitung perubahan bulanan termasuk bulan tanpa transaksi|
|F3 Analitik|Dedup deterministik • gaps and islands • sesi dengan ambang waktu|Pisahkan sesi pengguna yang terputus 30 menit|
|G1 Desain|Entitas dan normalisasi • CREATE TABLE dan constraint • ALTER dan migrasi|Buat skema perpustakaan yang menolak pinjaman yatim|
|G2 Menulis|INSERT dan upsert • UPDATE dan DELETE terarah • BEGIN, SAVEPOINT, ROLLBACK, COMMIT|Batalkan koreksi stok yang salah lalu buktikan saldo|
|G3 Kinerja|VIEW • indeks tunggal dan gabungan • membaca EXPLAIN|Jelaskan rencana kueri dan biaya pemeliharaan indeks|
|H1 Retensi|Pembelian pertama teramati • umur cohort • sensor kanan dan retensi tertimbang|Bedakan nol teramati dan bulan yang belum tersedia|
|H2 Pelanggan|Snapshot RFM • skor, ties dan segmen • evaluasi periode berikutnya|Hindari kebocoran informasi masa depan|
|H3 Produk digital|Validasi urutan event • funnel dan jendela konversi • sensitivitas definisi KPI|Bandingkan konversi tujuh dan empat belas hari|

Prasyarat default mengikuti urutan tabel. G1 bisa dimulai setelah D2 dan B2. H1 memerlukan F2 dan E3, H2 memerlukan H1, H3 memerlukan F3 dan C3. Sediakan jalur cepat analis A–F lalu H dan jalur desain A–D lalu G. Tampilkan keterkaitan prasyarat sebagai graf bebas siklus. Materi tambahan setelah G3 dapat membahas isolasi transaksi, deadlock, hak akses, backup dan replikasi melalui ilustrasi kasus. Simulasi satu sesi tidak cukup untuk menilai perilaku multi-koneksi.

### Format pelajaran 8–15 menit

Mulai dari pertanyaan konkret. Tampilkan tabel mini 4–8 baris dan sorot satu baris beserta artinya. Minta prediksi sebelum menjalankan contoh. Berikan satu visual yang relevan, contoh beranotasi, latihan modifikasi, dua tugas mandiri, pembahasan alasan dan satu pertanyaan refleksi. Jelaskan istilah saat pertama muncul. Tawarkan tiga tingkat bantuan berupa pertanyaan penuntun, petunjuk klausa dan kerangka berongga. Setelah membuka solusi, beri soal variasi baru untuk membuktikan penguasaan.

Untuk filter, animasikan baris yang memenuhi kondisi. Untuk JOIN, tunjukkan pasangan kunci beserta penggandaan. Untuk agregasi, lipat baris menjadi kelompok. Untuk window, sorot partisi dan frame sambil mempertahankan baris. Semua visual memiliki versi tabel dan deskripsi teks. Mode Langkah demi langkah mengikuti contoh terkurasi, dengan tabel perantara dihitung dari kueri tahap yang sudah diuji.

~~~mermaid
flowchart LR
 A[FROM dan JOIN] --> B[WHERE]
 B --> C[GROUP BY dan agregasi]
 C --> D[HAVING]
 D --> E[Window dan proyeksi SELECT]
 E --> F[DISTINCT]
 F --> G[ORDER BY]
 G --> H[LIMIT dan OFFSET]
~~~

Diagram ini menggambarkan urutan logis SELECT sederhana. Optimizer dapat memilih urutan kerja fisik yang berbeda.

## 4. Contoh pelajaran lengkap D1.3

**Pertanyaan** — Tim layanan ingin menghubungi seluruh pelanggan, termasuk yang belum pernah membayar. Tampilkan customer_id dan paid_orders untuk setiap pelanggan, urutkan berdasarkan customer_id menaik. Satu baris mewakili satu pelanggan. Hitung pesanan berstatus paid saja.

~~~sql
CREATE TABLE customers(customer_id integer PRIMARY KEY, name text NOT NULL);
CREATE TABLE orders(order_id integer PRIMARY KEY,
 customer_id integer REFERENCES customers, status text NOT NULL);
INSERT INTO customers VALUES (1,'Ayu'),(2,'Bima'),(3,'Citra');
INSERT INTO orders VALUES (11,1,'paid'),(12,1,'paid'),(13,2,'cancelled');
~~~

Prediksi dulu nasib Bima dan Citra. Setelah menyaring pasangan di ON, Ayu cocok dengan 11 dan 12. Bima serta Citra masing-masing memperoleh satu baris dengan order_id NULL. COUNT pada kunci pesanan mengabaikan NULL.

~~~sql
SELECT c.customer_id, COUNT(o.order_id) AS paid_orders
FROM customers AS c
LEFT JOIN orders AS o
  ON o.customer_id = c.customer_id AND o.status = 'paid'
GROUP BY c.customer_id
ORDER BY c.customer_id;
~~~

Hasil yang diharapkan adalah (1,2), (2,0), (3,0). Jika hanya Ayu yang muncul, tanyakan apakah WHERE membuang pasangan kosong. Jika Citra dihitung satu, minta peserta membandingkan COUNT(*) dengan COUNT(o.order_id). Terima agregasi bersyarat atau subquery ekuivalen pada tugas hasil. Latihan khusus teknik LEFT JOIN memiliki rubrik teknik tersendiri.

Variasi 1 meminta daftar pelanggan dengan nol pesanan paid. Variasi 2 menambah kolom amount dan meminta jumlah nominal paid dengan nol untuk pelanggan tanpa pembayaran. Refleksi meminta peserta menjelaskan mengapa filter status pada WHERE dapat menghilangkan pelanggan. Dataset uji kedua menambahkan pelanggan dengan nama sama dan ID berbeda. Dataset ketiga berisi pelanggan tetapi tabel orders kosong. Uji juga pelanggan dengan status campuran.

## 5. Editor dan laboratorium

**Desktop** — Navigasi ringkas di atas. Panel kiri 32% berisi tab Soal, Materi, Skema. Bagian kanan terbagi editor dan hasil dengan pembatas yang dapat digeser. Tampilkan dialek aktif, status mesin, Jalankan, Periksa, Hentikan dan Reset. Hasil memiliki tab Data, Pesan dan Perbandingan. Contoh jawaban berada di balik tindakan eksplisit. Di Lab, pohon tabel menampilkan tipe, PK, FK, nullability dan contoh 20 baris. Sisipkan nama kolom lewat klik.

**Ponsel** — Beralih antara Soal, Kode dan Hasil tanpa kehilangan posisi. Toolbar SQL menyediakan tanda kurung, kutip dan koma. Hindari tombol tertutup keyboard. Tabel dapat digulir horizontal di dalam panel. Uji 360, 768 dan 1440 piksel, zoom 200%, navigasi keyboard, fokus terlihat, pembaca layar, kontras WCAG AA dan reduced motion. Gunakan latar terang, teks biru tua, aksen hijau kebiruan, monospace untuk kode. Gunakan ikon dan teks untuk status.

**Editor** — Syntax highlighting, nomor baris, undo, autocomplete dari skema lokal, tab berkas, penyimpanan draf, salin, format dan riwayat 50 eksekusi per workspace. Ctrl/Cmd+Enter menjalankan seleksi atau pernyataan aktif. Jalankan semua hanya di Lab. Pertahankan posisi error asli, tampilkan pesan Indonesia beserta detail PostgreSQL yang bisa dibuka. Tampilkan waktu, baris terdampak, jumlah baris yang ditampilkan dan status pemotongan. Bedakan nol baris dari kegagalan. Periksa selalu memakai jawaban lengkap.

**Data milik pengguna** — Buat workspace kosong, duplikasi contoh atau impor CSV. Wizard tabel memakai nama, tipe, panjang, wajib isi, default, PK, UNIQUE dan FK. Tampilkan SQL yang akan dijalankan. Izinkan tambah dan edit baris melalui formulir terparameterisasi. Tampilkan dampak perubahan dan konfirmasi tindakan destruktif. Sediakan ekspor CSV, skrip SQL dan cadangan workspace versi lokal. Reset latihan hanya menyentuh salinan soal aktif.

**Impor** — Pilih berkas UTF-8, delimiter, header dan simbol NULL. Pratinjau 50 baris, pertahankan kode dengan nol di depan, minta konfirmasi tipe dan format tanggal. Deteksi nama ganda, FK yatim dan baris rusak. Validasi seluruh berkas sebelum commit, laporkan nomor baris dan sediakan unduhan kesalahan. Batas awal 5 MiB atau 50.000 baris per berkas, diuji ulang di ponsel. Uji koma dalam kutip, multiline, BOM, karakter Indonesia dan string kosong. Ekspor aman untuk spreadsheet harus menangani teks yang dapat dibaca sebagai formula.

## 6. Dunia data dan proyek

Gunakan data sintetis berlabel untuk pembelajaran, dengan generator deterministik, versi dan seed. Angka berikut target generator. Pisahkan data mentah bermasalah di staging dari skema bersih ber-constraint. Setiap tabel memiliki deskripsi grain, rentang waktu, definisi kolom, satuan, contoh, kunci dan aturan missing.

1. Kedai mini untuk A–C. Tabel menu untuk orientasi (nama dan harga), lalu tiga tabel dengan 12 pelanggan, 40 pesanan dan 80 baris item. Sediakan subset kecil yang dapat dihitung manual.
2. Pasar Nusantara untuk D–H. Target 2.000 pelanggan, 500 produk, 12.000 pesanan dalam 24 bulan dan sekitar 35.000 item. Gunakan rupiah bulat, waktu simpan UTC, kalender bisnis Asia/Jakarta. Sertakan pembayaran terpisah, kegagalan bayar, retur parsial, pelanggan tanpa transaksi, tanggal kembar, status batal dan bulan observasi terakhir parsial.
3. Langkah Digital untuk F–H. users, sessions, events, campaigns, subscriptions. Target 30.000 event. Sediakan event ganda, pengguna anonim, sesi lintas tengah malam, pembelian sebelum klik dan pengguna yang belum memiliki 7 hari pengamatan.
4. Perpustakaan untuk G. books, copies, members, loans, fines. Satu judul memiliki beberapa eksemplar. Uji peminjaman aktif ganda dan pengembalian yang mendahului peminjaman.
5. Studi data riil opsional menggunakan Online Retail II dari UCI. Cantumkan atribusi, lisensi, URL, tanggal akses, transformasi dan jumlah baris. Gunakan subset terukur dan jelaskan pemilihannya. Jangan menambahkan status pengiriman fiktif ke data asli.

### Skema acuan Pasar Nusantara

|Tabel dan satuan baris|Kolom inti|
|---|---|
|customers • pelanggan|customer_id PK, city, region, joined_at, channel, tier|
|categories • kategori|category_id PK, parent_id FK ke kategori, name|
|products • produk|product_id PK, category_id FK, sku unik, brand, list_price, active|
|sellers • toko|seller_id PK, city, joined_at, rating|
|orders • pesanan|order_id PK, customer_id FK, ordered_at, status, shipping_fee, coupon_id FK opsional|
|order_items • baris produk|item_id PK, order_id FK, product_id FK, seller_id FK, qty, unit_price, line_discount|
|payments • percobaan bayar|payment_id PK, order_id FK, method, amount, status, paid_at|
|returns • pengembalian item|return_id PK, item_id FK, returned_at, qty, refund_amount, reason, status|
|shipments • paket|shipment_id PK, order_id FK, carrier, promised_at, shipped_at, delivered_at|
|coupons • kupon|coupon_id PK, code unik, starts_at, ends_at, campaign|
|reviews • ulasan|review_id PK, item_id FK, stars, reviewed_at, comment|

Nilai barang per baris = qty × unit_price − line_discount. Diskon sudah mencakup alokasi kupon. Nilai bersih periode = nilai barang pesanan paid atau completed menurut tanggal pesan dikurangi refund approved menurut tanggal persetujuan yang diwakili returned_at pada generator. Dokumentasikan pengertian timestamp itu. Ongkir terpisah. Agregasikan item, pembayaran dan retur sesuai grain sebelum digabung. Jumlah refund disetujui per item maksimal nilai baris. Nilai pembayaran sukses direkonsiliasi terhadap barang dan ongkir sebelum refund.

**Tiga proyek kelulusan**

- Setelah E1, audit omzet. Temukan penggandaan JOIN, hitung ulang nilai per bulan dan buktikan dengan total kontrol.
- Setelah G, bangun perpustakaan. Serahkan DDL, data uji, transaksi gagal yang di-rollback dan rencana query pencarian.
- Setelah H, selidiki penurunan retensi. Bandingkan cohort pada usia sama, periksa perubahan komposisi kanal dan usulkan eksperimen. Serahkan skrip, hasil, grafik dan memo maksimal 300 kata.

Rubrik proyek 100 poin meliputi hasil 40, grain dan definisi 20, kasus batas 15, keterbacaan 10, interpretasi dan keterbatasan 15. Otomatisasi hasil dan kasus batas. Sisanya memakai rubrik mandiri atau pengajar dengan label jelas. Simpan skor otomatis terpisah dari penilaian manual. Ambang usulan 80 dengan seluruh uji kritis lulus.

## 7. Penilaian yang dapat dipercaya

Jalankan menampilkan hasil atau error. Periksa mengevaluasi semantik pada data contoh dan minimal dua variasi independen. Bandingkan dengan hasil referensi dari fixture bersih tersendiri. Jawaban berbeda dengan hasil ekuivalen diterima. Penilaian lokal merupakan alat belajar. Pengguna dapat mengakses aset yang dikirim ke browser.

1. Setiap soal menyimpan ID stabil, versi, prasyarat, tujuan, instruksi, grain, dialek, dataset, fixture, SQL referensi, kolom dan tipe, aturan alias, urutan, toleransi, teknik wajib bila ada, tiga hint, pembahasan, solusi alternatif dan contoh salah.
2. Latihan baca menerima satu pernyataan baca yang diperiksa parser dialek dan dijalankan dalam transaksi baca pada database terisolasi. Tolak modifikasi dalam CTE dan perintah di luar lingkup. Gunakan pembatasan eksekusi mesin bersama isolasi worker. Jangan mengandalkan pencarian kata dengan regex.
3. Abaikan urutan baris jika tidak diminta, pertahankan multiplicity dengan multiset. Jika urutan dinilai, sebutkan tie-breaker atau izinkan permutasi di dalam tie. Bedakan NULL, nol, string kosong, kapitalisasi dan tipe. Cocokkan decimal uang dengan presisi tepat. Toleransi absolut dan relatif float diatur per soal. Normalisasi timestamp sesuai kontrak. Hasil terpotong tidak boleh dinilai lulus.
4. Untuk DDL/DML, pakai salinan sekali pakai dan nilai kondisi akhir tabel, constraint, efek samping dan baris yang wajib tetap utuh. Uji constraint dengan insert valid serta invalid. Untuk transaksi, jalankan skrip di database khusus lalu buang seluruh salinan. Untuk EXPLAIN, nilai penalaran dan struktur rencana sesuai fixture. Hindari syarat waktu absolut.
5. Umpan balik berurutan meliputi error sintaks, nama kolom, bentuk hasil, baris hilang atau berlebih, nilai berbeda dan urutan. Tampilkan maksimal tiga contoh dari fixture publik. Untuk variasi lain beri kategori masalah. Nyatakan dugaan penyebab sebagai saran pemeriksaan. Jika mesin gagal, simpan kode dan tawarkan ulang tanpa penalti.
6. CI menjalankan semua solusi referensi, alternatif dan minimal dua jawaban salah per soal. Sertakan kueri hardcode hasil contoh, kesalahan duplikasi JOIN, ORDER BY tidak stabil, NULL, tabel kosong, batas waktu dan reset lintas sesi. Validasi skema konten, slug unik dan graf prasyarat.

## 8. Arsitektur dan motivasi

Stack usulan React, TypeScript strict, Vite, CodeMirror 6, PGlite dalam Web Worker, IndexedDB, validator skema konten, Vitest dan Playwright. Kunci versi yang benar-benar diuji. Pisahkan UI dari adapter mesin dengan operasi init, seed, run, inspect, cancel, reset dan dispose. Pisahkan grader, katalog materi, progres dan penyimpanan. Gunakan hosting statis dengan fallback rute atau hash router. Uji aset WASM production di subpath.

PGlite menjalankan PostgreSQL di browser. Selalu tampilkan label PostgreSQL. Sediakan kartu padanan MySQL 8.4 untuk identifier, LIMIT, tanggal, AUTO_INCREMENT, upsert, concatenation dan perilaku NULL. Contoh padanan hanya diberi label teruji MySQL setelah dijalankan pada mesin tersebut. Jika kompatibilitas MySQL penuh diperlukan, sediakan adapter terpisah dengan lingkungan sesi sementara berizin minimum, kuota dan pemusnahan sesi. Hindari penggantian string SQL otomatis.

Pisahkan database contoh read-only, salinan penilaian sementara dan workspace pribadi persisten. Batasi satu pekerjaan aktif per worker. Target awal timeout 5 detik sesudah mesin siap, 200 baris per halaman, maksimum hasil penilaian 5.000 baris. Uji pembatasan sebelum materialisasi hasil besar. Jika macet, hentikan worker, abaikan respons lama berdasarkan request ID dan pulihkan state committed. Cadangkan sebelum migrasi. Tangani kuota penuh, tab bersaing dan data lokal terhapus. Jangan mengirim SQL, CSV atau isi hasil ke layanan eksternal. Render nilai sebagai teks aman.

Model lokal minimal mencakup profile, lessonProgress, attempts, reviewQueue, workspaces, drafts dan settings. Attempt mencatat exerciseId, contentVersion, waktu, status, kategori kesalahan, bantuan dan durasi. Draf tersimpan berdasarkan workspace dan soal. Ekspor dan impor JSON berversi disertai validasi dan pratinjau konflik.

Penguasaan per konsep bergerak dari baru, berlatih, mandiri hingga dikuasai. Dua tugas mandiri berbeda yang lulus tanpa melihat solusi membuka status mandiri. Ulasan benar setelah jeda minimal satu hari membuka status dikuasai. Jadwalkan ulasan pada hari ke-1, 3, 7 dan 14 setelah keberhasilan, kembali ke interval pertama jika gagal. Checkpoint lulus 4/5 dengan tugas inti benar. Beri 10 XP sekali untuk keberhasilan mandiri pertama per tugas, 5 XP per ulasan jatuh tempo yang berhasil. Gunakan tanggal lokal pengguna untuk streak. Sesi gagal tetap bisa dilanjutkan tanpa batas nyawa. Pengguna dapat menyembunyikan XP dan streak.

Ukuran keberhasilan pilot mencakup peserta baru yang menyelesaikan tugas mandiri pertama dalam sesi pertama, median waktu menuju kueri berhasil, proporsi peserta yang kembali hari ke-7 dan keberhasilan soal variasi tertunda. Definisikan penyebut terakhir hanya peserta yang mencoba variasi, laporkan pula cakupan peserta yang kembali. Ukur dengan persetujuan pada pilot. Target teknis ditentukan ulang setelah pengukuran perangkat nyata.

## 9. Tahapan dan kriteria penerimaan

|Tahap|Yang dibangun|Bukti sebelum lanjut|
|---|---|---|
|M0 Uji kelayakan|Prototipe worker, WASM, seed, persistence, pemulihan|Build production membuka tabel, query macet dapat dihentikan, data committed bertahan setelah refresh|
|M1 Irisan lengkap|A1–A3, sembilan pelajaran, 27 latihan, checkpoint A, demo D1.3 terpisah untuk QA, Lab dasar|Pengguna dari nol menjalankan query sendiri, salah lalu memperbaiki, progres tetap setelah reload, demo JOIN diuji|
|M2 Fondasi analis|B–D serta E1, checkpoint A–D, proyek omzet, ERD, wizard CSV dan tabel|39 pelajaran kumulatif, 117 latihan inti, empat checkpoint, satu proyek, impor gagal tidak merusak data|
|M3 SQL lanjutan|E2–G3, latihan perubahan data, transaksi, EXPLAIN, perpustakaan|63 pelajaran, 189 latihan, tujuh checkpoint, dua proyek, isolasi mutasi lulus|
|M4 Katalog penuh|H, proyek retensi, diagnostik, ulasan, aksesibilitas, ekspor dan pemulihan|72 pelajaran, 216 latihan, 40 soal checkpoint, tiga proyek, demo D1.3 dihitung sekali|
|M5 Rilis|Audit materi, pengujian lintas browser, dokumentasi, persiapan hosting|Semua pemeriksaan lulus atau pengecualian tercatat, versi rilis dan bukti uji tersedia|

Risiko utama adalah beban memori WASM di ponsel, nilai benar semu dari satu dataset, kehilangan data lokal dan keluasan penulisan materi. Selesaikan M0 lebih dulu. Setiap unit baru harus lolos uji isi, solusi dan tampilan sebelum dipublikasikan. Jangan tampilkan materi kosong sebagai selesai.

## 9A. Spesifikasi pengalaman pengguna v2

**Acuan visual** — Buka Preview.html secara lokal. Ini prototipe dua tugas proyeksi. Implementasikan ulang dengan komponen dan mesin SQL nyata. Jangan menyalin pemeriksa berbasis pola dari demo. Navigasi produksi memuat Beranda, Belajar, Lab, Progres. Katalog dan proyek dapat dibuka dari Belajar. Data pribadi ada di Lab. Pada kunjungan pertama, satu CTA langsung ke Kedai Pagi tanpa login atau tes wajib. Kunjungan berikutnya menawarkan Lanjutkan dengan judul dan draf terakhir.

**Tata letak** — Lebar isi maksimal 1120 px, grid 12 kolom, jarak 20–24 px, skala spasi 4/8/12/16/24/32. Beranda memakai panel hijau tua dengan ilustrasi tabel yang menyorot kolom sasaran, lalu agenda dan data mini. Hindari statistik kosong pada akun baru. Pelajaran awal memakai pembagian 45:55 supaya data sumber dan hasil terlihat bersama. Gunakan 32:68 di Lab atau soal panjang. Tinggi editor minimal 144 px, dapat diperbesar. Pada 760 px ke bawah tampilkan satu kolom, ringkasan tujuan tetap terlihat, pintasan menuju kode dan kembali ke data. Setelah eksekusi umumkan jumlah baris dan sediakan tautan ke hasil. Pada ponsel uji keyboard virtual dengan perangkat nyata.

**Identitas** — Latar #F5F6F2, panel #FFFFFF, teks #182D30, hijau #105A50, aksen #C0FC78 dengan teks gelap, editor #142D32. Gunakan system-ui 16 px untuk isi, 14 px untuk metadata, heading 28–44 px, monospace 16–18 px. Radius panel 20 px dan kontrol 12 px. Setiap tindakan utama minimal 44×44 CSS px sebagai target internal. Fokus keyboard jelas, kontras teks biasa setidaknya 4,5:1. Status memadukan teks dan ikon. Transisi sorot 150–200 ms dan hilangkan gerakan saat reduced motion. Gunakan ilustrasi berbasis tabel yang menjelaskan konsep.

**Sesi pertama** — Tampilkan tiga baris menu. Prediksi apakah SELECT * mengubah jumlah baris. Jalankan contoh lalu ubah * menjadi nama. Tombol Periksa menjalankan ulang kode sehingga peserta boleh langsung memakainya. Jika sukses, minta variasi harga tanpa menampilkan jawabannya. Jika kode berubah setelah penilaian, tandai hasil lama sebagai kedaluwarsa dan sembunyikan tombol lanjut. Saat keluar lalu kembali, pulihkan tujuan, draf dan status. Setelah kedua tugas selesai, buka ringkasan serta tautan pelajaran selanjutnya. Uji ulang alur dari awal lewat mode latihan ulang.

|Keadaan|Yang dilihat pengguna|Pemulihan|
|---|---|---|
|Mesin memuat|Menyiapkan tabel kedai, materi tetap terbaca|Aktifkan tombol saat siap atau tawarkan coba lagi|
|Sintaks gagal|Lokasi, bahasa sederhana, detail teknis opsional|Pindahkan fokus ke baris bermasalah atas permintaan|
|SQL valid, hasil salah|Tampilkan hasil aktual dan satu perbedaan paling relevan|Sorot kolom atau baris yang dimaksud, pertahankan kode|
|Hasil kosong|0 baris, tanpa asumsi kesalahan|Periksa syarat filter jika tugas meminta baris lain|
|Lulus|Jelaskan mengapa benar dan beri satu tindakan lanjut|Latihan variasi atau kembali ke jalur|
|Penyimpanan gagal|Label belum tersimpan|Salin kode atau ekspor sebelum keluar|
|Reset Lab|Nama workspace dan dampak tepat|Batal sebagai fokus awal, sediakan cadangan|

**Konsistensi belajar** — Setiap pelajaran mempunyai satu konsep utama. Dalam unit padat, jadikan rincian seperti RECURSIVE, RANGE, upsert dan gaps and islands sebagai bagian pendalaman terpisah yang bisa dilanjutkan kemudian. Sebelum D1 gunakan data satu tabel. C2 memakai tabel aktivitas dengan kota dan ID pembeli dalam satu tabel. Di D2 deteksi inflasi dengan membandingkan jumlah baris dan kunci unik. E1 memperbaikinya dengan agregasi pembayaran per order sebelum JOIN. Sediakan tabel kalender untuk F2. Untuk H2 gunakan tanggal snapshot tetap dan dokumentasikan ties. Tambahkan materi opsional pascainti tentang CROSS/FULL JOIN, operasi string lanjutan, percentile, JSON, parameterisasi dan perbandingan rencana query. Materi opsional di luar hitungan 72.

**Gate pengembangan** — Setelah M0 bangun dahulu A1.1 lengkap dalam M1. Uji jalur pemula, kesalahan, solusi ekuivalen, variasi, pemulihan draf dan tampilan 360 px. Perbaiki sebelum memperluas ke delapan pelajaran lain. D1.3 hanya untuk pratinjau internal hingga prasyarat selesai. Untuk A1.1 uji data dengan nama sama, harga sama dan urutan berubah. SELECT DISTINCT harus gagal jika menghilangkan duplikat.

**Pilot** — Rekrut lima pemula dan dua pengguna berpengalaman. Minta mereka memulai tanpa arahan, mengambil nama, memperbaiki SELECT *, kembali setelah refresh, lalu menemukan Lab. Catat waktu, salah klik dan bantuan fasilitator. Target awal minimal empat dari lima pemula menyelesaikan soal pertama dalam lima menit dan menjelaskan beda Jalankan dan Periksa. Bila gagal, revisi hambatan dan uji dengan peserta baru. Ini target evaluasi, belum hasil uji pengguna.

## 10. Prompt utama untuk Codex

~~~text
Baca RuangSQL_v2.md sampai selesai dan periksa struktur repo serta AGENTS.md. Bertindak sebagai engineer produk, pengajar SQL Indonesia dan QA. Bangun M0 kemudian M1 secara nyata pada repo ini. Buat keputusan teknis rutin secara mandiri. Jika repo kosong, inisialisasi stack §8. Pertahankan pekerjaan pengguna yang ada. Tulis docs/STATUS.md dengan matriks ID kebutuhan, file, tes dan bukti. Mulai implementasi setelah rencana singkat.

Ikuti §9A dan Preview.html untuk visual, bangun A1.1 terlebih dahulu sesuai gate. Implementasikan ulang logika dengan mesin nyata. Buktikan PGlite di worker pada production build, pembatalan dan persistensi. Lanjutkan hingga pengguna bisa masuk sebagai tamu, belajar A1–A3, mengetik SQL sendiri, menjalankan dan memeriksanya terhadap fixture independen, memperbaiki jawaban, mengikuti checkpoint, menutup dan membuka kembali progres. Sertakan demo D1.3 dari PRD dan Lab dasar yang dapat membuat tabel, mengisi data, menjalankan query, menyimpan dan mereset salinan. Gunakan materi Indonesia orisinal, diagram dan tabel konkret. Untuk materi pengantar gunakan tugas prediksi atau pemilihan kunci dengan validator khusus. Semua tugas SQL wajib menjalankan mesin nyata. Pisahkan status eksekusi dan kebenaran. Terapkan kontrak §7. Tampilkan dialek dengan jujur.

Jalankan lint, typecheck, unit, validasi konten, build dan E2E browser pada desktop serta ponsel. Periksa screenshot dan perbaiki masalah yang ditemukan. Beri README berisi cara instalasi, menjalankan, menguji dan memulihkan data. Catat versi, hasil aktual, keterbatasan dan langkah reproduksi. Jika tes terblokir, jelaskan penyebab dan lanjutkan bagian lain. Hindari tombol mati, data hasil hardcode dan halaman kosong. Jangan deploy atau push. Akhiri dengan daftar perubahan, bukti uji, lokasi screenshot dan status M0/M1.
~~~

### Prompt lanjutan per tahap

Gunakan satu blok per tugas dalam repo yang sama. Untuk pekerjaan konten besar, jalankan prompt produksi unit di bawah berulang untuk unit yang belum lengkap.

~~~text
M2. Baca PRD dan docs/STATUS.md. Uji ulang M1, lalu implementasikan B1–D3 dan E1 beserta checkpoint dan proyek audit omzet. Integrasikan demo D1.3 menjadi unit sebenarnya tanpa menghitung dua kali. Buat generator Pasar Nusantara, ERD, penjelajah skema, wizard tabel dan impor CSV transaksional. Buktikan dengan kasus pembayaran ganda dan FK yatim. Jalankan semua tes §9, perbarui status dengan angka aktual dan simpan bukti UI. Jangan deploy.
~~~

~~~text
M3. Baca PRD dan status. Implementasikan E2–G3 dan proyek perpustakaan. Tambahkan validator state DML/DDL, rollback, constraint, simulasi perubahan, CTE rekursif terbatas, window frame dan EXPLAIN. Uji bahwa kueri salah, timeout dan reset latihan tidak mengubah workspace pribadi. Verifikasi semua checkpoint, hitung katalog aktual, jalankan regresi dan perbarui status. Jangan deploy.
~~~

~~~text
M4. Implementasikan H1–H3, dataset event, proyek retensi, diagnostik, ulasan terjadwal, ekspor dan pemulihan. Pastikan cohort tak teramati berbeda dari nol, funnel memperhitungkan urutan event dan snapshot bebas data masa depan. Audit 72 pelajaran, 216 latihan inti, 40 soal checkpoint dan 3 proyek. Perbaiki kekurangan yang ditemukan. Uji keyboard, mobile, reduced motion dan pemulihan data. Catat bukti. Jangan deploy.
~~~

~~~text
M5. Audit repo sebagai penguji independen. Bandingkan setiap kriteria PRD dengan perilaku di production build. Coba solusi ekuivalen, jawaban salah yang kebetulan benar pada contoh, input kosong, nama kolom ganda, NULL, ties, CSV rusak, pembatalan, refresh, dua tab dan kuota penuh. Uji Chromium, Firefox dan WebKit bila tersedia. Periksa visual pada 360, 768 dan 1440 px. Perbaiki temuan lalu jalankan ulang tes relevan. Siapkan README GitHub, screenshot aktual, catatan versi, atribusi, panduan hosting statis dan daftar risiko tersisa. Jangan mengklaim tes yang tidak dijalankan. Tunggu izin untuk publikasi.
~~~

### Prompt produksi satu unit

~~~text
Ambil unit berikutnya yang belum lengkap pada milestone aktif menurut docs/STATUS.md. Baca prasyarat dan skema konten. Buat tiga pelajaran orisinal sesuai §3 dengan satu latihan terbimbing dan dua mandiri per pelajaran. Gunakan pertanyaan bisnis, tabel mini, diagram, prediksi, kode yang benar-benar berjalan, tiga hint, penjelasan di bawah hasil dan soal transfer. Untuk setiap soal SQL buat satu fixture publik dan dua variasi, solusi referensi, alternatif dan minimal dua jawaban salah dengan alasan gagal. Jalankan seluruh fixture melalui adapter aplikasi. Untuk tugas konsep, uji rubrik dan distraktor. Periksa konsistensi bahasa, grain, waktu, NULL, urutan dan pembulatan. Integrasikan ke navigasi, perbarui status dan laporkan bukti. Hindari duplikasi soal dengan sekadar mengganti nama.
~~~

## 11. Referensi dan alasan pemilihan

- [Harvard CS50 SQL](https://cs50.harvard.edu/sql/) memberi kerangka dari query, relasi dan desain hingga optimisasi serta proyek akhir.
- [SQLBolt](https://sqlbolt.com/) memberi contoh pembelajaran konsep singkat yang langsung diikuti latihan. Materi RuangSQL ditulis ulang secara orisinal.
- [PGlite](https://pglite.dev/) menjadi dasar keputusan menjalankan PostgreSQL melalui WebAssembly di browser.
- [MySQL 8.4 Window Functions](https://dev.mysql.com/doc/refman/8.4/en/window-functions.html) menjadi acuan perbandingan fitur analitik dengan MySQL.

Penempatan materi KPI, audit JOIN, cohort, RFM, funnel, jumlah latihan dan aturan kemajuan merupakan rancangan produk untuk calon analis. Efektivitasnya perlu dievaluasi melalui uji pengguna.

- [Tutorial PostgreSQL](https://www.postgresql.org/docs/current/tutorial.html) sebagai pembanding cakupan dasar hingga transaksi.
- [W3C WCAG 2.2](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) untuk target interaksi.
