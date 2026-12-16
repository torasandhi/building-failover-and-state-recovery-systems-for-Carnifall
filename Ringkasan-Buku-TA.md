# BUKU TUGAS AKHIR / PROYEK AKHIR

**PERANCANGAN, IMPLEMENTASI, DAN EVALUASI SISTEM *FAILOVER* DAN *STATE RECOVERY* PADA GAME *CO-OP* CARNIFALL MENGGUNAKAN UNREAL ENGINE 5**

**Tora Sandhi Kamulian**  
NRP 5223600013  

**DOSEN PEMBIMBING**  
Halimatus Sa’dyah S. Kom, M. Kom — NIP 199007012015042001  
Rizky Yuniar Hakkun S.Kom, MT. — NIP 198106222008121003  

PROGRAM STUDI SARJANA TERAPAN TEKNOLOGI GAME  
DEPARTEMEN TEKNOLOGI MULTIMEDIA KREATIF  
POLITEKNIK ELEKTRONIKA NEGERI SURABAYA  
2026

<!-- > **Catatan Sinkronisasi Naskah:** Dokumen Markdown ini disusun 1-ke-1 mengikuti struktur dan isi naskah DOCX utama (`5223600013_Tora Sandhi Kamulian_11GT-A_Design, implement, and evaluate Failover and State Recovery.docx`) hingga akhir Bab 3 beserta Daftar Pustaka, yang telah diperbarui agar sesuai dengan arsitektur akhir sistem (*Unreal Engine 5.6* + *C# ASP.NET Core Recovery Backend* + *Cloud Firestore* + *Local Backup Fallback*), seluruh 52 kelas uji otomatis Gauntlet, perbaikan nomor referensi, serta diagram Mermaid bertema putih (*white background* dan *white theme*). Bab 4 dan Bab 5 disiapkan sebagai kerangka yang akan diisi setelah seluruh eksperimen akhir dijalankan dan direkam. -->

---

## DAFTAR ISI

- **BAB 1 PENDAHULUAN**
  - 1.1 Latar Belakang
  - 1.2 Permasalahan
  - 1.3 Tujuan
  - 1.4 Manfaat (1.4.1 Developer, 1.4.2 Pemain, 1.4.3 Akademis)
  - 1.5 Batasan Penelitian
  - 1.6 Sistematika Penulisan
- **BAB 2 KAJIAN PUSTAKA**
  - 2.1 Penelitian yang Berkaitan (2.1.1–2.1.7)
  - 2.2 Model *Client-Host* pada Game *Co-op*
  - 2.3 *Authority*, *Replication*, *In-Memory Backup*, dan *Persistent Checkpoint*
  - 2.4 *Ownership* dan *Lifetime* Data
  - 2.5 *Checkpoint* dan Kebijakan *Rollback* (2.5.1–2.5.2)
  - 2.6 Arsitektur *Backend* Koordinasi, Identitas, Transaksi Atomik, dan Mekanisme *Lease*
  - 2.7 *Failover*, *Reconnection*, dan *State Recovery*
  - 2.8 *Game State* dan Kesiapan *Restoration*
  - 2.9 Metode Pengembangan dan Evaluasi (2.9.1–2.9.2)
  - 2.10 Posisi dan Kontribusi Penelitian
- **BAB 3 METODOLOGI DAN RANCANGAN SISTEM**
  - 3.1 Tahapan Penelitian
  - 3.2 Konteks Permainan Carnifall
  - 3.3 *Game State* dan Transisinya (3.3.1–3.3.4)
  - 3.4 Arsitektur Sistem *Recovery*, Pembagian Tanggung Jawab, dan Pemilik Data (3.4.1–3.4.2)
  - 3.5 Sistem *Gameplay* yang Berkaitan dengan Pemulihan (3.5.1–3.5.9)
  - 3.6 Klasifikasi Data *Checkpoint*, Metadata *Backend*, dan Data *Reset* (3.6.1–3.6.3)
  - 3.7 *Capture*, *Versioning*, dan Distribusi *Backup* (3.7.1–3.7.3)
  - 3.8 Koordinasi *Host Selection*, *Replacement Session*, *Cancel*, *Resume*, dan *Cleanup* (3.8.1–3.8.5)
  - 3.9 *Restoration* pada *Replacement Host* (3.9.1–3.9.4)
  - 3.10 Batas Operasional dan Risiko yang Diketahui
  - 3.11 Rancangan Lingkungan Pengujian (3.11.1–3.11.3)
  - 3.12 Skenario Pengujian (3.12.1–3.12.8)
  - 3.13 Parameter Evaluasi (3.13.1–3.13.7)
  - 3.14 Pencatatan Bukti dan Pengolahan Data
  - 3.15 Kriteria Keberhasilan dan Rencana Pengulangan (3.15.1–3.15.2)
  - 3.16 Validitas Evaluasi dan Arah Pengembangan
- **BAB 4 HASIL DAN PEMBAHASAN** *(Menunggu Data Pengujian Akhir)*
- **BAB 5 KESIMPULAN DAN SARAN** *(Menunggu Data Pengujian Akhir)*
- **DAFTAR PUSTAKA**

## DAFTAR GAMBAR

- Gambar 2.1 Model *client-host* dan titik kegagalan *host*
- Gambar 2.2 Perbandingan *live replication*, *in-memory backup*, dan *persistent checkpoint*
- Gambar 2.3 Perbandingan *lifetime* data pada *World*, *GameInstance*, *backend*, dan *database*
- Gambar 2.4 Hubungan data yang konsisten dalam satu *checkpoint* dan kebijakan *rollback*
- Gambar 2.5 Urutan izin *host* (*hosting permission*), *lease*, *grace period*, dan publikasi *session*
- Gambar 2.6 Tahapan *failover*, *reconnection*, dan *state restoration*
- Gambar 2.7 Kesiapan *gameplay* (*readiness*) sebelum *restoration*
- Gambar 2.8 Hubungan Gauntlet, *test controller*, *fault injection*, dan *test oracle*
- Gambar 2.9 Posisi kontribusi penelitian Carnifall
- Gambar 3.1 Tahapan penelitian ADDIE dan keluaran setiap tahap
- Gambar 3.2 Alur permainan normal Carnifall
- Gambar 3.3 Pembuatan, pencarian *session*, dan *unfinished-match lookup* dari Main Menu
- Gambar 3.4 *Ready state* dan *start* dari Lobby normal maupun *recovery Lobby*
- Gambar 3.5 Arsitektur utama sistem *recovery* (Unreal Engine – C# *Backend* – Cloud Firestore & *Local Backup*)
- Gambar 3.6 Arah dependensi modul dan peta pemilik data *checkpoint* Carnifall
- Gambar 3.7 *Lifetime* setiap jenis data pada *World*, *GameInstance*, proses *backend*, dan dokumen Firestore
- Gambar 3.8 Alur *capture*, *versioning*, unggah ke *backend*, dan pengiriman *local backup*
- Gambar 3.9 Alur permintaan, perpanjangan (*renewal*), dan pelepasan (*release*) izin *host* secara atomik
- Gambar 3.10 Alur publikasi kesiapan *replacement session* dan proses *find/join*
- Gambar 3.11 Alur *Cancel* pada status yang didukung dan *Timeout* 120 detik
- Gambar 3.12 Alur *Startup Unfinished-Match Lookup* dan *Resume / Not Now*
- Gambar 3.13 Alur *Intentional Leave*, penghapusan *Game Over*, dan pembersihan kedaluwarsa 24 jam
- Gambar 3.14 Perbandingan mode *backend-managed* dan jalur *local recovery fallback*
- Gambar 3.15 Urutan *restoration* pada *replacement host* hingga *replication* dan *presentation* UI
- Gambar 3.16 Arsitektur lingkungan pengujian otomatis Gauntlet dengan `RecoveryHttpRelay`
- Gambar 3.17 Rancangan alur pencatatan dan penyajian bukti evaluasi

## DAFTAR TABEL

- Tabel 2.1 Literatur Utama, Jenis Sumber, dan Hubungannya dengan Penelitian
- Tabel 2.2 Pengenal (*Identifiers*) pada Sistem *Recovery* Carnifall
- Tabel 3.1 Keluaran Tahapan Penelitian
- Tabel 3.2 *Game State* dan Data yang Digunakan
- Tabel 3.3 Pemilik Data Aktif dan Perannya pada *Recovery*
- Tabel 3.4 Klasifikasi Data *Checkpoint*, Metadata *Backend*, dan Data yang Direset
- Tabel 3.5 Spesifikasi Lingkungan, Variabel, dan Kontrol Pengujian
- Tabel 3.6 Ringkasan Pemetaan Skenario Pengujian (R01–R35 dan 52 Kelas Gauntlet)
- Tabel 3.7 Konfigurasi Skenario *Stress Test* 4–12 Pemain
- Tabel 3.8 Parameter Evaluasi dan Cara Pengukuran
- Tabel 3.9 Isi Catatan Pengujian dan Artefak Evaluasi

---

# BAB 1 PENDAHULUAN

## 1.1 Latar Belakang

*Game* *co-op* mengharuskan beberapa pemain bekerja dalam *game world* yang sama. *Game state* adalah data yang menggambarkan kondisi permainan, seperti posisi pemain, *item* yang dimiliki, dan *progress* *objective*. Tindakan seorang pemain dapat mengubah *state* yang juga digunakan pemain lain. Ketika satu pemain mengambil *item*, *item* tersebut tidak boleh tetap dapat diambil oleh pemain lain. *Shared objective* merupakan tujuan yang dikerjakan bersama kelompok; perkembangannya perlu terlihat sesuai pada setiap pemain. Karena itu, keberlangsungan permainan bergantung pada kesepakatan mengenai *game state*, bukan hanya pada keberhasilan menghubungkan komputer.

Carnifall merupakan *game* *co-op* yang dikembangkan menggunakan Unreal Engine 5.6 dengan sasaran empat pemain. Permainan mencakup persiapan kelompok, perjalanan antarlevel, penggunaan *item* dan senjata, serta penyelesaian *shared objective*. Pada model *client-host*, *host* menjalankan *server* sekaligus memainkan *game*, sedangkan *client* adalah pemain lain yang terhubung ke *server* tersebut. Konfigurasi ini disebut *listen server*. *Session* menghubungkan kelompok pemain, sedangkan *match* adalah rangkaian permainan yang dapat dilanjutkan melalui *session* baru. Pilihan ini sesuai dengan kebutuhan kelompok kecil tanpa biaya *dedicated server* permanen, tetapi membuat keberadaan *host* menjadi titik kegagalan tunggal (*single point of failure*) bagi kelangsungan *session*.

Dalam model tersebut, *host* menjalankan keputusan *gameplay* yang menjadi acuan *client*. *State* yang menjadi acuan tersebut disebut *authoritative state*. Apabila proses *host* berhenti atau koneksinya terputus, *client* kehilangan hubungan dengan sumber keputusan itu. Salinan *state* yang sebelumnya terlihat pada *client* belum tentu cukup untuk membuat *session* baru melanjutkan permainan. Salinan tersebut dapat tersebar pada objek yang ikut dihancurkan ketika level atau koneksi berakhir. Sebagian data hanya berada pada *host*, sedangkan sebagian lainnya merupakan tampilan lokal yang tidak dapat dipakai sebagai sumber pemulihan.

Masalah kehilangan *host* perlu dibedakan dari masalah koneksi sementara pada satu pemain. Koneksi seorang *client* yang terputus tidak selalu menghentikan permainan bagi anggota lain. Sebaliknya, berhentinya *listen host* memengaruhi seluruh kelompok. Studi *host migration* pada *game* *co-op* oleh Vanhove membahas penggantian *host* dan pemulihan informasi permainan dalam konteks Unity [1]. Penelitian Carnifall berfokus pada kemampuan permainan kembali digunakan setelah kehilangan *host* dalam kondisi yang dibatasi, bukan menjamin permainan bebas dari seluruh gangguan jaringan.

*Replication* mengirim pembaruan *game state* dari *server* ke *client* selama koneksi berjalan. Mekanisme ini tidak otomatis menjadi *backup* yang tetap tersedia setelah *session* lama berakhir. *Checkpoint* adalah salinan *game state* pada titik tertentu yang disimpan sebagai acuan *recovery*. Vaz Salles dan rekan mengevaluasi *checkpoint recovery* untuk mempertahankan *state* *massively multiplayer online games* (*MMOG*) setelah *server* mengalami kegagalan [2]. Penelitian tersebut menjadi pembanding penggunaan *checkpoint*, dengan perbedaan bahwa Carnifall menargetkan kelompok *co-op* kecil dan menggabungkan *local backup* pada proses *client* dengan layanan *recovery backend* ringan untuk menyimpan *checkpoint* dan memilih *host* pengganti secara terkoordinasi.

Ketergantungan pada satu *backup host* dalam *memory* saja memiliki kelemahan mendasar: apabila *backup host* terpilih ikut berhenti sebelum atau saat pemulihan, seluruh *checkpoint* hilang dan pemain yang tersisa berisiko membentuk lebih dari satu *replacement session* secara bersamaan (*split-brain*). Oleh sebab itu, penelitian ini mengembangkan arsitektur *failover* dan *state recovery* berbasis *checkpoint* yang menggunakan *recovery backend* (ASP.NET Core C# dan *Cloud Firestore*) untuk menyimpan *checkpoint* secara persisten, mencatat keanggotaan *match*, serta menerbitkan izin menjadi *host* (*hosting permission*) secara atomik kepada tepat satu pemain yang berhak. Selain mode utama berbasis *backend*, sistem menyediakan jalur *local recovery* terbatas apabila unggahan *checkpoint* pertama *original host* tidak dapat terhubung ke *backend* sejak awal *match*.

*Failover* mengalihkan peran *host* ketika *host* lama tidak tersedia. *State recovery* mengembalikan *game state* dari *checkpoint*; penerapan data tersebut disebut *restoration*. Ketika *host* hilang pada mode *backend*, pemain yang tersisa meminta izin *host* ke *backend*; pemain yang disetujui mengunduh *checkpoint*, membentuk *replacement session*, dan memublikasikan kesiapan *session* melalui *backend* agar pemain lain bergabung ke *recovery Lobby* yang sama sebelum melanjutkan permainan. Pendekatan ini menerima jeda serta *rollback*, yaitu kembalinya *progress* ke *checkpoint* terakhir sehingga perubahan sesudah *checkpoint* dapat hilang. Penelitian tidak menargetkan perpindahan *host* tanpa jeda (*seamless host migration*) atau kelanjutan persis pada *frame* terakhir sebelum kegagalan.

Pemilihan *checkpoint* juga memerlukan pemahaman terhadap sistem *game* yang dipulihkan. *State* dari *objective*, *item* pemain, dan *state* objek penting seperti *Cure* dan *dock* saling bergantung. Mengembalikan salah satu kelompok data tanpa kelompok lain dapat menghasilkan *state* yang tampak masuk akal secara terpisah, tetapi tidak sesuai ketika dimainkan. Misalnya, *objective* dapat menunjukkan suatu tindakan telah dilakukan, sementara objek yang terkait tindakan tersebut kembali berada pada *initial state*.

Oleh sebab itu, pembahasan penelitian tidak hanya mencakup pembuatan *replacement session*. Penelitian juga menguraikan alur permainan, tanggung jawab penyimpanan data, pemilihan data yang dipulihkan, urutan *restoration*, koordinasi izin *host*, serta bagian yang sengaja dibuat ulang. Penguraian tersebut membantu menetapkan apa yang dimaksud dengan *recovery* berhasil. Keberhasilan tidak cukup ditunjukkan oleh munculnya *Lobby* baru; data yang masuk cakupan pemulihan harus kembali sesuai dengan *checkpoint* pada *host* pengganti maupun *client*.

Kontribusi penelitian berupa perancangan, integrasi, implementasi, dan evaluasi mekanisme *failover* dan *state recovery* pada sistem Carnifall. Unreal Engine menyediakan fasilitas *networking* dan *lifecycle* objek, sedangkan *database* transaksional menyediakan atomisitas baca-tulis; peneliti merancang integrasi, kebijakan *checkpoint*, kontrak koordinasi, dan suite pengujiannya untuk Carnifall. Penelitian ini tidak mengklaim menemukan protokol *networking*, *replication*, atau algoritma *consensus* baru. Nilai penerapannya terletak pada penyelesaian masalah kehilangan *host* pada *game* *co-op* yang memiliki data pemain dan *shared objective* yang saling terkait.

Evaluasi direncanakan melalui skenario otomatis berulang dengan kondisi awal dan titik kegagalan yang ditentukan. Catatan hasil memisahkan keberhasilan koordinasi *host* dan koneksi, ketepatan *restoration* pada level *gameplay*, *recovery time* per tahap, dan *network overhead* (baik trafik *game* maupun trafik HTTP *backend*). *Recovery success rate* adalah persentase percobaan *recovery* yang berhasil. *Recovery time* mengukur durasi *recovery* dengan titik awal dan akhir yang ditentukan. *Network overhead* merupakan *traffic* tambahan akibat mekanisme *recovery*. Pendekatan studi kasus rekayasa perangkat lunak menekankan pentingnya konteks dan keterlacakan bukti [3]. Dengan demikian, kesimpulan penelitian dibatasi pada konfigurasi yang benar-benar diuji dan tidak didasarkan pada kesan bahwa permainan terlihat berjalan baik dalam satu percobaan.

## 1.2 Permasalahan

Permasalahan utama adalah hilangnya sumber *authoritative state* ketika *listen host* berhenti, sementara kelompok masih ingin melanjutkan permainan. Masalah ini dijabarkan menjadi lima pertanyaan penelitian berikut:

1. Bagaimana pemain yang tersisa dapat melanjutkan *match* Carnifall setelah *host disconnect*?
2. *Game state* apa saja yang perlu disimpan dalam *checkpoint* agar *progress* pemain dan *match* dapat dipulihkan?
3. Mekanisme apa yang diperlukan untuk memilih *replacement host* ketika beberapa pemain mencoba melakukan *recovery* pada *match* yang sama?
4. Apakah *restoration* pada *replacement session* menghasilkan *game state* yang sesuai dengan *checkpoint* terakhir?
5. Berapa *recovery success rate*, *recovery time*, dan *network overhead* pada skenario yang diuji?

## 1.3 Tujuan

Penelitian bertujuan menghasilkan mekanisme *failover* dan *state recovery* pada *game* *co-op* Carnifall menggunakan Unreal Engine 5. Tujuan penelitian dijabarkan sebagai berikut:

1. Mengembangkan alur *failover* agar pemain dapat membentuk dan bergabung kembali ke *replacement session* setelah *host disconnect*.
2. Menentukan cakupan *game state* yang disimpan dalam *checkpoint* beserta kebijakan penyimpanannya.
3. Menerapkan *host selection* terkoordinasi untuk mengatur upaya *recovery* dari beberapa pemain agar hanya satu *replacement host* sah yang aktif pada satu waktu.
4. Mengimplementasikan *state restoration* pada *replacement session* dan memeriksa kesesuaiannya dengan *checkpoint* pada *host* maupun *client*.
5. Mengukur *recovery success rate*, *recovery time*, dan *network overhead* melalui skenario pengujian otomatis yang dapat diulang.

Tujuan yang diukur adalah keberhasilan pemulihan layanan permainan dan *state* yang ditetapkan dalam cakupan *checkpoint*. Penelitian tidak menetapkan penurunan *ping* atau percepatan *state propagation delay* setiap pembaruan *gameplay* sebagai janji utama. Kondisi jaringan tetap dicatat sebagai variabel pengujian karena dapat memengaruhi lamanya proses pencarian, koordinasi HTTP, koneksi, dan *travel*.

## 1.4 Manfaat

### 1.4.1 Manfaat bagi Developer

Rancangan memberikan pembagian tanggung jawab yang jelas ketika memelihara atau menambah data pemulihan. *Developer* dapat mengetahui sumber data, pemicu pengambilan, penyimpanan *backend* maupun lokal, dan urutan penerapannya kembali. Hal ini mengurangi ketergantungan pada asumsi bahwa seluruh data akan bertahan setelah *world* lama dihancurkan. Kebijakan *reset* juga menjadi eksplisit, sehingga perubahan pada suatu sistem tidak langsung dianggap wajib masuk *checkpoint*.

Suite pengujian otomatis memberikan cara untuk mengulangi kasus kehilangan *host*, klaim bersamaan, kegagalan pemenang di tengah proses, serta memeriksa ketepatan data hasil pemulihan. Ketika terjadi kegagalan, *developer* dapat membedakan kegagalan izin *host*, kegagalan menemukan *session*, kegagalan *restoration*, dan kesalahan *presentation* UI. Pembedaan tersebut membantu menentukan bagian yang perlu diperbaiki tanpa mengubah seluruh sistem *multiplayer* sekaligus.

### 1.4.2 Manfaat bagi Pemain

Pemain memperoleh kesempatan melanjutkan permainan dari *checkpoint* yang tersedia setelah kehilangan *host* (maupun melanjutkan *match* yang belum selesai melalui tombol *Resume* pada kondisi yang didukung). Pemain tetap dapat kehilangan perubahan yang terjadi setelah *checkpoint* terakhir. Batas *rollback* tersebut dijelaskan secara eksplisit agar fitur tidak menjanjikan penyimpanan otomatis untuk setiap tindakan atau *frame*.

### 1.4.3 Manfaat Akademis

Penelitian menyediakan studi rekayasa terapan mengenai integrasi *checkpoint*, *backend* koordinasi *lease* atomik, *local fallback*, dan *state restoration* pada *game* *co-op* berbasis *listen server* Unreal Engine 5. Dokumen menjelaskan hubungan antara model kegagalan, data yang dilindungi, urutan *restoration*, dan hasil evaluasi terukur yang dapat dibandingkan berdasarkan batas sistem dan kondisi pengujiannya.

## 1.5 Batasan Penelitian

Penelitian dibatasi pada cakupan berikut agar perancangan, implementasi, dan evaluasi tetap terukur dan konsisten antara buku TA dan sistem aktual:

1. **Platform dan kapasitas target:** *Game* menggunakan Unreal Engine 5.6 dan model *listen server* dengan target operasional normal maksimal **empat pemain** dalam satu kelompok. Pengujian beban (*stress test*) untuk **8, 10, dan 12 pemain** dilakukan secara terpisah untuk mengetahui batas kapasitas teruji pada mesin pengujian, bukan sebagai janji dukungan resmi jumlah pemain tersebut pada versi rilis.
2. **Mode pemulihan dan ketergantungan jaringan:** Mode utama evaluasi adalah *backend-managed recovery* menggunakan layanan ASP.NET Core C# (`CarnifallRecoveryBackend`) dan *Cloud Firestore* (yang membutuhkan akses *backend*/internet). Sistem juga memiliki jalur *local recovery* terbatas yang aktif apabila unggahan *checkpoint* pertama *original host* gagal terhubung (`ConnectionError`); pada mode lokal ini, pemulihan bergantung pada *backup host* terpilih yang prosesnya tetap hidup. Kehilangan koneksi ke *backend* di tengah *match* yang sudah diterima *backend* tidak otomatis beralih ke mode lokal agar mencegah terbentuknya *host* ganda.
3. **Model kegagalan dan *rollback*:** Kegagalan utama berupa penghentian proses *host* (*process crash*), kegagalan *host* pengganti di tengah fase pemulihan, serta putusnya koneksi *client* (*ConnectionLost*). Pemulihan menggunakan *checkpoint* berbasis kejadian (*gameplay start*, perubahan *current task*, kesiapan pemain baru, dan *logout* pemain). Perubahan sesudah *checkpoint* terakhir (seperti tembakan *ammo*, perpindahan posisi, atau *progress* parsial di dalam *task* yang sama) dapat hilang dan dinilai sebagai *rollback* yang diperbolehkan.
4. **Alur kembali melalui *Lobby*:** *Recovery* dilakukan melalui *replacement session* dan *recovery Lobby* di mana pemain menekan *ready* dan *start* sebelum memasuki *level* tersimpan. *Seamless host migration* tanpa jeda dan arsitektur *dedicated server* tidak menjadi target tugas akhir ini.
5. **Cakupan data dan kebijakan *reset*:** *Checkpoint* mencakup identitas *match*, versi, indeks level, data pemain (*PlayerId*, *Inventory* dengan *SlotID*, *Equipment*, *ActiveSlot*, *SavedAmmo*, posisi/rotasi, *AccumulatedStats*, dan *PlayerCustomFaceIndex*), *Objective* (definisi, indeks *task*, status, *condition progress*), serta *Cure* dan *dock* (status, *transform*, *health*, pembawa, nama *dock*, dan sisa *timer*). *Health* pemain, *life state* (*Alive*/*Downed*/*Dead*), *spectating*, *enemy*/*crowd*, *world item* di tanah, efek sementara (*VFX*/*SFX*), serta *projectile* aktif tidak disimpan dan sengaja dimulai ulang (*reset*) sesuai kebijakan sistem.
6. **Identitas pemain dan *Restart/Resume*:** Mekanisme pencarian *match* belum selesai (`GET /players/{playerId}/unfinished-match`) dan prompt *Resume* / *Not Now* bergantung pada identitas pemain yang stabil lintas peluncuran aplikasi (seperti akun *Steam*). Pada pengujian utama menggunakan *Online Subsystem Null* dan *LAN*, identitas lokal tidak dijamin tetap sama setelah proses ditutup dan dibuka ulang; oleh karena itu, pengujian otomatis *startup resume* pada Null/LAN menandai secara eksplisit penggunaan identitas sintetis, sedangkan pembuktian lintas-restart akun nyata memerlukan pengujian pada Steam.
7. **Kebijakan peserta, *late join*, dan pemain yang keluar:** *Backend* menyimpan `participantIds` terpisah dari daftar pemain pada *checkpoint* terbaru, serta mencatat `departedPlayerIds` bagi pemain yang menekan *Leave* secara sengaja. Pemain yang sengaja keluar ditolak (HTTP 403) dari klaim maupun unduhan *checkpoint*, sedangkan pemain yang *crash* tetap tercatat sebagai anggota *match*—namun jika *checkpoint* baru dibuat saat pemain tersebut absen, data *inventory*/*stats* lama mereka tidak lagi berada pada *checkpoint* terbaru tersebut. Aturan *start* *recovery Lobby* mengikuti peserta yang berhasil masuk dan menekan *ready* tanpa menunggu tanpa batas bagi pemain yang tidak kembali.
8. **Model kepercayaan (*trusted player ID*):** *Prototype* *backend* memeriksa keanggotaan (`participantIds`), daftar keluar sengaja (`departedPlayerIds`), serta kredensial koordinasi (`hostToken`, `hostAttempt`, *lease*), tetapi **mempercayai `playerId` yang dikirim *client***. Sistem tidak memverifikasi kepemilikan akun Steam melalui Steam Web API *ticket* dan tidak diklaim tahan terhadap manipulasi *memory*, modifikasi *save*, atau penyerang pada jaringan publik.
9. **Batas generalisasi evaluasi:** Hasil evaluasi otomatis utama berlaku pada *Development build*, perangkat keras uji, konfigurasi Null/LAN (dan pengujian Steam tambahan bila dilakukan), profil *latency*/*packet loss*, serta jumlah pemain yang benar-benar diuji.

## 1.6 Sistematika Penulisan

Buku tugas akhir ini disusun dalam lima bab dengan urutan sebagai berikut:

- **Bab 1 Pendahuluan:** Menguraikan latar belakang masalah kehilangan *listen host* pada Carnifall, rumusan permasalahan, tujuan, manfaat bagi *developer*, pemain, dan akademis, batasan penelitian yang selaras dengan implementasi akhir, serta sistematika penulisan.
- **Bab 2 Kajian Pustaka:** Membahas penelitian terdahulu terkait *checkpoint recovery*, *state persistency*, *host migration*, dan pengujian *multiplayer*, dilanjutkan landasan teori mengenai model *listen server*, *replication* versus *backup* dan *persistent checkpoint*, *lifetime* data, arsitektur *backend* HTTP/JSON/database transaksional, mekanisme *lease*, *failover*, kesiapan *restoration*, serta metodologi pengujian otomatis Gauntlet dan pengukuran *bandwidth*.
- **Bab 3 Metodologi dan Rancangan Sistem:** Menjelaskan tahapan pengembangan ADDIE, alur permainan Carnifall, arsitektur menyeluruh Unreal–Backend–Firestore beserta *local backup*, pembagian pemilik data, cakupan *checkpoint* dan kebijakan *reset*, alur *capture* dan *versioning*, koordinasi *host selection* dan siklus hidup *match*, urutan *restoration*, serta rancangan lingkungan, 35 skenario konseptual (dipetakan ke 52 kelas Gauntlet termasuk *stress test* 8–12 pemain), parameter evaluasi, dan validitas pengujian.
- **Bab 4 Hasil dan Pembahasan:** Menyajikan realisasi implementasi, hasil pengujian fungsional dan pemulihan data per skenario, analisis metrik *recovery success rate*, *reconnection*, *restoration accuracy*/*mismatch*, *recovery time* per tahap, *network overhead*, perbandingan *recovery on/off*, hasil *stress test* 4–12 pemain, serta catatan kegagalan, perbaikan, dan batasan hasil.
- **Bab 5 Kesimpulan dan Saran:** Merangkum jawaban atas kelima pertanyaan penelitian berdasarkan bukti empiris pada Bab 4, memisahkan temuan teruji dari keterbatasan sistem, serta memberikan saran pengembangan lanjutan.

---

# BAB 2 KAJIAN PUSTAKA

## 2.1 Penelitian yang Berkaitan

Literatur utama dipilih berdasarkan keterkaitannya dengan kehilangan layanan *game*, penyimpanan *state*, penggantian *host*, koordinasi persisten, dan pengujian *multiplayer*. Penelitian *MMOG* digunakan untuk membandingkan prinsip pengelolaan *state* dan *recovery*, bukan untuk menyamakan kebutuhan ribuan pemain dengan *co-op* empat pemain. Studi *co-op* dan pengalaman industri melengkapi pembanding tersebut. Sumber metode digunakan untuk mengatur pengembangan serta pelaporan evaluasi, sedangkan dokumentasi resmi *engine* dan layanan *database* menjelaskan fasilitas teknis yang digunakan.

### 2.1.1 *Checkpoint Recovery* pada Game *Multiplayer*

Vaz Salles dan rekan mengevaluasi teknik *checkpoint recovery* pada *workload* *massively multiplayer online games* (*paper ilmiah*) [2]. Evaluasi menggunakan simulasi dengan perubahan *state* sintetis serta *trace* (rekaman aktivitas sistem) dari *prototype* *game server*. Penelitian tersebut memperhatikan biaya pembuatan *checkpoint* dan waktu *recovery* setelah *crash*. Relevansinya adalah perlindungan kemajuan perlu dievaluasi bersama biaya pembuatannya. Perbedaannya, penelitian tersebut berfokus pada penyimpanan *state* *MMO*, bukan pembuatan ulang *session* *listen server* milik pemain.

Cao dan rekan mengembangkan algoritma *checkpoint recovery* untuk *frequently consistent applications*, dengan *MMO* sebagai salah satu contoh utama (*paper ilmiah*) [4]. Pendekatannya memanfaatkan titik konsistensi yang berulang dan tambahan *memory* untuk mengurangi *overhead* serta lonjakan *latency* (jeda komunikasi) akibat *checkpoint*. Penelitian ini tidak menerapkan algoritma mereka, namun menggunakan pembanding tersebut sebagai dasar bahwa waktu pengambilan *checkpoint* dan biaya penyalinan data perlu dipilih sesuai kebutuhan *game*, bukan dilakukan setiap *tick* tanpa mempertimbangkan beban *runtime*.

Zhang, Kemme, dan Denault membandingkan strategi *persistence* perubahan dunia *MMOG* (*paper ilmiah*) [5]. Mereka membedakan kebutuhan penanganan kejadian kritis dengan perubahan yang dapat memakai pendekatan perkiraan, seperti *movement*. Relevansinya adalah tidak semua data permainan memerlukan kebijakan penyimpanan yang sama. Penelitian ini menggunakan pembedaan kebutuhan data sebagai dasar menetapkan cakupan *checkpoint* kritis (seperti *inventory*, *Objective*, dan *Cure*) versus data yang sengaja dimulai ulang (*enemy* dan efek sesaat).

Ketiga penelitian tersebut berhubungan langsung dengan pemulihan *state* *game*. Namun, adanya penelitian *recovery* untuk *MMO* tidak membuktikan bahwa perpindahan *session* pada *co-op* sudah terselesaikan. Rancangan *co-op* masih harus menjawab siapa yang berhak menjadi *host* pengganti, di mana *checkpoint* disimpan agar tidak ikut hilang, bagaimana pemain menemukan layanan pengganti, serta kapan *state* dapat diterapkan pada *world* yang baru dimuat.

### 2.1.2 *State Persistency* dan Salinan Data pada *Peer*

Gilmore dan Engelbrecht menyurvei *state persistency* pada *P2P MMOG* (*paper ilmiah*) [6]. *P2P* (*peer-to-peer*) menghubungkan komputer peserta (*peer*) untuk berbagi data atau tanggung jawab layanan. Teknik penyimpanan dikelompokkan menurut pihak penyimpan dan cara distribusi data, mencakup *super peer*, *overlay*, *hybrid*, dan *distance-based storage*, dengan mempertimbangkan *reliability*, *responsiveness*, *scalability*, *fairness*, serta *security*. Relevansinya adalah lokasi dan ketersediaan salinan *state* merupakan keputusan arsitektur tersendiri: salinan yang dapat dibaca selama permainan belum tentu memiliki *lifetime* dan keandalan yang diperlukan untuk *recovery*.

Engelbrecht dan Gilmore memperkenalkan Pithos untuk *distributed storage* pada *massive multi-user virtual environments* (*paper ilmiah*) [7]. Penelitian ini membahas kebutuhan penyimpanan *state* pada jaringan *P2P* serta keseimbangan antara *reliability* dan *responsiveness*. Pithos digunakan sebagai pembanding bahwa keberlangsungan *state* membutuhkan rancangan penyimpanan khusus, bukan hanya distribusi perubahan *gameplay*. Carnifall tidak menggunakan jaringan *storage* Pithos, melainkan menggabungkan salinan lokal pada *backup host* dengan penyimpanan persisten terpusat (*Cloud Firestore*) melalui *recovery backend*.

Dalam kelompok kecil, menyimpan *backup* hanya pada satu *peer* memang sederhana, tetapi memiliki konsekuensi serius: hilangnya *peer* tersebut menghilangkan satu-satunya salinan yang diperlukan. Penambahan *recovery backend* dan *database* persisten mengatasi kerentanan satu *peer* tersebut, sambil tetap mempertahankan jalur *local backup* untuk kondisi saat *backend* tidak dapat dijangkau sejak awal *match*.

### 2.1.3 Penggantian Pengelola *State* ketika *Peer* Gagal

Knutsson dan rekan mengembangkan SimMud pada jaringan *P2P* (*paper ilmiah*) [8]. *Shared state* dikelola melalui *coordinator* dan *primary-backup replication* untuk menghadapi *node failure*. Karya tersebut menunjukkan bahwa *routing* yang tahan gangguan belum cukup; *game state* juga perlu memiliki *replica* dan aturan pemindahan pengelola. Penelitian ini mengambil persoalan ketersediaan *backup* sebagai pembanding, bukan menerapkan *overlay* atau *coordinator per-region* SimMud.

Hu, Chang, dan Jiang memperkenalkan *Voronoi State Management* (*VSM*) untuk *P2P MMOG* (*paper ilmiah*) [9]. Bagian *fault tolerance* memakai *backup arbitrator* dan *backup aggregator* yang menyimpan salinan *game objects* serta mengambil alih ketika pengelola sebelumnya gagal. Relevansinya adalah calon pengganti harus memiliki akses terhadap *state* yang diperlukan sebelum pengambilalihan. Perbedaannya, Carnifall mempertahankan satu *listen host* *authoritative* untuk satu *session* *co-op*, dan menggunakan transaksi *backend* untuk memilih *host* pengganti secara eksklusif.

### 2.1.4 Konsistensi dan Pilihan Arsitektur Game

Yahyavi dan Kemme menyurvei arsitektur *P2P* untuk *MMOG*, termasuk pengelolaan *state*, *persistence*, dan *cheating* (*paper ilmiah*) [10]. Kajian ini menempatkan model *client-host* dalam spektrum arsitektur *multiplayer*. Cakupan empat pemain tidak memerlukan klaim *scalability* *MMOG*; kebutuhan utamanya adalah mempertahankan kemajuan kelompok ketika *host* hilang.

Bertolotti dan rekan memperkenalkan Netskip, yang menggabungkan karakteristik *client-server* dan *P2P* serta memakai *conflict-free replicated data types* (*CRDT*) (*paper ilmiah*) [11]. Karya tersebut membahas *disconnection*, *reconnection*, *temporary network partition*, dan *eventual consistency*. Penelitian Carnifall tidak menggunakan *CRDT* atau penggabungan *state* dari banyak *authority* sekaligus, melainkan memilih *checkpoint* dengan satu *authority* pengganti dan *rollback* yang dibatasi.

Glinka dan rekan membahas pengembangan *multiserver online games* melalui *zoning*, *instancing*, dan *replication* dalam *Real-Time Framework* (*paper ilmiah*) [12]. Infrastruktur *multiserver* tersebut berbeda dari komputer pemain yang menjadi *listen host*, dan digunakan sebagai pembanding pembagian tanggung jawab layanan.

### 2.1.5 *Host Migration* pada *Co-op* dan Praktik Industri

Vanhove membahas kelayakan *host migration* pada *game* *co-op* berbasis Unity (*tugas akhir sarjana*) [1]. Studi tersebut meninjau strategi dan mengevaluasi informasi yang disinkronkan setelah *host migration*. Kedekatan konteks *co-op* menjadikannya pembanding langsung, namun karya tersebut merupakan tugas akhir pada *engine* berbeda sehingga implementasi dan hasilnya tidak otomatis berlaku pada Unreal Engine.

Buras membahas pengalaman *networking* *Six Days in Fallujah* dalam presentasi *Live Service Game Summit 2024* (*artikel/presentasi industri*) [13]. Pembahasan *host migration* menyoroti bahwa kemampuan dasar pengambilalihan *host* belum cukup apabila fitur *gameplay* belum mendukung pemulihan *state*-nya. Sumber ini relevan sebagai pengingat bahwa evaluasi harus memeriksa kesesuaian sistem *gameplay* (bukan sekadar terbukanya koneksi baru), tanpa memakai klaim biaya presentasi tersebut sebagai ukuran proyek ini.

*Sample* *Disconnect & Reconnect* pada Photon Fusion 2 memperlihatkan pembedaan *client reconnect* dengan *host migration* (*dokumentasi teknis resmi*) [14]. Penggantian *player host* memerlukan *snapshot* dan pembentukan kembali objek dari *state* yang tersedia. Dokumentasi ini dipakai sebagai pembanding alur teknis, bukan *library* yang digunakan Carnifall.

### 2.1.6 Kepercayaan terhadap Pemain yang Menjadi *Host*

Norden dan Guo membahas *resilient P2P gaming* melalui penanganan *coordinator* yang dapat dikompromikan (*paper ilmiah*) [15]. Persoalan tersebut berbeda dari *crash* atau *disconnect* biasa. Relevansinya adalah pemain yang mengambil alih layanan juga menguasai proses yang menyimpan dan mengubah *state*. Penelitian ini tidak mengimplementasikan mekanisme keamanan ACORN dari karya tersebut, melainkan memakainya untuk membatasi klaim: keberadaan *recovery* dan *trusted player ID* pada *backend* tidak sama dengan perlindungan terhadap *cheating* atau pemalsuan identitas akun.

### 2.1.7 Pengujian Game *Multiplayer*

Merrill menjelaskan *automated testing* *League of Legends* melalui *Build Verification System* yang memisahkan pengaturan *client*/*server* dari logika skenario dan pemeriksaan *game state* (*artikel teknis industri*) [16]. Prinsip yang relevan adalah *automation* tetap memerlukan *test oracle* yang sengaja dirancang untuk memeriksa kebenaran *gameplay*.

Runeson dan Höst memberikan pedoman studi kasus rekayasa perangkat lunak (*paper ilmiah*) [3]. Sumber ini dipakai khusus untuk rancangan pengumpulan bukti, pelaporan konteks lingkungan, ancaman validitas, dan pembatasan kesimpulan.

*Tabel 2.1 Literatur Utama, Jenis Sumber, dan Hubungannya dengan Penelitian.*

| Fokus | Literatur | Jenis Sumber | Metode / Mekanisme Pembanding | Batas & Relevansi terhadap Carnifall |
| --- | --- | --- | --- | --- |
| *Checkpoint game* | Vaz Salles dkk. [2], Cao dkk. [4], Zhang dkk. [5] | Paper ilmiah | *Checkpoint* periodik/konsisten & pembedaan persistensi pada MMO. | Mendasari pemilihan data kritis & evaluasi biaya *checkpoint*; bukan alur *listen server co-op*. |
| *State persistency* | Gilmore & Engelbrecht [6], Engelbrecht & Gilmore (Pithos) [7] | Paper ilmiah | Survei penyimpanan *peer* & *distributed storage* MMVE. | Menunjukkan risiko salinan tunggal pada *peer*; memotivasi penggunaan *backend* persisten + *local fallback*. |
| *Peer failure* | Knutsson dkk. (SimMud) [8], Hu dkk. (VSM) [9] | Paper ilmiah | *Primary-backup replication* & *backup arbitrator* pada P2P. | Pembanding pemindahan pengelola *state*; Carnifall memakai satu *host authoritative* dengan koordinasi *lease*. |
| Konsistensi arsitektur | Yahyavi & Kemme [10], Bertolotti dkk. (Netskip) [11], Glinka dkk. [12] | Paper ilmiah | Survei P2P, CRDT/*eventual consistency*, dan *multiserver*. | Pembanding spektrum arsitektur; Carnifall memilih *checkpoint* + *rollback* dengan satu *authority* baru. |
| *Co-op* & *host migration* | Vanhove [1], Buras [13], Photon Fusion 2 [14] | Tugas akhir, presentasi industri, dokumentasi resmi | Evaluasi *host migration* Unity, praktik *Six Days in Fallujah*, dan *snapshot* Photon. | Pembanding langsung *co-op*; berbeda *engine* dan layanan *cloud*, menegaskan perlunya integrasi *gameplay*. |
| Keamanan & kepercayaan | Norden & Guo [15] | Paper ilmiah | Penanganan *coordinator* terkompromi (ACORN). | Membedakan *crash recovery* dari anti-*cheat*; membatasi klaim keamanan *prototype trusted player ID*. |
| Pengujian *multiplayer* | Merrill [16], Epic Games Gauntlet [17] | Artikel industri & dokumentasi resmi | *Build Verification System* & orkestrasi proses Gauntlet. | Mendasari pemisahan *runner* C# Gauntlet, *fault relay*, *test controller* C++, dan *test oracle*. |
| Metode & evaluasi | Branch [18], Runeson & Höst [3] | Buku teks & paper ilmiah | Model ADDIE & pedoman studi kasus rekayasa perangkat lunak. | Mengatur tahapan pengembangan serta keterlacakan bukti dan validitas eksperimen. |
| *Networking*, *backend*, & DB | Epic Games [19], [20]; Google Cloud Firestore [21]; RFC 9110 [22] | Dokumentasi resmi & standar teknis | *Listen server replication*, *Networking Insights*, transaksi atomik Firestore, semantik HTTP/idempotensi. | Menjadi landasan teknis langsung bagi implementasi Unreal Engine 5.6 dan `CarnifallRecoveryBackend`. |

## 2.2 Model *Client-Host* pada Game *Co-op*

Pada model *client-host*, satu komputer pemain menjalankan *server* sekaligus pemain lokal. *Client* lain terhubung ke *server* tersebut. Unreal Engine menyebut konfigurasi ini *listen server*, berbeda dari *dedicated server* yang tidak memiliki pemain lokal. *Server* menjadi sumber *authoritative state* dan mengirimkan perubahan yang diperlukan *client* [19]. Konfigurasi tersebut sesuai untuk kelompok kecil, tetapi keberlangsungan layanan bergantung pada aplikasi dan koneksi *host*.

Apabila satu *client* keluar, *server* masih dapat melayani anggota lain. Apabila *host* keluar atau prosesnya berhenti, sumber layanan kelompok tidak lagi tersedia. Perbedaan dampak ini menentukan sasaran *failover*: sistem tidak hanya memerlukan pengganti peserta yang keluar, tetapi juga pengganti pihak yang menjalankan keputusan *gameplay* beserta akses terhadap *checkpoint* terakhir.

*Gambar 2.1. Model client-host dan titik kegagalan host.*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryTextColor': '#111111', 'primaryBorderColor': '#555555', 'lineColor': '#555555', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'mainBkg': '#ffffff', 'nodeBorder': '#555555', 'clusterBkg': '#ffffff', 'clusterBorder': '#777777', 'edgeLabelBackground': '#ffffff', 'fontFamily': 'Arial, sans-serif'}}}%%
flowchart TD
    H["Listen Host (Server + Pemain 1)<br/>Sumber Authoritative State"]
    C2["Client 2 (Pemain 2)"]
    C3["Client 3 (Pemain 3)"]
    C4["Client 4 (Pemain 4)"]
    F["Host berhenti / disconnect<br/>Layanan dan authoritative state hilang"]

    H <-->|"Replication & RPC"| C2
    H <-->|"Replication & RPC"| C3
    H <-->|"Replication & RPC"| C4
    H -.->|"Titik kegagalan tunggal"| F
```

## 2.3 *Authority*, *Replication*, *In-Memory Backup*, dan *Persistent Checkpoint*

*Client* dapat mengirim permintaan tindakan, sedangkan *server* menentukan hasil yang sah. *Replication* menyampaikan pembaruan *state* selama koneksi berlangsung, sedangkan *Remote Procedure Call* (*RPC*) mengirim pemanggilan fungsi antar-*instance* sesuai aturan kepemilikan Unreal Engine [19]. Dalam perancangan *recovery*, tiga mekanisme penyimpanan data perlu dibedakan secara tegas:

1. **Pembaruan permainan aktif (*live replication*):** Menyampaikan *state* terbaru ke objek di dalam *World* yang sedang berjalan agar permainan dapat dirender dan dimainkan. Data ini ikut berakhir saat *World* atau koneksi *session* dihancurkan.
2. **Salinan cadangan dalam memori (*in-memory backup*):** Salinan *checkpoint* yang disimpan pada *GameInstance subsystem* milik *host* maupun *backup host*. Data ini bertahan melewati pergantian *level* (*world transition*), tetapi hilang seluruhnya apabila proses aplikasi (*executable*) ditutup.
3. **Simpanan persisten (*persistent checkpoint*):** Salinan *checkpoint* yang dikirim ke layanan *backend* dan ditulis ke *database* eksternal (*Cloud Firestore*). Data ini tetap tersedia meskipun seluruh proses *game* berhenti, sehingga dapat diunduh oleh *survivor* mana pun yang memperoleh izin *host* (maupun saat pemain membuka ulang aplikasi pada mode *Resume*).

Keberhasilan *replication* sebelum kegagalan belum membuktikan keberhasilan *recovery*. Nilai dapat terlihat benar pada *client*, tetapi berada dalam objek *World* yang dihancurkan saat putus koneksi. Evaluasi perlu membedakan ketersediaan data aktif, ketersediaan *checkpoint*, konektivitas ulang, dan hasil penerapannya kembali.

*Gambar 2.2. Perbandingan live replication, in-memory backup, dan persistent checkpoint.*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryTextColor': '#111111', 'primaryBorderColor': '#555555', 'lineColor': '#555555', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'mainBkg': '#ffffff', 'nodeBorder': '#555555', 'clusterBkg': '#ffffff', 'clusterBorder': '#777777', 'edgeLabelBackground': '#ffffff', 'fontFamily': 'Arial, sans-serif'}}}%%
flowchart LR
    S["Authoritative State<br/>(Listen Host)"] -->|"Selama koneksi aktif"| R["Live Replication<br/>Objek World Client<br/>(hilang saat disconnect)"]
    S -->|"Client RPC Backup"| M["In-Memory Backup<br/>GameInstance Backup Host<br/>(hilang saat proses tutup)"]
    S -->|"HTTP PUT /checkpoint"| P["Persistent Checkpoint<br/>C# Backend & Firestore<br/>(bertahan lintas proses)"]
```

## 2.4 *Ownership* dan *Lifetime* Data

*Data ownership* menjelaskan pihak yang bertanggung jawab menetapkan dan menyimpan suatu data. *Lifetime* adalah rentang waktu data atau objek tetap tersedia, misalnya selama satu *level*, selama satu proses aplikasi berjalan, selama layanan *backend* aktif, atau selama dokumen belum dihapus/kedaluwarsa di *database*. Pembahasannya mencakup siapa yang berhak mengubah nilai, siapa yang menyimpan nilai aktif, dan berapa lama nilai diperlukan.

Data *match-wide* dipakai bersama kelompok, data *per-player* mengikuti *player identity*, data *per-pawn* mengikuti avatar, dan data *presentation* digunakan untuk tampilan lokal. Referensi *actor* lama juga berbeda dari identitas yang dapat dicocokkan kembali. Setelah *World* dimuat ulang, objek tujuannya merupakan *instance* baru, sehingga *recovery* memerlukan penanda yang dapat dibangun ulang (seperti `PlayerId`, `SlotID`, *soft object path* aset, serta nama *actor* dan *component* *dock*).

*Gambar 2.3. Perbandingan lifetime data pada World, GameInstance, backend, dan database.*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryTextColor': '#111111', 'primaryBorderColor': '#555555', 'lineColor': '#555555', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'mainBkg': '#ffffff', 'nodeBorder': '#555555', 'clusterBkg': '#ffffff', 'clusterBorder': '#777777', 'edgeLabelBackground': '#ffffff', 'fontFamily': 'Arial, sans-serif'}}}%%
flowchart TD
    D["Data Permainan & Recovery"] --> W["Level / World Unreal<br/>(Pawn, Inventory, Cure, Objective)"]
    D --> G["GameInstance / Subsystem<br/>(Cache Checkpoint & HostPermission)"]
    D --> B["Proses C# Backend<br/>(Memori HTTP & Worker Cleanup)"]
    D --> F["Database Cloud Firestore<br/>(Dokumen recovery_matches)"]

    W --> W1["Berakhir saat ganti level / disconnect"]
    G --> G1["Bertahan lintas level; hilang saat exe tutup"]
    B --> B1["Stateless per request; berhenti saat service mati"]
    F --> F1["Persisten lintas restart hingga delete / expiry 24 jam"]
```

## 2.5 *Checkpoint* dan Kebijakan *Rollback*

*Checkpoint* merupakan *state* pada titik tertentu yang dipilih sebagai dasar pemulihan. Cakupannya tidak harus berupa seluruh detail *runtime*. Pemilihan data dan *trigger* harus mengikuti kebutuhan permainan. Sebuah rancangan dapat memulihkan kemajuan kelompok sambil membuat ulang objek yang tidak dilindungi, asalkan kebijakan tersebut dinyatakan secara jelas.

*Rollback* berarti kembali ke *checkpoint*, bukan mengulang seluruh kejadian hingga saat kegagalan. Jika suatu *resource* (seperti *ammo*) digunakan setelah *checkpoint*, nilai hasil *recovery* kembali ke jumlah pada *checkpoint*. Hal itu bukan *mismatch* (kesalahan pemulihan), melainkan *rollback* yang diperbolehkan. Hasil harus selalu dibandingkan dengan acuan *checkpoint* serta aturan *reset*, bukan dengan ingatan mengenai *frame* terakhir sebelum *host* berhenti.

### 2.5.1 Konsistensi *Checkpoint*

Data yang saling bergantung perlu menggambarkan satu titik *checkpoint* yang konsisten. Secara konseptual, *shared objective* dapat bergantung pada objek *Cure* yang sedang dibawa pemain atau terpasang di *dock* dengan *timer* berjalan. Menyimpan pembawa dan *state* objek dari waktu berbeda berpotensi menghasilkan kontradiksi. Karena itu, pengambilan *checkpoint* memvalidasi seluruh komponen wajib sebelum mengganti salinan aktif, dan pengujian memeriksa relasi antarkelompok data secara bersamaan.

*Gambar 2.4. Hubungan data yang konsisten dalam satu checkpoint dan kebijakan rollback.*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryTextColor': '#111111', 'primaryBorderColor': '#555555', 'lineColor': '#555555', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'mainBkg': '#ffffff', 'nodeBorder': '#555555', 'clusterBkg': '#ffffff', 'clusterBorder': '#777777', 'edgeLabelBackground': '#ffffff', 'fontFamily': 'Arial, sans-serif'}}}%%
flowchart LR
    T["Titik Capture Checkpoint"] --> P["Data Pemain<br/>(Inventory, Equipment, Ammo, Posisi, Face, Stats)"]
    T --> O["Objective<br/>(Task, Status, Progress)"]
    T --> C["Cure & Dock<br/>(State, Health, Carrier, Sisa Timer)"]
    P --> V["Satu Snapshot Konsisten<br/>(MatchId + CheckpointVersion)"]
    O --> V
    C --> V
    V --> R["Aksi setelah capture<br/>dapat hilang sebagai rollback sah"]
```

### 2.5.2 *Memory* dan *Persistent Storage*

*Backup* dalam *memory* bertahan selama aplikasi tetap berjalan meskipun *World* berubah, tetapi hilang ketika proses ditutup. *Persistent storage* pada *database* mempertahankan data setelah aplikasi ditutup, sehingga memungkinkan pemulihan meskipun *backup host* terpilih ikut berhenti, maupun saat seluruh pemain membuka ulang aplikasi (*Resume*) dengan identitas yang stabil. Namun penyimpanan persisten memerlukan aturan masa berlaku (*expiry*), penghapusan saat *match* berakhir, dan penanganan kegagalan jaringan saat *backend* tidak terjangkau.

## 2.6 Arsitektur *Backend* Koordinasi, Identitas, Transaksi Atomik, dan Mekanisme *Lease*

Untuk memahami rancangan sistem pada Bab 3, beberapa konsep dasar komunikasi *backend* dan koordinasi terdistribusi didefinisikan terlebih dahulu:

- ***Backend*, *HTTP Request*, *API Endpoint*, dan *JSON*:** *Backend* adalah layanan perangkat lunak di luar proses *game* (dalam penelitian ini dibangun dengan ASP.NET Core C#) yang menerima permintaan melalui protokol *HTTP* (*Hypertext Transfer Protocol*) [22]. Setiap operasi dilayani pada alamat *API endpoint* tertentu menggunakan metode standar seperti `GET` (membaca data), `PUT` (menyimpan/memperbarui *checkpoint*), `POST` (aksi koordinasi izin *host* atau mencatat keluar sengaja), dan `DELETE` (menghapus *match* selesai). Muatan data dikirim dalam format teks terstruktur *JSON* (*JavaScript Object Notation*).
- **Database Transaksional (*Cloud Firestore*):** *Cloud Firestore* adalah *database* dokumen NoSQL yang mendukung transaksi atomik (*atomic transactions*) [21]. Dalam satu transaksi, pembacaan dokumen dan penulisan perubahannya dieksekusi sebagai satu kesatuan terisolasi; apabila dua pemain meminta izin menjadi *host* pada waktu bersamaan (*concurrent claims*), *database* menserialisasi transaksi sehingga tepat satu permintaan yang disetujui (*granted = true*), sedangkan permintaan lainnya membaca *host* pemenang yang baru dan ditolak (*granted = false*).
- ***Idempotency* dan Kontrol Versi:** Dalam jaringan yang dapat mengulang pengiriman permintaan (*retry*), pengiriman ulang *checkpoint* dengan `CheckpointVersion` yang sama tidak boleh menciptakan rekaman *match* ganda atau merusak data; *backend* mengembalikan status `already_saved` secara idempoten [22], sedangkan versi lebih lama dari versi tersimpan ditolak (HTTP 409).

Agar setiap komponen memiliki batas tanggung jawab yang tidak tertukar, sistem mendefinisikan enam pengenal utama pada Tabel 2.2.

*Tabel 2.2 Pengenal (Identifiers) pada Sistem Recovery Carnifall.*

| Pengenal (*ID*) | Sumber / Pembentuk | Apa yang Diidentifikasi & Perannya |
| --- | --- | --- |
| `MatchId` | GUID dibuat *original host* saat *capture* pertama | Rangkaian satu permainan (*match*) lintas *session* dan lintas level; menjadi kunci dokumen di Firestore (`recovery_matches/{matchId}`). |
| `SessionId` | Online Subsystem (Null/Steam) saat *CreateSession* | Satu layanan *listen server* tertentu; berubah setiap kali *replacement session* dibuat, dipublikasikan melalui *backend* setelah *Lobby* siap. |
| `PlayerId` | Serialisasi `FUniqueNetIdRepl` (Steam ID / Null ID) | Identitas unik tiap pemain untuk mencocokkan data *inventory*/*stats*, keanggotaan `participantIds`, dan daftar `departedPlayerIds`. |
| `CheckpointVersion` | Bilangan bulat menaik (`1, 2, 3, ...`) per *capture* | Urutan kronologis *checkpoint* dalam satu *match*; menolak unggahan lama dan mencegah duplikasi *retry*. |
| `HostToken` | GUID acak per proses *game* saat mengklaim/mengunggah | Kredensial koordinasi milik proses *host* aktif agar proses lain tidak dapat menulis atau memperpanjang izin atas namanya. |
| `HostAttempt` | GUID baru setiap kali izin *host* diberikan (*claim*) | Satu periode kepemimpinan *host* tertentu; mencegah pelepasan (*release*) atau penulisan terlambat dari percobaan lama mengganggu *host* baru. |

Selanjutnya, sistem memisahkan secara ketat dua jenis batas waktu (*timer*) yang berbeda fungsi:

1. **Masa berlaku izin *host* (*hosting permission lease*):** Berdurasi **30 detik** sejak izin diberikan atau diperpanjang. *Host* aktif memperpanjangnya secara berkala setiap **5 detik** (*renewal/heartbeat*). Jika *host* berhenti, *lease* akan kedaluwarsa setelah maksimal 30 detik; setelah itu terdapat jendela prioritas **4 detik** (*preferred backup grace period*) agar *preferred backup* diberi kesempatan pertama mengklaim izin sebelum *survivor* lain dapat mengambil alih. Izin *host* selalu diperoleh **lebih dahulu** sebelum *replacement session* dibuat dan sebelum `SessionId` dipublikasikan ke *backend* (*session readiness*).
2. **Masa simpan *match* (*24-hour inactivity expiry*):** Field `expiresAt` menetapkan batas penghapusan dokumen *match* **24 jam setelah aktivitas sah terakhir** (penyimpanan *checkpoint* baru atau klaim/perpanjangan izin *host* yang berhasil). Permintaan yang ditolak, duplikat versi lama, maupun *release* tidak memperpanjang masa 24 jam ini. Mekanisme ini memastikan *match* yang aktif tidak terhapus dini, sementara *match* terbengkalai dibersihkan otomatis oleh *background worker* tanpa memerlukan fitur berbayar *Firestore TTL*.

*Gambar 2.5. Urutan izin host (hosting permission), lease, grace period, dan publikasi session.*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryTextColor': '#111111', 'primaryBorderColor': '#555555', 'lineColor': '#555555', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'mainBkg': '#ffffff', 'nodeBorder': '#555555', 'clusterBkg': '#ffffff', 'clusterBorder': '#777777', 'edgeLabelBackground': '#ffffff', 'fontFamily': 'Arial, sans-serif'}}}%%
flowchart TD
    A["Host lama berhenti<br/>Lease lama (30 dtk) tidak lagi diperpanjang"] --> B["Lease lama kedaluwarsa"]
    B --> C{"Dalam Grace Period<br/>4 detik?"}
    C -->|"Ya: hanya Preferred Backup"| D["Transaksi Atomik Firestore<br/>POST /host/claim"]
    C -->|"Lewat 4 detik: survivor mana pun"| D
    D -->|"Tepat 1 pemenang<br/>(HostAttempt baru)"| E["Unduh Checkpoint<br/>GET /checkpoint"]
    D -->|"Pemain lain (granted=false)"| W["Menunggu SessionId<br/>dipublikasikan"]
    E --> F["Buat Replacement Session<br/>& muat L_Lobby"]
    F --> G["Publikasikan SessionId<br/>POST /host/renew (tiap 5 dtk)"]
    G --> W
    W --> H["Find & Join SessionId sah"]
```

## 2.7 *Failover*, *Reconnection*, dan *State Recovery*

*Failover* mengganti penyedia layanan yang tidak tersedia. *Reconnection* menghubungkan peserta kembali ke layanan yang dapat digunakan. *State recovery* menerapkan data yang dilindungi. Ketiganya membentuk alur pemulihan, tetapi memiliki hasil antara yang berbeda: *hosting permission* diperoleh belum berarti *session* terbuat, *session* ditemukan belum berarti koneksi berhasil, dan masuk *Lobby* belum berarti *state* *gameplay* sudah dipulihkan dengan benar.

*Host migration* dapat memiliki bentuk berbeda antarimplementasi. Perpindahan tanpa memuat ulang *World* tidak sama dengan pembentukan *session* baru dan *loading checkpoint*. Penelitian ini memakai istilah *failover* dan *state recovery* untuk menegaskan bahwa jeda melalui *recovery Lobby* serta *rollback* ke *checkpoint* merupakan pilihan desain yang eksplisit.

*SessionId* *session* baru selalu berbeda dari *session* lama. *Client* mengenali tujuan yang sah melalui pencocokan `MatchId`, `HostAttempt`, dan `SessionId` yang telah diumumkan *backend* (atau `MatchId` dan `LocalRecoveryAttempt` pada mode lokal).

*Gambar 2.6. Tahapan failover, reconnection, dan state restoration.*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryTextColor': '#111111', 'primaryBorderColor': '#555555', 'lineColor': '#555555', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'mainBkg': '#ffffff', 'nodeBorder': '#555555', 'clusterBkg': '#ffffff', 'clusterBorder': '#777777', 'edgeLabelBackground': '#ffffff', 'fontFamily': 'Arial, sans-serif'}}}%%
flowchart TD
    A["Host lama tidak tersedia"] --> B["Failover: klaim izin host &<br/>buat replacement session"]
    B --> C["Reconnection: survivor bergabung<br/>ke recovery Lobby yang sama"]
    C --> D["Ready & Travel ke level checkpoint"]
    D --> E["State Restoration: terapkan<br/>data pemain, Cure/Dock, Objective"]
    E --> F["Gameplay dilanjutkan dengan<br/>replication ke seluruh client"]
```

## 2.8 *Game State* dan Kesiapan *Restoration*

Tahap persiapan kelompok (*Lobby*) belum memiliki seluruh objek *gameplay* (*pawn*, *Inventory*, *Objective*, *Cure*, *dock*). Oleh karena itu, menerapkan semua data segera setelah *session* terbentuk adalah terlalu awal. *Restoration* baru boleh dilakukan setelah *level* *checkpoint* dimuat dan seluruh pemain yang diharapkan memiliki *PlayerState* serta *Pawn* yang telah menyelesaikan *BeginPlay* (*readiness*).

Penerapan *state* dapat memicu *event* yang juga digunakan oleh permainan normal (misalnya `OnCurrentTaskChanged` atau `OnNewPlayerStateReady`). Jika *event* tersebut memicu *capture* *checkpoint* baru sebelum *restoration* selesai, data lama akan tertimpa *initial state* level baru. Karena itu, penanda `bCheckpointRestorePending` menahan *capture* baru dan menahan pemberian hadiah *repair tool* tambahan selama *restoration* belum tuntas.

*Gambar 2.7. Kesiapan gameplay (readiness) sebelum restoration.*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryTextColor': '#111111', 'primaryBorderColor': '#555555', 'lineColor': '#555555', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'mainBkg': '#ffffff', 'nodeBorder': '#555555', 'clusterBkg': '#ffffff', 'clusterBorder': '#777777', 'edgeLabelBackground': '#ffffff', 'fontFamily': 'Arial, sans-serif'}}}%%
flowchart TD
    A["Travel dari Recovery Lobby<br/>(bCheckpointRestorePending = true)"] --> B["Tunggu semua ExpectedPlayers<br/>& Server Pawns selesai BeginPlay"]
    B -->|"Belum siap"| B
    B -->|"Semua siap"| C["Tahan capture baru &<br/>jalankan RestorePlayer + RestoreWorld"]
    C --> D["Set bCheckpointRestorePending = false"]
    D --> E["Broadcast AllPlayersGameplayStateReady<br/>& izinkan capture berikutnya"]
```

## 2.9 Metode Pengembangan dan Evaluasi

Branch menjelaskan ADDIE sebagai *Analysis*, *Design*, *Development*, *Implementation*, dan *Evaluation* dalam *instructional design* [18]. Penelitian ini mengadaptasi urutan tersebut untuk mengatur pengembangan sistem *game*, bukan menganggap ADDIE sebagai protokol *networking*.

Satu percobaan *recovery* melibatkan beberapa proses *game*, *recovery backend*, layanan *session*, *level travel*, dan hasil *restoration*. Memastikan satu fungsi dipanggil tidak cukup untuk membuktikan bahwa kelompok dapat melanjutkan permainan atau datanya kembali sesuai *checkpoint*.

### 2.9.1 Gauntlet, *Test Controller*, *Fault Injection*, dan *Test Oracle*

Gauntlet menyediakan pengaturan peluncuran beberapa *instance* *game*, konfigurasi peran, pemantauan proses, dan pengumpulan artefak hasil *test* [17]. *Test controller* C++ di dalam *game* menjalankan tindakan serta pembacaan *state* yang memahami aturan Carnifall. Untuk menguji pemulihan secara terkontrol, pengujian menerapkan *fault injection* (penyuntikan gangguan terencana), antara lain menghentikan proses *host* secara paksa (*process kill*), menyuntikkan *ConnectionLost* pada *client*, atau menunda/memblokir permintaan HTTP melalui *loopback relay* milik *runner* uji.

*Automation* memerlukan *test oracle*, yaitu acuan hasil yang diharapkan. Pada *recovery*, acuan diambil dari dokumen *checkpoint* terakhir yang berhasil tersimpan sebelum kegagalan. Setelah *recovery Lobby* selesai dan kelompok kembali masuk ke level *gameplay*, *controller* membaca pemilik *state* aktif pada *replacement host* dan *client*, lalu membandingkannya dengan *oracle* menggunakan aturan nilai eksak maupun toleransi yang dibekukan sebelum eksperimen.

*Gambar 2.8. Hubungan Gauntlet, test controller, fault injection, dan test oracle.*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryTextColor': '#111111', 'primaryBorderColor': '#555555', 'lineColor': '#555555', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'mainBkg': '#ffffff', 'nodeBorder': '#555555', 'clusterBkg': '#ffffff', 'clusterBorder': '#777777', 'edgeLabelBackground': '#ffffff', 'fontFamily': 'Arial, sans-serif'}}}%%
flowchart TD
    G["Gauntlet C# Test Node"] -->|"Luncurkan proses & parameter"| P["Beberapa Proses Carnifall<br/>(CarnifallRecoveryTestController)"]
    G -->|"Atur fault & rekam HTTP"| R["RecoveryHttpRelay<br/>(Loopback Proxy)"]
    R <-->|"HTTP API"| B["C# Backend & Firestore"]
    P <-->|"Perintah & snapshot status JSON"| G
    G -->|"Simpan checkpoint sebelum crash"| O["Test Oracle<br/>(Checkpoint Terakhir)"]
    P -->|"State aktual pasca-restoration"| C["Komparator State &<br/>Artefak JSON (PASS/FAIL)"]
    O --> C
```

### 2.9.2 *Bandwidth* dan Biaya *Recovery*

*Networking Insights* menampilkan *traffic* jaringan menurut *game instance*, *connection*, arah pengiriman, serta *event* dalam rentang *trace* [20]. Selain itu, `UNetConnection` melaporkan *bytes per second* masuk dan keluar per koneksi, sedangkan *HTTP relay* mencatat ukuran *body* permintaan dan respons *backend*. Ukuran hasil harus selalu disertai satuan, arah, dan batas cakupannya (misalnya memisahkan trafik *game* Unreal, *body* HTTP *backend*, dan trafik *database* Firestore), serta tidak menjumlahkan sisi pengirim dan penerima dari tautan yang sama secara ganda.

## 2.10 Posisi dan Kontribusi Penelitian

Penelitian terdahulu menyediakan pembanding *checkpoint* *game*, penyimpanan pada *peer*, penggantian pengelola *state*, dan *host migration* *co-op*. Penelitian ini tidak menciptakan *replication* atau algoritma *consensus* baru. Kontribusinya adalah perancangan, implementasi, integrasi, dan evaluasi sistem *failover* dan *state recovery* yang menggabungkan *backend* koordinasi *lease* atomik, *local fallback*, serta pemulihan menyeluruh terhadap *state* pemain, *Objective*, *Cure*, dan *dock* pada Carnifall dengan suite pengujian otomatis yang dapat diulang.

*Gambar 2.9. Posisi kontribusi penelitian Carnifall.*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryTextColor': '#111111', 'primaryBorderColor': '#555555', 'lineColor': '#555555', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'mainBkg': '#ffffff', 'nodeBorder': '#555555', 'clusterBkg': '#ffffff', 'clusterBorder': '#777777', 'edgeLabelBackground': '#ffffff', 'fontFamily': 'Arial, sans-serif'}}}%%
flowchart LR
    L1["Literatur MMO & P2P<br/>(Checkpoint, Persistency, Failover)"] --> K["Kontribusi Carnifall:<br/>Integrasi UE 5.6 Listen Server +<br/>Backend Lease Atomik + Local Fallback +<br/>Evaluasi State & Beban Otomatis"]
    L2["Studi Co-op & Industri<br/>(Host Migration & Integrasi Gameplay)"] --> K
    L3["Rekayasa Uji & Engine<br/>(Gauntlet, Oracle, Networking Insights)"] --> K
```

---

# BAB 3 METODOLOGI DAN RANCANGAN SISTEM

## 3.1 Tahapan Penelitian

Penelitian menggunakan urutan ADDIE sebagai kerangka pekerjaan: *Analysis*, *Design*, *Development*, *Implementation*, dan *Evaluation* [18]. Tahap tersebut diadaptasi untuk pengembangan sistem *game*, bukan digunakan sebagai algoritma *networking*. Fokus setiap tahap adalah kehilangan *listen host*, koordinasi *replacement host* secara tunggal, dan keberlanjutan permainan dari *checkpoint* yang tersedia.

Pada tahap *Analysis*, kebutuhan diturunkan dari alur Carnifall dan akibat kehilangan *host* (termasuk risiko *split-brain* dan hilangnya *backup* tunggal). Sistem yang memiliki kemajuan penting diidentifikasi bersama pemilik datanya. Hasil analisis berupa batas kegagalan yang ditangani, kelompok *state* yang dipulihkan, bagian *game* yang dimulai ulang, serta kebutuhan layanan *backend* untuk koordinasi izin *host* dan penyimpanan persisten.

Pada tahap *Design*, disusun arsitektur menyeluruh *Unreal Engine – C# Backend – Cloud Firestore* beserta jalur *local backup fallback*. Rancangan menentukan pemicu *capture*, skema *versioning*, mekanisme transaksi atomik *host claim/renew/release*, *grace period* 4 detik, masa simpan *match* 24 jam, alur *Cancel*/*Timeout*/*Resume*, dan urutan *restoration*. Hubungan data pemain, *Objective*, *Cure*, dan *dock* dipetakan secara eksplisit sebelum menentukan rincian penerapannya.

Pada tahap *Development*, mekanisme dikembangkan menggunakan arsitektur modul yang telah ada (`CarnifallCore`, *feature modules*, dan `Carnifall`) serta proyek *backend* `CarnifallRecoveryBackend` (.NET 10 ASP.NET Core + Google Cloud Firestore). *Session* dan *travel* tetap menggunakan `USessionSubsystem` dan `UGameFlowSubsystem`, sementara `URecoverySubsystem` menyimpan *cache* lokal, berkomunikasi dengan *backend*, dan mengelola transisi *state* *recovery*.

Pada tahap *Implementation*, *prototype* dihubungkan dengan alur *gameplay*: *capture* dihubungkan dengan kesiapan *gameplay* (`CheckGameplayStateReady`), perubahan *current task* (`OnCurrentTaskChanged`), kesiapan pemain baru (`OnNewPlayerStateReady`), dan *logout* pemain (`Logout`). *Restoration* ditempatkan pada *replacement host* sebelum *event* `OnAllPlayersGameplayStateReady` dilepas. Penghapusan *match* dihubungkan ke transisi *Game Over* dan *intentional leave*.

Pada tahap *Evaluation*, skenario otomatis dijalankan berulang menggunakan Gauntlet C# (`RunAutomationTests.cmd`) dengan *build* dan kondisi awal tercatat. Hasil mencakup keberhasilan *recovery*, koneksi kembali, ketepatan *restoration* pada *host* dan *client*, *mismatch*, *recovery time* per tahap, *rollback*, *bandwidth*/*HTTP overhead*, perbandingan *recovery on/off*, serta *stress test* 8–12 pemain. Perbaikan setelah menemukan kegagalan menghasilkan versi *build* baru; hasil sebelum dan sesudah perbaikan dicatat terpisah.

*Gambar 3.1. Tahapan penelitian ADDIE dan keluaran setiap tahap.*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryTextColor': '#111111', 'primaryBorderColor': '#555555', 'lineColor': '#555555', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'mainBkg': '#ffffff', 'nodeBorder': '#555555', 'clusterBkg': '#ffffff', 'clusterBorder': '#777777', 'edgeLabelBackground': '#ffffff', 'fontFamily': 'Arial, sans-serif'}}}%%
flowchart TD
    A["Analysis: dampak kehilangan host,<br/>risiko split-brain, & cakupan data"] --> B["Design: arsitektur UE-Backend-Firestore,<br/>lease atomik, & urutan restoration"]
    B --> C["Development: RecoverySubsystem,<br/>CarnifallRecoveryBackend, & harness uji"]
    C --> D["Implementation: integrasi trigger capture,<br/>readiness restoration, UI Resume/Cancel"]
    D --> E["Evaluation: 52 kelas Gauntlet, oracle state,<br/>baseline on/off, & stress test 8-12 pemain"]
```

*Tabel 3.1 Keluaran Tahapan Penelitian.*

| Tahap | Kegiatan Utama | Keluaran |
| --- | --- | --- |
| *Analysis* | Menentukan dampak kehilangan *host*, risiko *backup* tunggal, dan data penting | Kebutuhan *recovery*, cakupan data, dan batas penelitian. |
| *Design* | Menentukan arsitektur *backend* + *local fallback*, protokol *lease*, dan urutan *restoration* | Diagram arsitektur, kontrak API, pemetaan pemilik data, dan desain uji. |
| *Development* | Mengembangkan `URecoverySubsystem`, `CarnifallRecoveryBackend`, dan *test controller* | Implementasi *checkpoint*, *host permission*, *replacement session*, dan *harness*. |
| *Implementation* | Menghubungkan *trigger* *capture*, *readiness restoration*, *Resume*/*Cancel*, dan *cleanup* | Sistem terintegrasi penuh pada alur permainan Carnifall. |
| *Evaluation* | Menjalankan skenario berulang, membandingkan *oracle* & *baseline*, dan *stress test* | Data mentah JSON, rekap CSV/tabel metrik, grafik, dan analisis kegagalan. |

## 3.2 Konteks Permainan Carnifall

Carnifall menggunakan permainan *co-op* dengan target normal maksimal empat pemain. Kelompok masuk ke *Lobby* untuk berkumpul dan menyatakan kesiapan (*ready*). Setelah permainan dimulai, kelompok memasuki *level* *gameplay* dan menjalankan *Objective*. Dalam alur permainan yang digunakan, pemain mengambil *Cure*, membawa atau menempatkannya pada *dock*, mempertahankan atau memperbaiki *Cure* menggunakan *repair tool*, lalu menyelesaikan *task* dan menunggu proses *timer* yang terkait *objective* permainan.

Permainan terdiri atas beberapa *level* *gameplay*. Kelompok melanjutkan ke *level* berikutnya sesuai penyelesaian *objective* dan aturan *game* (di mana memasuki *level* baru memberikan tambahan +1 *repair tool* bagi pemain). Setelah rangkaian permainan selesai atau seluruh pemain tidak lagi berstatus *Alive*, pemain memasuki *Game Over*. Kelompok dapat kembali ke *Main Menu* atau menggunakan alur *play again* untuk berkumpul kembali di *Lobby*.

Sistem *recovery* tidak menggantikan alur tersebut. Setelah *host* hilang, pemain yang memperoleh izin *host* (atau *backup host* pada mode lokal) membentuk *replacement session* dan masuk ke *recovery Lobby*. Kelompok tetap menekan *ready* dan *start* sebelum memasuki *level* yang tersimpan dalam *checkpoint*. Perbedaan utama dengan permainan baru adalah pemilihan *level* sesuai `LevelIndex` *checkpoint*, penanda `bCheckpointRestorePending`, dan penerapan data *checkpoint* sebelum *gameplay* aktif dimulai.

## 3.3 *Game State* dan Transisinya

Dalam Unreal Engine, *World* menampung *level* dan objek *gameplay* yang sedang berjalan. *Actor* adalah objek di dalam *World*, sedangkan *component* menambahkan fungsi pada *Actor*. *Pawn* merupakan *Actor* yang dapat dikendalikan pemain. *GameInstance* tetap tersedia selama satu *instance* *game* berjalan, termasuk ketika *level* berganti. *Subsystem* menyediakan layanan tertentu dengan *lifetime* mengikuti pemiliknya; `URecoverySubsystem`, `USessionSubsystem`, dan `UGameFlowSubsystem` pada penelitian ini merupakan *GameInstance subsystem*.

*Main Menu*, *Lobby*, *Gameplay*, dan *Game Over* digunakan sebagai istilah tahap permainan. `UGameFlowSubsystem` menyediakan perintah *travel* menuju *Main Menu*, *Lobby*, awal *gameplay*, *level* berikutnya, dan *Game Over*. Tahap *Gameplay* mencakup beberapa *level*, sehingga tahap permainan tidak disamakan dengan `LevelIndex`.

*Gambar 3.2. Alur permainan normal Carnifall dan jalur kembali melalui recovery Lobby.*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryTextColor': '#111111', 'primaryBorderColor': '#555555', 'lineColor': '#555555', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'mainBkg': '#ffffff', 'nodeBorder': '#555555', 'clusterBkg': '#ffffff', 'clusterBorder': '#777777', 'edgeLabelBackground': '#ffffff', 'fontFamily': 'Arial, sans-serif'}}}%%
flowchart TD
    MM["Main Menu<br/>(Create / Find & Join / Resume)"] --> LB["Lobby<br/>(Roster, Ready, Start)"]
    LB --> GP["Gameplay<br/>(Objective, Cure, Dock, Checkpoint)"]
    GP -->|"Level berikutnya (+1 Repair Tool)"| GP
    GP --> GO["Game Over<br/>(Final Stats, Delete Match)"]
    GO -->|"Play Again"| LB
    GO -->|"Leave"| MM
    GP -.->|"Host Disconnect / Crash"| RLB["Recovery Lobby<br/>(Klaim Izin, Reconnect, Ready)"]
    RLB -->|"Start ke LevelIndex Checkpoint"| GP
```

### 3.3.1 *Main Menu*

*Main Menu* merupakan titik awal aplikasi sebelum pemain menjadi *host* atau *client*. Pemain yang ingin menjadi *host* membuat *session*, sedangkan pemain lain mencari *session* melalui *room code* dan bergabung. Selain jalur normal, *Main Menu* menjalankan satu pencarian asinkron *unfinished match* (`GET /players/{playerId}/unfinished-match`) ketika identitas Steam tersedia (dengan batas kesiapan identitas awal 10 detik) tanpa memblokir penggunaan menu. Jika *match* aktif ditemukan, *popup* menawarkan tombol **Resume** atau **Not Now**. Pada kondisi *recovery* pasca-*disconnect*, *Main Menu* juga menjadi tempat aplikasi menyelesaikan *named session* lama sebelum meminta izin *host* atau mencari *replacement session*, serta menyediakan tombol **Cancel** pada status yang didukung.

*Gambar 3.3. Pembuatan, pencarian session, dan unfinished-match lookup dari Main Menu.*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryTextColor': '#111111', 'primaryBorderColor': '#555555', 'lineColor': '#555555', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'mainBkg': '#ffffff', 'nodeBorder': '#555555', 'clusterBkg': '#ffffff', 'clusterBorder': '#777777', 'edgeLabelBackground': '#ffffff', 'fontFamily': 'Arial, sans-serif'}}}%%
flowchart TD
    M["L_MainMenu Terbuka"] --> U["Lookup Unfinished Match<br/>(khusus Steam / uji sintetis)"]
    M --> C["Create Session"]
    M --> F["Find & Join Session"]
    U -->|"HTTP 200 (ada match)"| P["Popup Resume / Not Now"]
    U -->|"HTTP 204 / gagal"| N["Menu normal tetap aktif"]
    P -->|"Resume"| R["Alur Recovery (Klaim / Cari)"]
    P -->|"Not Now"| D["Tutup popup (save tetap aman)"]
    C -->|"Sukses"| L["Travel ke L_Lobby"]
    F -->|"Join sukses"| L
```

### 3.3.2 *Lobby*

*Lobby* menyediakan tempat kelompok berkumpul sebelum *gameplay*. `ALobbyPlayerState` menyimpan *ready state* per pemain, sedangkan `ALobbyGameState` menyimpan jumlah pemain, jumlah pemain *ready*, dan status `bGameStarting`. `APlayableGameState` mengelola *roster* dan menetapkan `PlayerSlot` unik mulai dari 0 tanpa membatasi secara kaku pada 4 slot, sementara pencocokan data pemulihan tetap menggunakan `UniqueNetId`.

`ALobbyMode` memeriksa kesiapan seluruh pemain yang hadir di *Lobby*. Pada *session* biasa, *start* membawa kelompok ke `GameplayMap[0]` dan menangkap senjata pilihan pemain. Pada *recovery session*, `ALobbyMode` mengambil `LevelIndex` dari `CurrentCheckpoint`, mengatur `bCheckpointRestorePending = true`, melewati penangkapan senjata *Lobby*, dan membawa kelompok ke `GameplayMap[LevelIndex]`. *Lobby* tidak menunggu tanpa batas bagi pemain lama yang tidak kunjung kembali; permainan dimulai ketika seluruh *survivor* yang hadir menekan *ready*.

*Gambar 3.4. Ready state dan start dari Lobby normal maupun recovery Lobby.*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryTextColor': '#111111', 'primaryBorderColor': '#555555', 'lineColor': '#555555', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'mainBkg': '#ffffff', 'nodeBorder': '#555555', 'clusterBkg': '#ffffff', 'clusterBorder': '#777777', 'edgeLabelBackground': '#ffffff', 'fontFamily': 'Arial, sans-serif'}}}%%
flowchart TD
    L["Pemain berkumpul di L_Lobby"] --> R["Setiap peserta menekan Ready"]
    R --> A["ReadyCount >= TotalPlayers<br/>bGameStarting = true"]
    A --> K["AcknowledgeGameStart / Failsafe 5 dtk"]
    K --> T{"IsRecoverySession?"}
    T -->|"Tidak (Normal)"| N["StartSession -> Travel GameplayMap[0]"]
    T -->|"Ya (Recovery)"| V["Set bCheckpointRestorePending = true<br/>StartSession -> Travel GameplayMap[LevelIndex]"]
```

### 3.3.3 *Gameplay*

*Gameplay* merupakan tahap avatar, *Inventory*, *Equipment*, *Weapon*, *Objective*, *Cure*, dan *dock* digunakan bersama. `AGameplayGameState` memiliki `UObjectiveManagerComponent`, `AGameplayPlayerState` menyimpan *life state*, `AccumulatedStats`, `PlayerFaceIndex`, serta `UCureRepairComponent`, sedangkan `ACarnifallPlayerCharacter` memiliki `UInventoryComponent`, `UEquipmentComponent`, `UWeaponComponent`, dan `UCureComponent`.

`AGameplayMode` menunggu seluruh pemain dalam `ExpectedPlayersInSession` melaporkan kesiapan lokal dan memastikan seluruh *server pawn* selesai `BeginPlay` (`AreServerPlayerPawnsReady`). Jika `bCheckpointRestorePending` bernilai benar, *restoration* pemain dan dunia dijalankan **sebelum** `OnAllPlayersGameplayStateReady` dipancarkan.

### 3.3.4 *Game Over*

*Game Over* menampilkan hasil akhir (`FinalStats`) dan menyediakan pilihan *play again*. Saat transisi *Game Over* dimulai (`OnGameOverTransitionStarted`), `AGameplayMode` menyinkronkan statistik pembunuhan musuh, mengirimkan *final stats*, dan memanggil `URecoverySubsystem::DeleteBackendMatch()` untuk menghapus dokumen *match* di *backend* agar tidak lagi ditawarkan untuk *Resume*. Pada alur *play again*, *Lobby* membersihkan statistik *match* lama sehingga *match* baru tidak mewarisi `MatchId` atau *checkpoint* lama.

*Tabel 3.2 Game State dan Data yang Digunakan.*

| State | Tujuan | Data Utama |
| --- | --- | --- |
| *Main Menu* | Membuat, mencari, bergabung, atau *Resume* *match* | Parameter *session*, hasil pencarian, `UnfinishedMatchId`, dan status *recovery* lokal. |
| *Lobby* | Mengumpulkan pemain dan menyatakan kesiapan | *Roster*, `PlayerSlot`, `ReadyCount`, `bGameStarting`, dan `ExpectedPlayersInSession`. |
| *Gameplay* | Menjalankan tujuan kelompok dan tindakan pemain | *Loadout*, *ammo*, posisi, `PlayerFaceIndex`, *repair tool*, *stats*, *Objective*, *Cure*, dan *dock*. |
| *Game Over* | Menampilkan hasil akhir dan menutup *match* | `FinalStats`, pilihan *play again*, dan pembersihan dokumen *match* di *backend*. |

## 3.4 Arsitektur Sistem *Recovery*, Pembagian Tanggung Jawab, dan Pemilik Data

Sistem pemulihan Carnifall dibangun dalam tiga lapis yang terpisah tegas:

1. **Lapis Game (*Unreal Engine 5.6*):** Modul `CarnifallCore` menyediakan kontrak bersama (*interfaces*, *gameplay tags*, *event channels*); *feature modules* (`Online`, `Items`, `Weapons`, `Cure`, `Objective`, `Systems`, `UI`) mengelola domain masing-masing tanpa bergantung balik pada modul `Carnifall`; dan modul integrasi `Carnifall` (`URecoverySubsystem`, `AGameplayMode`, `ALobbyMode`, `AGameplayGameState`) menghubungkan sistem permainan ke alur *checkpoint*, *failover*, dan *restoration*.
2. **Lapis Koordinasi (*C# ASP.NET Core Recovery Backend*):** Proyek `CarnifallRecoveryBackend` (.NET 10) menyediakan *REST API* (`CheckpointController`, `HealthController`) serta *background service* (`MatchLifetime`, `ExpiredMatchCleanup`) yang berjalan secara lokal (default `http://127.0.0.1:3000` atau alamat jaringan lokal untuk uji multi-PC).
3. **Lapis Penyimpanan Persisten (*Cloud Firestore*):** Koleksi `recovery_matches` menyimpan satu dokumen per `MatchId` berisi *checkpoint JSON* utuh dari Unreal, versi, `participantIds`, `departedPlayerIds`, `preferredBackupId`, kredensial *host lease*, dan `expiresAt`, dengan seluruh perubahan izin *host* dan *checkpoint* dieksekusi dalam transaksi atomik.

*Gambar 3.5. Arsitektur utama sistem recovery (Unreal Engine – C# Backend – Cloud Firestore & Local Backup).*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryTextColor': '#111111', 'primaryBorderColor': '#555555', 'lineColor': '#555555', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'mainBkg': '#ffffff', 'nodeBorder': '#555555', 'clusterBkg': '#ffffff', 'clusterBorder': '#777777', 'edgeLabelBackground': '#ffffff', 'fontFamily': 'Arial, sans-serif'}}}%%
flowchart LR
    subgraph UE["Proses Game Unreal Engine 5.6"]
        H["Listen Host<br/>GameplayMode & RecoverySubsystem"]
        B["Preferred Backup Client<br/>RecoverySubsystem (Local Cache)"]
        C["Client Lain<br/>RecoverySubsystem (MatchId & State)"]
        H -->|"Client RPC: Checkpoint"| B
        H -->|"Client RPC: MatchId & BackupId"| C
    end

    subgraph API["C# ASP.NET Core Recovery Backend"]
        CTRL["CheckpointController<br/>PUT/GET Checkpoint, Claim/Renew/Release,<br/>Unfinished Match, Leave, Delete"]
        WRK["ExpiredMatchCleanup<br/>Worker periodik tiap 5 menit"]
    end

    subgraph DB["Google Cloud Firestore"]
        FS["Koleksi recovery_matches<br/>(Transaksi Atomik per MatchId)"]
    end

    H -->|"HTTP PUT /checkpoint<br/>POST /host/renew & DELETE"| CTRL
    B -->|"HTTP POST /host/claim<br/>GET /checkpoint"| CTRL
    C -->|"HTTP POST /host/claim<br/>POST /leave"| CTRL
    CTRL <-->|"Transaksi Atomik"| FS
    WRK <-->|"Scan & Delete Kedaluwarsa"| FS
```

*Gambar 3.6. Arah dependensi modul dan peta sumber data checkpoint Carnifall.*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryTextColor': '#111111', 'primaryBorderColor': '#555555', 'lineColor': '#555555', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'mainBkg': '#ffffff', 'nodeBorder': '#555555', 'clusterBkg': '#ffffff', 'clusterBorder': '#777777', 'edgeLabelBackground': '#ffffff', 'fontFamily': 'Arial, sans-serif'}}}%%
flowchart TD
    CF["Modul Carnifall (Integrasi)<br/>URecoverySubsystem, AGameplayMode, ALobbyMode"]
    FM["Feature Modules<br/>Online, Items, Weapons, Cure, Objective, Systems, UI"]
    CORE["CarnifallCore<br/>Interfaces, GameplayTags, EventChannel"]

    CF -->|"Menggunakan & menghubungkan"| FM
    FM -->|"Kontrak bersama"| CORE
    CF -->|"Kontrak bersama"| CORE
```

*Gambar 3.7. Tempat hidup (lifetime) dan waktu hilangnya setiap jenis data sistem.*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryTextColor': '#111111', 'primaryBorderColor': '#555555', 'lineColor': '#555555', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'mainBkg': '#ffffff', 'nodeBorder': '#555555', 'clusterBkg': '#ffffff', 'clusterBorder': '#777777', 'edgeLabelBackground': '#ffffff', 'fontFamily': 'Arial, sans-serif'}}}%%
flowchart TD
    L["Level / World Aktif<br/>Pawn, Inventory, Cure, Dock, Objective"] --> L2["Hilang saat level travel / disconnect"]
    GI["GameInstance Lokal<br/>CurrentCheckpoint, HostPermission, LocalAttempt"] --> GI2["Bertahan antar-level; hilang saat exe ditutup"]
    BE["Proses C# Backend<br/>Request HTTP & Background Cleanup"] --> BE2["Berhenti saat service dimatikan; DB tetap utuh"]
    FS["Dokumen Firestore<br/>checkpointJson, participantIds, lease, expiresAt"] --> FS2["Hilang saat DELETE Game Over,<br/>semua pemain Leave, atau kedaluwarsa 24 jam"]
```

*Tabel 3.3 Pemilik Data Aktif dan Perannya pada Recovery.*

| Bagian | Pemilik Aktif | Peran dalam *Recovery* |
| --- | --- | --- |
| *Session* & *search* | `USessionSubsystem` (*GameInstance*) | Membentuk, memfilter, dan bergabung ke *replacement session*. |
| *Travel* & indeks level | `UGameFlowSubsystem` (*GameInstance*) | Memindahkan kelompok ke `GameplayMap[LevelIndex]` atau *Game Over*. |
| *Roster* & *slot* | `APlayableGameState` & `APlayablePlayerState` | Menampilkan peserta, menetapkan `PlayerSlot`, dan menyimpan `PlayerFaceIndex`. |
| *Ready state* | `ALobbyPlayerState` & `ALobbyGameState` | Mengatur kesiapan *start* di *Lobby* normal maupun *recovery Lobby*. |
| *Loadout* & *ammo* | `UInventoryComponent`, `UEquipmentComponent`, `UWeaponComponent` (*Character*) | Sumber *capture* dan tujuan *restoration* item, *SlotID*, *equipment*, dan *ammo*. |
| *Repair tool* | `UCureRepairComponent` (*GameplayPlayerState*) + *Inventory* | Memulihkan jumlah *charge* dari *inventory* dan menahan bonus +1 saat *recovery* level sama. |
| *Health* & *life state* | `UHealthComponent` & `AGameplayPlayerState` | Menjalankan kondisi *Alive*/*Downed*/*Dead*; sengaja direset pada *recovery* saat ini. |
| *Objective* | `UObjectiveManagerComponent` (*GameplayGameState*) | Menyimpan dan memulihkan definisi, `CurrentTaskIndex`, status, serta *condition progress*. |
| *Cure* & *dock* | `ACureActor`, `UCureComponent`, `UCureDockComponent` | Menyimpan dan memulihkan *state*, *transform*, *health*, pembawa, *dock*, dan sisa *timer*. |
| *Accumulated stats* | `ACarnifallPlayerStateBase` / `AGameplayPlayerState` | Memulihkan statistik kumulatif secara penggantian (bukan penjumlahan ganda). |
| Koordinasi & *cache* | `URecoverySubsystem` (*GameInstance*) | Menyimpan *cache* lokal, meminta/memperpanjang *lease*, mengunggah/mengunduh *checkpoint*. |
| Persisten & izin *host* | `CarnifallRecoveryBackend` & *Cloud Firestore* | Menyimpan dokumen *match*, transaksi pemilihan *host* tunggal, *expiry* 24 jam, dan *cleanup*. |
| *Presentation* UI | `APlayerController` & *UserWidgets* | Dibangun ulang dari *replicated state* dan *asset* yang dimuat lokal. |

### 3.4.1 Jalur *Normal Travel* dan Jalur *Recovery*

Pada *normal travel* (misalnya perpindahan ke level berikutnya), *server* lama tetap hidup dan `APlayerState::CopyProperties` menyalin data antar-*PlayerState* bersama *saved loadout*. Pada *failover*, *server* lama sudah tidak tersedia sehingga *restoration* pada *replacement host* mengambil data dari *checkpoint* yang diunduh dari *backend* (atau dari *local cache* bila relevan). Kedua jalur tetap terpisah dan tidak saling menimpa.

### 3.4.2 Penggunaan *Event* dan *Replication*

*Event* menandakan terjadinya perubahan (*trigger*), sedangkan *replicated state* menyediakan nilai terkini bagi *client*. *Widget* UI yang baru dibentuk membaca *replicated state* awal terlebih dahulu lalu mengikuti *event* pembaruan agar tidak menampilkan kotak kosong atau nilai bawaan. *Generic event channel* digunakan sistem *gameplay* untuk melapor ke `UObjectiveManagerComponent`; *recovery* membaca *state* hasil evaluasi *Objective*, bukan merekam ulang seluruh *broadcast* *event* sementara.

## 3.5 Sistem *Gameplay* yang Berkaitan dengan Pemulihan

### 3.5.1 *Player Identity* dan *Roster*

`APlayableGameState` mengatur daftar pemain dan memberikan `PlayerSlot` yang belum dipakai. Pencocokan data pemulihan menggunakan `FUniqueNetIdRepl` (`PlayerId`) yang diserialisasi konsisten ke teks *backend* (`PlayerIdToBackendText`), bukan berdasarkan nama tampilan atau urutan `PlayerArray`. Pengujian dengan urutan *reconnect* berbeda memastikan data tidak tertukar antarpemain.

### 3.5.2 *Inventory* dan *World Items*

`UInventoryComponent` menyimpan daftar `FItemSlot` berisi `SlotID` (`FGuid`), `ItemData` (`UItemDataAsset`), `Amount`, dan `ItemActionInstance`. Mempertahankan `SlotID` membedakan dua *item non-stackable* bertipe *ItemData* sama. *World items* yang masih tergeletak di tanah tidak masuk daftar *checkpoint* dan mengikuti inisialisasi awal level.

### 3.5.3 *Equipment* dan *Active Slot*

`UEquipmentComponent` memetakan *equipment slot* (`SlotTag`) ke `SlotID` item di *inventory* serta menyimpan `ActiveSlot`. `RestoreLoadout` membersihkan slot lama, menonaktifkan sementara *binding* `OnInventoryUpdated`, mengganti isi *inventory* (bukan menambahkan di atas *default loadout*), lalu memasang kembali `EquippedSlots` dan `ActiveSlot`.

### 3.5.4 *Weapons* dan *Ammo*

`UWeaponComponent` menyimpan `CurrentWeaponResource` untuk senjata yang sedang aktif, sedangkan `UItemAction_Weapon::SavedAmmo` menyimpan *ammo* senjata yang sedang tidak aktif. Saat *capture*, senjata aktif membaca `CurrentWeaponResource`, sementara senjata tersimpan membaca `SavedAmmo`. Proses menembak, animasi *reload*, *projectile* melayang, *VFX*, dan *SFX* tidak disimpan *per-frame*.

### 3.5.5 *Health*, *Life State*, *Spectating*, dan *Repair Tool*

*Health* pemain, *life state* (*Alive*/*Downed*/*Dead*), *bleed-out timer*, dan *spectating* sengaja tidak disimpan pada *checkpoint* saat ini (pemain kembali dalam kondisi *Alive* baru). Sebaliknya, *health* *Cure* masuk *checkpoint* dunia. Untuk *repair tool* (`DA_Item_CureRepairTool`), muatan disimpan sebagai *item* di *inventory*. Saat memasuki level baru secara normal, `AGameplayMode::HandleNewPlayerStateReady` memanggil `GrantLevelRepairCharge()` (+1); namun saat *recovery* pada level yang sama (`bCheckpointRestorePending == true`), pemberian otomatis dilewati dan `RestorePlayerCheckpoint` memanggil `MarkLevelRepairChargeGranted()` sehingga pemain **tidak** menerima bonus +1 ganda saat memulihkan level yang sama.

### 3.5.6 *Objective* dan *Condition Progress*

`UObjectiveManagerComponent` menyimpan `ObjectiveData`, `CurrentTaskIndex`, `ObjectiveStatus` (`Inactive`, `InProgress`, `Success`, `Failure`, `Cancelled`), dan `CurrentConditionProgress` (bertipe *Integer* atau *Boolean* dengan *Gameplay Tag*). *Checkpoint* menyimpan seluruh nilai tersebut sehingga *Objective* yang belum mulai (`Inactive`) tetap sah disimpan, dan *task* yang sedang berjalan dilanjutkan pada indeks serta *progress*-nya.

### 3.5.7 *Cure* dan *Cure Dock*

`ACureActor` memiliki status `Ground`, `Carried`, `Planted`, dan `Destroyed`, serta *transform* dan `CureCurrentHealth`. `UCureDockComponent` menyimpan status penempatan dan *timer* berbasis waktu *server*. Pada *checkpoint*, yang disimpan adalah nama *actor* dan *component* *dock* (`DockActorName`, `DockComponentName`), status aktif *timer*, dan sisa waktu (`DockTimeRemaining`), bukan *timer handle* *World* lama. Jika pembawa *Cure* (`Carried`) tidak hadir pada *session* pengganti (misalnya *original host* yang *crash*), sistem menerapkan *fallback* terencana ke status `Ground` pada *transform* *checkpoint*.

### 3.5.8 Statistik Pemain, Kustomisasi Wajah, dan Hasil Akhir

`AccumulatedStats` (misalnya `ENEMIES_KILLED`, `DAMAGE_DEALT`, `CLEAR_TIME`) dan `PlayerCustomFaceIndex` (`APlayablePlayerState::PlayerFaceIndex`) disimpan dalam `FRecoveryPlayerData`. Saat *restoration*, `AccumulatedStats` direset lalu diisi ulang dari *checkpoint* agar tidak terhitung ganda, dan `PlayerFaceIndex` diterapkan kembali via `SetPlayerCharacterFaceIndex` serta direplikasi ke seluruh *client*.

### 3.5.9 *UI*, *Input*, dan *Asset Loading*

*UI* (*HUD*, daftar pemain, ikon *equipment*, *ammo*, *Objective*, *Cure*, *repair count*) dibangun ulang dari *replicated state* dan *asset* `ItemData`. Karena *widget* dapat terbentuk sebelum maupun sesudah data *replication* atau *icon* selesai dimuat, pengujian UI memeriksa inisialisasi nilai awal (termasuk tanpa perlu melakukan *swap* senjata terlebih dahulu) serta kelengkapan ikon setelah *asset* siap.

## 3.6 Klasifikasi Data *Checkpoint*, Metadata *Backend*, dan Data *Reset*

Untuk menghindari ambiguitas evaluasi, sistem memisahkan secara jelas tiga kategori data pada Tabel 3.4: (1) *checkpoint gameplay* di `FRecoveryCheckpoint`, (2) metadata koordinasi pada dokumen Firestore di *backend*, dan (3) data *runtime* yang sengaja dimulai ulang (*reset*).

Khusus pada sisi *backend*, perlu ditegaskan bahwa daftar **`participantIds`** (daftar seluruh anggota *match* yang pernah masuk *checkpoint*) **terpisah dari daftar `players[]` (isi *inventory* dan statistik) pada *checkpoint* terbaru**. Apabila seorang pemain mengalami *crash* lalu *checkpoint* baru berhasil disimpan saat pemain tersebut tidak hadir, `participantIds` tetap mempertahankan identitasnya sehingga ia masih diizinkan mengakses *match*, namun *checkpoint* terbaru hanya berisi `players[]` yang hadir saat *capture* tersebut—sehingga diizinkan kembali (*resume*) tidak otomatis mengembalikan *item* lamanya bila *checkpoint* baru sudah menggantikan daftar pemain.

*Tabel 3.4 Klasifikasi Data Checkpoint, Metadata Backend, dan Data yang Direset.*

| Kategori | Kelompok | Data yang Disimpan | Kebijakan Setelah *Recovery* |
| --- | --- | --- | --- |
| *Checkpoint Gameplay* | *Match Metadata* | `MatchId`, `CheckpointVersion`, `LevelIndex` | Memuat `GameplayMap[LevelIndex]` pada *match* yang sama. |
| *Checkpoint Gameplay* | Data Pemain (`players[]`) | `PlayerId`, `Inventory` (`SlotID`, `ItemDataPath`, `Amount`, `SavedAmmo`), `EquippedSlots`, `ActiveSlot`, `LastPosition`, `AccumulatedStats`, `PlayerCustomFaceIndex` | Dicocokkan lewat `PlayerId`; mengganti *default loadout*, posisi, wajah, dan statistik avatar baru; menahan +1 *repair tool*. |
| *Checkpoint Gameplay* | *Objective* | `ObjectiveDataPath`, `CurrentTaskIndex`, `Status`, `ConditionProgress` | Melanjutkan *task* & *progress*; *replay* *task actions* `0..SavedTaskIndex` secara terurut tanpa menggandakan *progress*. |
| *Checkpoint Gameplay* | *Cure* & *Dock* | `State`, `Transform`, `CurrentHealth`, `CarrierPlayerId`, `DockActorName`, `DockComponentName`, `bDockTimerActive`, `DockTimeRemaining` | Memulihkan *Cure* & *dock*; pembawa absen dialihkan ke `Ground`; *timer* baru dimulai dari sisa waktu (tidak berkurang selama di *Lobby*). |
| Metadata *Backend* | Keanggotaan & Kepergian | `participantIds`, `departedPlayerIds`, `preferredBackupId` | Mengatur hak akses (403 untuk non-anggota / pemain *Leave*) dan prioritas *grace period* 4 detik. |
| Metadata *Backend* | Koordinasi *Host* & *Expiry* | `hostPlayerId`, `hostToken`, `hostAttempt`, `hostSessionId`, `hostLeaseUntil`, `expiresAt` | Memastikan satu *host* aktif (transaksi atomik, *lease* 30 dtk) dan kedaluwarsa inaktivitas 24 jam. |
| Data Direset | Kondisi Pemain Sementara | *Health* pemain, *Downed*/*Dead*, *bleed-out*, *spectating* | Kembali ke status *Alive* baru. |
| Data Direset | Dunia & Presentasi | *Enemy*/*crowd*, *world items* di tanah, *projectile*, *VFX*, *SFX*, *widget* lama | Dibentuk ulang oleh *level*, *spawner* *task actions*, dan *replicated state*. |

### 3.6.1 *Identity* dan Referensi yang Dibangun Kembali

`PlayerId` mencocokkan data *per-player*, `SlotID` menjaga relasi *inventory*–*equipment*, *soft object path* memuat ulang `UItemDataAsset` dan `UObjectiveDataAsset`, serta `DockActorName` + `DockComponentName` menemukan kembali *dock* pada *World* baru. Karena penanda *dock* bergantung pada *level*, seluruh peserta dalam satu *match* harus menjalankan *build* yang sama.

### 3.6.2 Posisi Pemain dan Waktu *Timer*

`LastPosition` diambil dari `GetActorTransform()` avatar di *server* saat *capture* (bukan setiap *frame*). `DockTimeRemaining` disimpan sebagai sisa detik pada saat *capture*; waktu menunggu di *Main Menu* atau *recovery Lobby* tidak mengurangi sisa waktu tersebut. Setelah *gameplay* dipulihkan, *replacement host* memulai *timer* baru dari `DockTimeRemaining` sehingga penyelesaian *timer* hanya terjadi satu kali.

### 3.6.3 Data di Luar Cakupan

*Enemy*/*crowd*, *projectile*, *world pickup* di tanah, efek sementara, serta status *Downed*/*Dead*/*spectating* berada di luar cakupan *checkpoint* dan sengaja dibuat ulang. Pembedaan ini penting agar *reset* terencana tidak dicatat sebagai *state mismatch* saat evaluasi.

## 3.7 *Capture*, *Versioning*, dan Distribusi *Backup*

*Capture* selalu dilakukan oleh *listen host* dari *authoritative state* melalui `AGameplayMode::CaptureAndSendCheckpoint()`. Sebelum mengganti `CurrentCheckpoint`, `URecoverySubsystem::CaptureCheckpoint()` membangun objek `NewCheckpoint` secara utuh dan memvalidasi bahwa seluruh pemain memiliki *PlayerState*/*Pawn*/*component* valid, definisi *Objective* tersedia, dan `ACureActor` valid. Apabila salah satu sumber wajib belum siap, *capture* dibatalkan dan *checkpoint* valid sebelumnya tetap dipertahankan.

*Gambar 3.8. Alur capture, versioning, unggah ke backend, dan pengiriman local backup.*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryTextColor': '#111111', 'primaryBorderColor': '#555555', 'lineColor': '#555555', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'mainBkg': '#ffffff', 'nodeBorder': '#555555', 'clusterBkg': '#ffffff', 'clusterBorder': '#777777', 'edgeLabelBackground': '#ffffff', 'fontFamily': 'Arial, sans-serif'}}}%%
flowchart TD
    TR["Trigger Capture<br/>(Gameplay Start / Task Changed /<br/>New Player Ready / Logout)"] --> G{"RestorePending<br/>== false?"}
    G -->|"Tidak (masih restore)"| SKIP["Tolak capture agar tidak<br/>menimpa checkpoint lama"]
    G -->|"Ya"| CAP["CaptureCheckpoint()<br/>Validasi Pemain, Objective, Cure"]
    CAP -->|"Gagal validasi"| KEEP["Pertahankan checkpoint lama"]
    CAP -->|"Berhasil (Version + 1)"| SEL["SelectBackupHost()<br/>(Client slot terendah)"]
    SEL --> UP["HTTP PUT /matches/{id}/checkpoint<br/>(Headers: Player, Token, Attempt, Preferred)"]
    SEL --> RPC1["Client RPC: Kirim Checkpoint<br/>ke Preferred Backup"]
    SEL --> RPC2["Client RPC: Kirim BackupId, MatchId,<br/>LocalAttempt ke semua Client"]
    UP -->|"HTTP 200 (saved)"| RENEW["Aktifkan Renew Lease tiap 5 dtk<br/>& perbarui expiresAt +24 jam"]
    UP -->|"Upload pertama ConnectionError"| LOC["Beralih ke LocalRecoveryAttempt<br/>(Mode Lokal)"]
```

### 3.7.1 Pemicu *Capture* yang Terhubung

Pada implementasi Carnifall, terdapat **empat pemicu *capture*** yang aktif terhubung:
1. **Awal kesiapan *gameplay*** (`AGameplayMode::CheckGameplayStateReady`): setelah seluruh pemain siap (dan setelah *restoration* bila sesi pemulihan), jika `CheckpointVersion` belum naik akibat dimulainya *task* pertama.
2. **Perubahan *current task*** (`AGameplayGameState::HandleCurrentTaskChanged` yang terikat pada `UObjectiveManagerComponent::OnCurrentTaskChanged`). Penting dicatat bahwa perubahan *progress* kondisi di dalam *task* yang sama **tidak** otomatis memicu *capture* baru.
3. **Kesiapan pemain baru / *late join*** (`AGameplayMode::HandleNewPlayerStateReady` -> `QueuePlayerRosterCheckpoint` pada *tick* berikutnya).
4. **Pemain keluar (*Logout*)** (`AGameplayMode::Logout` -> `QueuePlayerRosterCheckpoint`, disertai pemilihan ulang *backup host* seketika jika yang keluar adalah *backup host* terpilih).

### 3.7.2 *Versioning*, *Idempotency*, dan *In-Flight Upload*

Setiap *capture* menaikkan `CheckpointVersion` secara monotonik (`1, 2, 3, ...`). Pada `CheckpointController::UpdateMatchCheckpoint`:
- Permintaan dengan *host* kredensial kedaluwarsa atau `hostAttempt` lama ditolak (**HTTP 409**).
- Permintaan dengan `checkpointVersion < savedVersion` ditolak (**HTTP 409**) sehingga data tidak pernah mundur ke versi lama.
- Permintaan ulang dengan `checkpointVersion == savedVersion` mengembalikan **HTTP 200 (`already_saved`)** secara idempoten tanpa menggandakan dokumen dan tanpa memperpanjang `expiresAt`.
- Hanya simpanan pertama atau versi yang benar-benar lebih baru (`checkpointVersion > savedVersion`) yang ditulis ke Firestore dan memperbarui `expiresAt` menjadi +24 jam.

Karena pengiriman HTTP bersifat asinkron, pemanggilan `UploadCurrentCheckpoint()` tidak berarti data sudah mendarat di *database*. Jika *upload* masih berjalan (*in-flight*), *capture* berikutnya diantrekan (`bBackendUploadQueued = true`). Apabila *host* mengalami *crash* tepat saat unggahan versi $v+1$ masih di perjalanan, pemulihan menggunakan salinan terakhir yang sudah berhasil mendarat (versi $v$ di *backend* atau *cache* lokal yang lebih baru), dan selisih perubahan pada versi $v+1$ dicatat sebagai *rollback* terencana.

### 3.7.3 Pemilihan *Preferred Backup* dan Pengiriman Lokal

`URecoverySubsystem::SelectBackupHost()` memilih *client* jarak jauh (bukan *host* lokal dan bukan *controller* yang sedang keluar) dengan `PlayerSlot` valid terendah. *Host* mengirim salinan penuh `FRecoveryCheckpoint` melalui *Client RPC* hanya ke *preferred backup* tersebut sebagai *local cache* (berguna untuk *cache fallback* maupun mode lokal), serta mengirim `MatchId`, `BackupHostNetId`, dan `LocalRecoveryAttempt` ke seluruh *client*.

## 3.8 Koordinasi *Host Selection*, *Replacement Session*, *Cancel*, *Resume*, dan *Cleanup*

Berbeda dari rancangan awal yang hanya mengizinkan satu *preselected backup* memulai pemulihan, pada mode utama berbasis *backend*, **siapa pun *survivor* sah yang memenangkan transaksi `POST /matches/{matchId}/host/claim`** berhak mengunduh *checkpoint* dan membentuk *replacement session*. *Preferred backup* hanya memperoleh jendela prioritas **4 detik** setelah *lease* *host* sebelumnya habis; bila *preferred backup* juga *crash* atau tidak merespons, *survivor* lain dapat langsung mengambil alih setelah 4 detik tersebut.

*Gambar 3.9. Alur permintaan (claim), perpanjangan (renew), dan pelepasan (release) izin host.*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryTextColor': '#111111', 'primaryBorderColor': '#555555', 'lineColor': '#555555', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'mainBkg': '#ffffff', 'nodeBorder': '#555555', 'clusterBkg': '#ffffff', 'clusterBorder': '#777777', 'edgeLabelBackground': '#ffffff', 'fontFamily': 'Arial, sans-serif'}}}%%
flowchart TD
    D["Client kehilangan koneksi -> L_MainMenu<br/>DestroySessionForRecovery()"] --> P["Polling POST /host/claim tiap 2 dtk<br/>(State: RequestingPermission)"]
    P --> TX["Transaksi Atomik Firestore"]
    TX -->|"Lease lama aktif / Grace 4 dtk"| DENY["granted = false<br/>Kembalikan hostAttempt & sessionId aktif"]
    TX -->|"Lease habis & berhak"| WIN["granted = true<br/>Terbitkan HostAttempt baru + Lease 30 dtk<br/>Perbarui expiresAt +24 jam"]
    WIN --> REN["Mulai Timer POST /host/renew tiap 5 dtk"]
    WIN --> DL["State: LoadingCheckpoint<br/>HTTP GET /matches/{id}/checkpoint"]
    DL -->|"Gagal / Cancel"| REL["POST /host/release (dengan Attempt)<br/>Hentikan renewal"]
    DL -->|"Sukses / Cache valid"| CR["State: CreatingSession"]
    DENY -->|"SessionId kosong / expired"| P
    DENY -->|"SessionId terbit & lease valid"| SR["State: Searching"]
```

*Gambar 3.10. Alur publikasi kesiapan session dan proses find/join ke replacement Lobby.*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryTextColor': '#111111', 'primaryBorderColor': '#555555', 'lineColor': '#555555', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'mainBkg': '#ffffff', 'nodeBorder': '#555555', 'clusterBkg': '#ffffff', 'clusterBorder': '#777777', 'edgeLabelBackground': '#ffffff', 'fontFamily': 'Arial, sans-serif'}}}%%
flowchart LR
    W["Host Pemenang<br/>CreateRecoverySession()"] --> L["Muat L_Lobby<br/>(bReplacementLobbyLoaded = true)"]
    L --> PUB["POST /host/renew + sessionId<br/>(Publikasi Kesiapan Session)"]
    PUB --> F["Survivor Lain<br/>Terima Attempt & SessionId via /claim"]
    F --> FIND["FindRecoverySession()<br/>Filter: Recovery, MatchId, Attempt, SessionId"]
    FIND --> JOIN["State: Joining -> JoinSession()"]
    JOIN -->|"Sukses muat L_Lobby"| COMP["State: Completed di Recovery Lobby"]
    JOIN -->|"Gagal join"| RETRY["Kembali ke RequestingPermission<br/>(sampai batas timeout 120 dtk)"]
```

*Gambar 3.11. Alur pembatalan (Cancel) dan batas waktu (Timeout 120 detik).*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryTextColor': '#111111', 'primaryBorderColor': '#555555', 'lineColor': '#555555', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'mainBkg': '#ffffff', 'nodeBorder': '#555555', 'clusterBkg': '#ffffff', 'clusterBorder': '#777777', 'edgeLabelBackground': '#ffffff', 'fontFamily': 'Arial, sans-serif'}}}%%
flowchart TD
    S["Recovery Aktif<br/>(Timer Timeout 120 detik berjalan)"] --> C{"User menekan Cancel?"}
    C -->|"State: RequestingPermission /<br/>LoadingCheckpoint / Searching"| STOP["CancelSessionRecoverySearch()<br/>Batalkan HTTP & Find, Release Lease,<br/>PreventPendingRecoveryJoinTravel()"]
    C -->|"State: CreatingSession / Joining"| NO["Cancel tidak ditawarkan<br/>(tunggu hasil operasi online)"]
    STOP --> END1["State: Cancelled<br/>Kontrol Main Menu kembali"]
    S -->|"Melewati 120 detik"| TO["HandleSessionRecoverySearchTimeout()<br/>Hentikan semua request & release lease"]
    TO --> END2["State: TimedOut<br/>Kontrol Main Menu kembali"]
```

*Gambar 3.12. Alur startup unfinished-match lookup dan Resume / Not Now.*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryTextColor': '#111111', 'primaryBorderColor': '#555555', 'lineColor': '#555555', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'mainBkg': '#ffffff', 'nodeBorder': '#555555', 'clusterBkg': '#ffffff', 'clusterBorder': '#777777', 'edgeLabelBackground': '#ffffff', 'fontFamily': 'Arial, sans-serif'}}}%%
flowchart TD
    ST["Main Menu Siap"] --> ID{"Identitas Steam<br/>tersedia?"}
    ID -->|"Tidak (NULL/LAN normal)"| SKIP["Lewati lookup lintas-restart"]
    ID -->|"Ya"| GET["GET /players/{playerId}/unfinished-match"]
    GET -->|"204 No Content / Expired / Departed"| NONE["Tidak ada popup"]
    GET -->|"200 OK (MatchId terbaru)"| POP["Tampilkan Popup: Resume / Not Now"]
    POP -->|"Not Now"| DIS["DismissUnfinishedMatch()<br/>Save di backend tetap utuh"]
    POP -->|"Resume"| RES["ResumeUnfinishedMatch()<br/>Masuk alur Claim / Join yang sama"]
    POP -->|"User Create/Join sesi normal"| IGN["Batalkan lookup & tutup popup;<br/>balasan telat diabaikan"]
```

*Gambar 3.13. Alur Intentional Leave, penghapusan saat Game Over, dan pembersihan kedaluwarsa 24 jam.*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryTextColor': '#111111', 'primaryBorderColor': '#555555', 'lineColor': '#555555', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'mainBkg': '#ffffff', 'nodeBorder': '#555555', 'clusterBkg': '#ffffff', 'clusterBorder': '#777777', 'edgeLabelBackground': '#ffffff', 'fontFamily': 'Arial, sans-serif'}}}%%
flowchart TD
    LV["Pemain menekan Leave"] --> PL["POST /matches/{id}/leave"]
    PL --> ALL{"Semua participantIds<br/>sudah departed?"}
    ALL -->|"Ya"| DEL1["Hapus dokumen match di Firestore"]
    ALL -->|"Tidak"| UPD["Tambah ke departedPlayerIds;<br/>jika host, lepas lease segera"]

    GO["Transisi Game Over"] --> WAIT["Tunggu upload in-flight selesai"]
    WAIT --> DEL2["DELETE /matches/{id}<br/>(Header: HostToken & HostAttempt)"]

    EXP["Tidak ada aktivitas sah > 24 jam"] --> UNAV["Lookup/Claim/Load langsung<br/>menolak (MatchLifetime.IsUnavailable)"]
    UNAV --> WORK["ExpiredMatchCleanup (tiap 5 mnt)<br/>Cek ulang dalam transaksi -> Hapus"]
```

*Gambar 3.14. Perbandingan mode backend-managed dan jalur local recovery fallback.*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryTextColor': '#111111', 'primaryBorderColor': '#555555', 'lineColor': '#555555', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'mainBkg': '#ffffff', 'nodeBorder': '#555555', 'clusterBkg': '#ffffff', 'clusterBorder': '#777777', 'edgeLabelBackground': '#ffffff', 'fontFamily': 'Arial, sans-serif'}}}%%
flowchart TD
    F["Upload Checkpoint Pertama oleh Original Host"] --> OK{"Berhasil terhubung<br/>ke Backend?"}
    OK -->|"Ya (Backend-Managed)"| BM["Match terdaftar di Firestore"]
    BM --> BO{"Backend mati di tengah match?"}
    BO -->|"Ya"| HOLD["TIDAK beralih ke mode lokal;<br/>menunggu backend / timeout (cegah split-brain)"]
    BO -->|"Tidak"| NORM["Failover atomik lewat /host/claim"]
    OK -->|"Tidak (ConnectionError)"| LOC["Set LocalRecoveryAttempt<br/>Kirim ke semua client"]
    LOC --> LBK["Saat host crash: hanya Preferred Backup<br/>dengan local cache buat session lokal"]
```

### 3.8.1 Pembersihan *Session* Lama

Saat *client* kembali ke `L_MainMenu` akibat `ENetworkFailure::ConnectionLost`, `HandlePostMapLoadWithWorld` memanggil `USessionSubsystem::DestroySessionForRecovery()` terlebih dahulu sebelum meminta izin *host* atau mencari *session* pengganti, sehingga status *named session* lama tidak menghalangi operasi baru.

### 3.8.2 Penanda *Recovery Session*, `MatchId`, `Attempt`, dan `SessionId`

*Replacement session* diberi metadata `RECOVERY_SESSION = true`, `MATCH_ID`, dan `RECOVERY_ATTEMPT`. Pencarian *recovery* memeriksa kecocokan seluruh metadata tersebut plus `ExpectedSessionId` yang diumumkan oleh *backend* (selama *lease* belum kedaluwarsa), sehingga *session* dari *match* lain atau *attempt* lama yang sudah kedaluwarsa selalu ditolak.

### 3.8.3 *Find*, *Join*, dan *Travel* adalah Hasil Berbeda

Menemukan *session* pada daftar hasil pencarian belum membuktikan koneksi berhasil, dan *join* belum membuktikan *client* telah mencapai `L_Lobby`. `URecoverySubsystem` baru mengubah status ke `ESessionRecoveryState::Completed` setelah `HandlePostMapLoadWithWorld` memastikan `L_Lobby` benar-benar dimuat. Pada *host* pemenang, `SessionId` baru dipublikasikan ke *backend* melalui `RenewHostingPermission()` tepat setelah `L_Lobby` termuat agar *client* tidak mencoba bergabung sebelum *listen server* siap.

### 3.8.4 Persiapan di *Recovery Lobby*

Pemain tetap kembali melalui *recovery Lobby* dan menekan *ready*/*start* sebelum memasuki *level* *checkpoint*. Kapasitas *session* pemulihan ditetapkan menggunakan `FMath::Max(4, CurrentCheckpoint.Players.Num())`, sehingga sesi normal tetap berkapasitas 4 pemain sedangkan *stress test* 8–12 pemain otomatis membuka kapasitas yang mencukupi.

### 3.8.5 Mode Steam vs LAN, *Local Fallback*, dan Siklus Hidup *Match* (24 Jam)

Pada *Steam*, akun mempertahankan `PlayerId` yang sama lintas peluncuran sehingga `CheckForUnfinishedMatch()` dapat menawarkan *Resume* setelah semua aplikasi ditutup. Pada *Null/LAN*, identitas berubah antar-restart sehingga *startup lookup* normal tidak dijalankan. Apabila unggahan pertama gagal dengan `ConnectionError`, *original host* mengaktifkan `LocalRecoveryAttempt`; namun jika *backend* telah menerima *match*, kegagalan koneksi berikutnya tidak mengizinkan pemain mengambil alih peran *host* secara sepihak. Dokumen *match* di Firestore dipertahankan selama 24 jam sejak aktivitas sah terakhir (`expiresAt` diperbarui pada simpan *checkpoint* baru, *claim* disetujui, dan *renew* berhasil), segera tidak tersedia ketika kedaluwarsa, dan dihapus secara transaksional oleh `ExpiredMatchCleanup` setiap 5 menit (disertai pemeriksaan ulang di dalam transaksi agar *match* yang baru diperbarui secara bersamaan tetap selamat).

## 3.9 *Restoration* pada *Replacement Host*

*Restoration* dijalankan di dalam `AGameplayMode::CheckGameplayStateReady()` setelah seluruh `ExpectedPlayersInSession` melaporkan kesiapan dan seluruh *server pawn* selesai `BeginPlay`, mengikuti urutan ketat: **Pemain → Cure & Dock/Timer → Objective & Task Actions → Replication & Presentation UI**.

*Gambar 3.15. Urutan restoration pada replacement host hingga replication dan presentation UI.*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryTextColor': '#111111', 'primaryBorderColor': '#555555', 'lineColor': '#555555', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'mainBkg': '#ffffff', 'nodeBorder': '#555555', 'clusterBkg': '#ffffff', 'clusterBorder': '#777777', 'edgeLabelBackground': '#ffffff', 'fontFamily': 'Arial, sans-serif'}}}%%
flowchart TD
    R["CheckGameplayStateReady()<br/>Semua ExpectedPlayers & Pawns Siap"] --> P["1. RestorePlayerCheckpoint() per pemain<br/>Posisi, Inventory/SlotID, Equipment, Ammo,<br/>MarkLevelRepairChargeGranted, Stats, FaceIndex"]
    P --> C["2. RestoreWorldCheckpoint() -> Cure<br/>State, Transform, Health, Carrier / Fallback Ground"]
    C --> D["3. RestoreDockState()<br/>Occupancy & Timer baru dari DockTimeRemaining"]
    D --> O["4. RestoreObjectiveState()<br/>Unbind channel -> Set Task/Status/Progress -><br/>Replay TaskActions 0..SavedTaskIndex -> Rebind"]
    O --> CLR["5. bCheckpointRestorePending = false<br/>Broadcast OnAllPlayersGameplayStateReady"]
    CLR --> REP["6. Replication & Presentation UI<br/>Host -> Clients (HUD, Icons, Ammo, Objective, Cure)"]
```

### 3.9.1 *Restoration* Data Pemain

`URecoverySubsystem::RestorePlayerCheckpoint()` mencocokkan `PlayerId` dengan entri pada `CurrentCheckpoint.Players`, memindahkan avatar ke `LastPosition`, memulihkan seluruh `Inventory` (`SlotID`, `ItemData`, `Amount`, `SavedAmmo`) bersama `EquippedSlots` dan `ActiveSlot` (menggantikan *default loadout*), memanggil `CureRepairComponent->MarkLevelRepairChargeGranted()` agar tidak memberi +1 ganda, mengganti `AccumulatedStats`, serta menerapkan kembali `PlayerCustomFaceIndex` (`PlayerFaceIndex`) dan memaksa *net update* ke *client*.

### 3.9.2 *Restoration* *Cure* dan *Dock*

`RestoreWorldCheckpoint()` menemukan `ACureActor`, memeriksa pembawa bila status `Carried` (mengalihkan ke `Ground` bila pembawa absen), atau mencari `UCureDockComponent` berdasarkan `DockActorName` dan `DockComponentName` bila `Planted`. `CureActor->RestoreCureState()` dipanggil lebih dulu, diikuti `SavedDock->RestoreDockState()` yang menghitung *deadline* *timer* baru dari `DockTimeRemaining` tanpa memicu ulang *event plant* baru.

### 3.9.3 *Restoration* *Objective* dan *Task Actions*

`UObjectiveManagerComponent::RestoreObjectiveState()` memutus sementara *event channels* agar *replay* aksi dunia tidak memajukan *progress* secara ganda, menetapkan `CurrentTaskIndex`, `ObjectiveStatus`, dan `CurrentConditionProgress`, lalu untuk status `InProgress` menjalankan ulang *task actions* dari `Task 0` hingga `SavedTaskIndex`: seluruh `UTaskAction` pada tiap *task* diurutkan secara stabil berdasarkan *payload* (`IntegerValue` dari terkecil ke terbesar, atau `Boolean` `false` = 0 sebelum `true` = 1), memanggil `OnTaskStarted` untuk `0..SavedTaskIndex` dan `OnTaskSucceeded` hanya untuk `0..SavedTaskIndex - 1` (berhenti tepat di awal *saved task*), kemudian mengikat ulang *event channels* dan memancarkan *event* pembaruan.

### 3.9.4 *Replication* dan *Presentation* Sesudah *Restoration*

*Replacement host* tetap menjadi satu-satunya sumber *authoritative state*. *Client* menerima pembaruan melalui mekanisme *replication* standar Unreal Engine, dan *widget* membaca nilai awal maupun *event* pembaruan agar ikon *equipment*, *weapon resource*, jumlah *repair tool*, daftar pemain, *Objective*, dan *timer* *Cure* tampil sinkron pada semua layar.

## 3.10 Batas Operasional dan Risiko yang Diketahui

1. **Kuota *Firestore Spark* gratis:** Perpanjangan *lease* setiap 5 detik menghasilkan sekitar 720 permintaan/jam (±17.280 penulisan dalam 24 jam aktif per *match*), sementara batas gratis *Firestore Standard* adalah 50.000 pembacaan, 20.000 penulisan, dan 20.000 penghapusan per hari [21]. Pengujian massal perlu memantau penggunaan kuota dan hanya menjalankan *match* sesuai durasi uji.
2. **Model kepercayaan *trusted player ID*:** *Backend* tidak memverifikasi tiket akun Steam, sehingga sistem diposisikan sebagai *prototype* tugas akhir pada jaringan lokal/privat, bukan layanan publik yang tahan terhadap pemalsuan *ID* atau *cheating*.
3. **Kesenjangan `participantIds` dan *checkpoint* terbaru:** Pemain yang *crash* lalu tertinggal saat *checkpoint* baru tersimpan masih terdaftar pada `participantIds`, namun isi *item*/*stats* lamanya tidak lagi ada pada *checkpoint* terbaru tersebut.
4. **Keterbatasan *local recovery*:** Jika *backend* mati sejak *capture* pertama, *local recovery* bergantung pada satu *preferred backup* yang tetap hidup; jika *backup* tersebut ikut mati, *checkpoint* lokal tidak tersedia pada *client* lain.
5. **Keterbatasan uji satu komputer:** Menjalankan 8–12 proses game sekaligus pada satu PC berbagi CPU, GPU, RAM, dan *loopback* yang sama sehingga kejenuhan perangkat keras harus dicatat terpisah dari kegagalan algoritma *recovery*.

## 3.11 Rancangan Lingkungan Pengujian

Pengujian otomatis utama menggunakan *Development build* yang sama untuk seluruh *instance* pada OS Windows, dijalankan melalui `RunAutomationTests.cmd` (`Scripts/RunAutomationTests.ps1`) yang memanggil `RunUAT.bat RunUnreal` (Unreal Engine 5.6) bersama proyek otomasi C# `Carnifall.Automation.csproj` dan *backend* .NET 10 `CarnifallRecoveryBackend` yang terhubung ke *Cloud Firestore* (paket gratis *Spark* tanpa penagihan). Setiap *instance* berjalan sebagai proses terpisah pada *Online Subsystem Null* dan *LAN* (`IpNetDriver`, `ConnectionTimeout = 10 s`, `InitialConnectTimeout = 10 s`, jendela default 800×450; opsi `-Headless` tersedia untuk uji non-UI), dan diarahkan melalui `RecoveryHttpRelay` milik *node* Gauntlet agar seluruh lalu lintas HTTP, *overlap* izin *host*, serta *fault injection* terekam secara deterministik. Pengujian Steam lintas komputer direncanakan secara terpisah untuk membuktikan *discovery*, *invite*, dan stabilitas `PlayerId` lintas-restart.

*Gambar 3.16. Arsitektur lingkungan pengujian otomatis Gauntlet dengan RecoveryHttpRelay.*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryTextColor': '#111111', 'primaryBorderColor': '#555555', 'lineColor': '#555555', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'mainBkg': '#ffffff', 'nodeBorder': '#555555', 'clusterBkg': '#ffffff', 'clusterBorder': '#777777', 'edgeLabelBackground': '#ffffff', 'fontFamily': 'Arial, sans-serif'}}}%%
flowchart LR
    CMD["RunAutomationTests.cmd<br/>(52 Kelas Uji / 8 Suite)"] --> UAT["RunUAT RunUnreal<br/>(Gauntlet C# Runner)"]
    UAT --> P["Proses Carnifall.exe (P0..Pn)<br/>CarnifallRecoveryTestController"]
    P <-->|"status.json & command.json"| UAT
    P -->|"HTTP BackendBaseUrl"| REL["RecoveryHttpRelay<br/>(Cohort, Delay, Block, Audit Bytes)"]
    REL <-->|"HTTP API"| BE["CarnifallRecoveryBackend<br/>(.NET 10 -> Firestore)"]
    UAT --> EV["Artefak Saved/GauntletRecovery/<br/>results.json, state-checks.json,<br/>http.json, permissions-overlap.json,<br/>game-connections.json, system-load.json"]
```

*Tabel 3.5 Spesifikasi Lingkungan, Variabel, dan Kontrol Pengujian.*

| Kategori | Parameter / Variabel | Konfigurasi / Pengaturan |
| --- | --- | --- |
| Perangkat lunak | *Engine*, *build*, & *backend* | Unreal Engine 5.6 (`Carnifall` Win64 *Development*), `CarnifallRecoveryBackend` (.NET 10), *Cloud Firestore*. |
| Layanan jaringan | *Online Subsystem* & *NetDriver* | Utama: OSS `Null` + `IpNetDriver` LAN (`ConnectionTimeout = 10 s`). Tambahan: `OnlineSubsystemSteam` multi-PC. |
| Parameter waktu produksi | *Lease*, *renewal*, *grace*, *timeout* | `HostLeaseSeconds = 30 s`, *renewal* `5 s`, `PreferredHostGraceSeconds = 4 s`, *recovery timeout* `120 s`, *expiry* `24 jam` (tidak dipersingkat saat uji). |
| Batas *runner* | *Step timeout* & *MaxDuration* | `RecoveryStepTimeout = 180 s` (rentang 15–300 s); `MaxDuration = 300 s` (normal), `600 s` (recovery), `900 s` (*stress* 8–12 pemain). |
| Variasi peserta | Normal & *stress test* | Normal: 2, 3, dan 4 pemain. *Stress test*: 8, 10, dan 12 pemain (opsional 6 pemain); `FullRoomTest` tetap menguji batas 4 pemain. |
| Variasi jaringan | Emulasi *latency* & *packet loss* | Parameter `-PktLag <ms>` dan `-PktLoss <%>` (nilai awal *pilot*: 0 ms / 0%, serta profil uji 100 ms / 1% yang dibekukan sebelum pengulangan akhir). |
| Kontrol awal | *Level*, *loadout*, *Cure*, *Objective* | Dibentuk ulang deterministik setiap *run*; mutasi unik per pemain dilakukan sebelum *capture* acuan. |

### 3.11.1 Pembentukan *Test Oracle*

Sebelum penghentian *host*, *runner* menyimpan salinan dokumen *checkpoint* terakhir yang benar-benar diterima *backend* (atau *local cache* pada mode lokal) sebagai *test oracle*. Setelah kelompok menyelesaikan *recovery Lobby*, menekan *ready/start*, dan mencapai *gameplay* (`!RestorePending`), `RecoveryStateVerifier` membandingkan setiap bidang pada *oracle* terhadap *snapshot* state aktual pada *replacement host* **dan** *client* terhubung: `PlayerId`, `Inventory` (`SlotID`, jumlah, tanpa duplikasi *default item*), `EquippedSlots`, `ActiveSlot`, *ammo* aktif & tersimpan, `repairCharges`, lokasi/rotasi, `PlayerCustomFaceIndex`, `AccumulatedStats`, `LevelIndex`, `Objective` (`CurrentTaskIndex`, `Status`, `ConditionProgress`), serta `Cure` & `Dock` (termasuk aturan *fallback* pembawa absen → `Ground`). Pemeriksaan dicatat per item dalam `state-checks.json` (*expected*, *actual*, toleransi, `PASS`/`FAIL`/`NOT_CHECKED`).

### 3.11.2 Penentuan Selesai dan *Deadline Test*

Setiap *run* selesai ketika seluruh pemeriksaan wajib lulus atau ketika *step timeout* / `MaxDuration` tercapai. *Deadline* berasal dari *runner* untuk mencegah *hang* dan bukan pengganti *timeout* produksi 120 detik di `URecoverySubsystem`. *Run* yang melewati batas waktu wajib dicatat sebagai `FAIL`/`timeout` dalam penyebut evaluasi dan tidak boleh dibuang.

### 3.11.3 Jenis Injeksi Gangguan dan Pengaruh *Harness*

Setiap skenario menyatakan secara eksplisit jenis gangguan yang digunakan:
- **Penghentian proses nyata (*process kill*):** `IAppInstance.Kill()` pada *original host*, *preferred backup*, atau pemenang di batas fase (`Permission`, `Download`, `Creation`, `Publish`).
- **Injeksi putus koneksi *engine*:** `BroadcastNetworkFailure(ConnectionLost)` pada *client* terisolasi atau *follower* sesi basi (bukan pemutusan fisik *firewall* penuh; batas ini dicatat eksplisit).
- **Gangguan HTTP pada `RecoveryHttpRelay`:** penundaan *renewal*/*release*/*upload*, blokir HTTP 503, kegagalan unduhan, *cohort barrier* untuk klaim serempak, serta pemutusan koneksi TCP untuk *local fallback*.
- **Emulasi jaringan Unreal:** `-PktLag` dan `-PktLoss` pada paket *game*.

`CarnifallRecoveryTestController` hanya menulis berkas JSON lokal setiap 0,2 detik tanpa menambah *logger* pada setiap *RPC* *gameplay* dan hanya berjalan di luar *Shipping*. Lalu lintas HTTP menuju *backend* melalui *loopback relay* dipisahkan dari paket *game* Unreal pada laporan akhir.

## 3.12 Skenario Pengujian

Daftar pengujian diselaraskan dalam satu kesatuan antara **35 skenario konseptual (R01–R35)** dan **52 kelas Gauntlet C# aktual** yang seluruhnya dapat dieksekusi langsung melalui `RunAutomationTests.cmd` (dikelompokkan ke dalam suite `Normal`, `HostSelection`, `Restoration`, `Lifecycle`, dan `Stress`). Skenario nominal menguji pemulihan dalam cakupan, sedangkan skenario negatif menguji penolakan yang benar (misalnya HTTP 403/409, sesi *match* salah, atau *timeout*) dan dilaporkan terpisah dari *recovery success rate* nominal.

### 3.12.1 *Main Menu*, *Session*, dan *Lobby* (R01–R05)

- **R01** (*Main Menu* → *Lobby*, jumlah pemain & *PlayerState*): dijalankan oleh `CreateSessionTest`, `TwoPlayerJoin`, `FindJoinTest`, serta `RecoveryTwoPlayerSessionTest`–`RecoveryFourPlayerSessionTest`.
- **R02** (Pencarian *room code* salah): dijalankan oleh `WrongRoomCodeTest`; pemeriksaan penolakan pemain ke-5 pada batas normal 4 pemain dijalankan terpisah oleh `FullRoomTest`.
- **R03** (*Ready*/*unready* dan *start* tunggal): dijalankan oleh `ReadyToggleTest`.
- **R04** (*Normal travel* ke *gameplay*, *rejoin*, dan *delayed travel*): dijalankan oleh `AllReadyTravelTest`, `FourPlayerReadyTravelTest`, `LobbyRejoinTest`, `GameplayStartupTest`, dan `DelayedTravelTest`.
- **R05** (*Recovery Lobby* dengan urutan *reconnect* berbeda & pencocokan `PlayerId`): diverifikasi oleh `RecoveryEndToEndGameplayTest` dan `RecoveryPlayerStateRestorationTest`.

### 3.12.2 *Capture*, *Versioning*, dan Keberadaan *Backup* (R06–R10)

- **R06** (*Checkpoint* awal setelah *gameplay ready*): diverifikasi oleh `RecoveryCheckpointLifecycleTest` dan `RecoveryTwoPlayerSessionTest`–`RecoveryFourPlayerSessionTest`.
- **R07** (*Capture* otomatis saat `OnCurrentTaskChanged`, *late join*, dan *logout*): diverifikasi oleh `RecoveryCheckpointLifecycleTest`, `RecoveryObjectiveRestorationTest`, `RecoveryLateJoinCheckpointTest`, dan `RecoveryDepartedPlayerDataTest`.
- **R08** (*Rollback* terencana dalam *task* yang sama & *in-flight upload crash*): diverifikasi oleh `RecoveryCheckpointInFlightCrashTest`.
- **R09** (*Objective* `Inactive` sebelum mulai tetap sah disimpan/dipulihkan): diverifikasi oleh `RecoveryCheckpointLifecycleTest` dan `RecoveryObjectiveRestorationTest`.
- **R10** (Sumber *capture* belum siap, penolakan versi lama/duplikat/stagnan, serta larangan *capture* saat `bCheckpointRestorePending`): diverifikasi oleh `RecoveryCheckpointLifecycleTest` dan `RecoveryCheckpointVersioningTest`.

### 3.12.3 Kehilangan *Host*, Pemilihan *Host* Atomik, *Cancel*, *Timeout*, dan *Resume* (R11–R16)

- **R11** (*End-to-end failover* utama & *host* pemenang jatuh pada fase *Permission*/*Download*/*Creation*/*Publish*): dijalankan oleh `RecoveryHostFailoverTest`, `RecoverySimultaneousClaimsTest` (klaim serempak dengan *cohort barrier* dinamis), `RecoveryPreferredBackupUnavailableTest`, `RecoveryOneSurvivorTest`, `RecoveryWinnerAfterPermissionCrashTest`, `RecoveryWinnerDuringDownloadCrashTest`, `RecoveryWinnerDuringCreationCrashTest`, `RecoveryWinnerBeforeReadinessCrashTest`, dan `RecoveryEndToEndGameplayTest`.
- **R12** (*Match* terpisah, sesi basi kedaluwarsa, *isolated client*, dan penolakan *stranger*/non-anggota): dijalankan oleh `RecoverySeparateMatchesTest`, `RecoveryExpiredAttemptTest`, `RecoveryIsolatedClientTest`, dan `RecoverySessionAdmissionTest`.
- **R13** (*Cancel* pada `RequestingPermission`/`LoadingCheckpoint`/`Searching`, *timeout* nyata 120 detik, *stale callbacks*, serta *startup Resume/Not Now*): dijalankan oleh `RecoveryCancellationTest`, `RecoveryTimeoutTest`, `RecoveryStaleCallbacksTest`, dan `RecoveryStartupResumeTest`.
- **R14** (*Host* atau pemain melakukan *intentional leave* dibanding *crash*): dijalankan oleh `RecoveryDepartedPlayerDataTest` dan `RecoveryMatchLifecycleCleanupTest`.
- **R15** (Mode *backend* tidak tersedia sejak awal vs gangguan *backend* di tengah *match* vs *restart backend* vs *cache fallback*): dijalankan oleh `RecoveryBackendUnavailableAtStartTest`, `RecoveryBackendOutageDuringMatchTest`, `RecoveryBackendRestartTest`, dan `RecoveryCacheFallbackTest`.
- **R16** (Pemain terlambat bergabung & penghapusan/kedaluwarsa 24 jam): dijalankan oleh `RecoveryLateJoinCheckpointTest` dan `RecoveryMatchExpiryTest`.

### 3.12.4 *Restoration* *Inventory*, *Equipment*, *Weapons*, dan *Repair Tool* (R17–R20)

- **R17** (Dua *item* bertipe sama dengan `SlotID` berbeda): dijalankan oleh `RecoveryPlayerLoadoutRestorationTest`.
- **R18** (Jumlah *stack*, slot kosong, tanpa duplikasi *default loadout*, serta *repair tool* tanpa bonus +1 ganda pada *recovery* level sama): dijalankan oleh `RecoveryPlayerLoadoutRestorationTest` dan `RecoveryRepairToolRestorationTest`.
- **R19** (*Ammo* senjata aktif dan senjata tersimpan): dijalankan oleh `RecoveryPlayerLoadoutRestorationTest`.
- **R20** (Regresi operasional pasca-*restoration*: ganti slot, menembak, dan memakai *repair tool* hingga 0): dijalankan oleh `RecoveryPlayerLoadoutRestorationTest` dan `RecoveryRepairToolRestorationTest`.

### 3.12.5 *Restoration* *Objective*, *Cure*, dan *Dock* (R21–R26)

- **R21–R24** (*Cure* `Ground` + *health*, `Carried` oleh *survivor*, `Carried` oleh *host* absen → *fallback* `Ground`, dan `Planted` pada *dock* dengan sisa *timer* yang tidak berkurang saat di *Lobby*): dijalankan oleh `RecoveryCureDockRestorationTest`.
- **R25–R26** (*Objective* `CurrentTaskIndex`, `Status`, `ConditionProgress`, dan *replay* `TaskActions` terurut tanpa menggandakan *progress* atau ter-reset): dijalankan oleh `RecoveryObjectiveRestorationTest`.

### 3.12.6 Lokasi, Statistik, Wajah, dan *Presentation* UI (R27–R30)

- **R27–R28** (Posisi/rotasi pemain dalam toleransi, `PlayerCustomFaceIndex`, dan `AccumulatedStats` non-ganda pada *host* & *client*): dijalankan oleh `RecoveryPlayerStateRestorationTest`.
- **R29–R30** (Inisialisasi UI sebelum/sesudah data tiba, ikon *equipment*, *weapon resource* awal tanpa *swap*, serta bukti tangkapan layar PNG): dijalankan oleh `RecoveryUIInitializationTest`.

### 3.12.7 Siklus Lanjutan, *Cleanup*, dan Kondisi Jaringan (R31–R35)

- **R31–R32** (*Recovery* pada level lanjut dan *repeated failover* dengan verifikasi data *gameplay* setelah setiap pemulihan): dijalankan oleh `RecoveryRepeatedFailoverTest` dan `RecoveryRepairToolRestorationTest`.
- **R33** (*Game Over* menghapus *match* meski ada unggahan *in-flight*, *Play Again* memulai `MatchId` bersih): dijalankan oleh `RecoveryMatchLifecycleCleanupTest`.
- **R34** (Variasi jumlah pemain 2/3/4 serta profil *latency*/*packet loss* via `-PktLag` dan `-PktLoss`): dijalankan oleh `RunAutomationTests.cmd` pada kelas-kelas pemulihan utama.
- **R35** (Kegagalan saat *upload* sedang berlangsung): dijalankan oleh `RecoveryCheckpointInFlightCrashTest`.

### 3.12.8 Skenario *Stress Test* 8, 10, dan 12 Pemain

Untuk menguji batas kapasitas pemulihan pada mesin pengujian secara terpisah dari batas normal 4 pemain (`FullRoomTest`), ditambahkan tiga kelas *stress test* (`RecoveryEightPlayerStressTest`, `RecoveryTenPlayerStressTest`, dan `RecoveryTwelvePlayerStressTest`). Setiap *run* membuka kapasitas `MaxPlayers` sesuai jumlah peserta pada sesi awal maupun *recovery session*, memutasi data unik untuk setiap pemain, menghentikan *original host*, memverifikasi pemilihan satu *host* sah, kembalinya seluruh *survivor* yang diharapkan ke *recovery Lobby*, *ready/start* menuju *level* tersimpan, pemeriksaan *oracle* seluruh pemain, serta perekaman beban RAM/proses pada `system-load.json`. Laporan hanya menyatakan jumlah pemain yang benar-benar lulus uji pada mesin uji; jumlah yang tidak diuji tetap dinyatakan belum diketahui.

*Tabel 3.6 Ringkasan Pemetaan Skenario Pengujian (R01–R35 dan 52 Kelas Gauntlet).*

| Suite (`RunAutomationTests.cmd`) | Kode Konseptual | Jumlah Kelas | Kelas Gauntlet C# (`CarnifallTests.*`) | Bukti Utama |
| --- | --- | ---: | --- | --- |
| `Normal` | R01–R04 | 11 | `CreateSessionTest`, `TwoPlayerJoin`, `FindJoinTest`, `WrongRoomCodeTest`, `FullRoomTest`, `ReadyToggleTest`, `AllReadyTravelTest`, `FourPlayerReadyTravelTest`, `LobbyRejoinTest`, `GameplayStartupTest`, `DelayedTravelTest` | Alur dasar Main Menu, Lobby, batas 4 pemain, dan *travel* normal. |
| `HostSelection` | R01, R06, R11–R12, R32 | 15 | `RecoveryTwo/Three/FourPlayerSessionTest`, `RecoveryHostFailoverTest`, `RecoverySimultaneousClaimsTest`, `RecoveryPreferredBackupUnavailableTest`, `RecoveryOneSurvivorTest`, 4× `RecoveryWinner...CrashTest`, `RecoveryRepeatedFailoverTest`, `RecoveryIsolatedClientTest`, `RecoveryExpiredAttemptTest`, `RecoverySeparateMatchesTest` | Pemilihan *host* atomik, 0 *overlap lease*, *repeated failover* + cek state, sesi terpisah. |
| `Restoration` | R05, R17–R30 | 7 | `RecoveryEndToEndGameplayTest`, `RecoveryPlayerLoadoutRestorationTest`, `RecoveryObjectiveRestorationTest`, `RecoveryCureDockRestorationTest`, `RecoveryPlayerStateRestorationTest`, `RecoveryRepairToolRestorationTest`, `RecoveryUIInitializationTest` | Akurasi *restoration* penuh pada *host* & *client*, *mismatch*, regresi senjata/repair, PNG UI. |
| `Lifecycle` | R06–R16, R33, R35 | 16 | `RecoveryCheckpointLifecycleTest`, `RecoveryLateJoinCheckpointTest`, `RecoveryDepartedPlayerDataTest`, `RecoveryCheckpointVersioningTest`, `RecoveryCheckpointInFlightCrashTest`, `RecoveryCancellationTest`, `RecoveryTimeoutTest`, `RecoveryBackendUnavailableAtStartTest`, `RecoveryBackendOutageDuringMatchTest`, `RecoveryBackendRestartTest`, `RecoveryCacheFallbackTest`, `RecoveryMatchLifecycleCleanupTest`, `RecoveryMatchExpiryTest`, `RecoveryStaleCallbacksTest`, `RecoverySessionAdmissionTest`, `RecoveryStartupResumeTest` | *Versioning*, *in-flight rollback*, *Cancel*, *timeout* 120 dtk, mode lokal vs *outage*, *cleanup*, *expiry* 24 jam, *stale*, *admission*, *Resume*. |
| `Stress` | Ekstensi 7.8 | 3 | `RecoveryEightPlayerStressTest`, `RecoveryTenPlayerStressTest`, `RecoveryTwelvePlayerStressTest` | Batas kapasitas teruji 8, 10, dan 12 pemain + beban CPU/RAM PC. |

*Tabel 3.7 Konfigurasi Skenario Stress Test 4–12 Pemain.*

| Pemain Sebelum Crash | Komposisi Awal | Survivor Diharapkan | Tujuan Pengujian |
| ---: | --- | ---: | --- |
| 4 | 1 *host* + 3 *client* | 3 | Pembanding kapasitas normal Carnifall. |
| 6 *(opsional)* | 1 *host* + 5 *client* | 5 | Titik antara (bila diperlukan). |
| 8 | 1 *host* + 7 *client* | 7 | Pengujian beban besar tahap pertama (`RecoveryEightPlayerStressTest`). |
| 10 | 1 *host* + 9 *client* | 9 | Pengujian beban besar tahap kedua (`RecoveryTenPlayerStressTest`). |
| 12 | 1 *host* + 11 *client* | 11 | Pengujian beban besar tahap ketiga (`RecoveryTwelvePlayerStressTest`). |

## 3.13 Parameter Evaluasi

Setiap metrik memiliki unit pengamatan, rumus, dan penyebut (*denominator*) yang dibekukan sebelum eksperimen utama (dirangkum pada Tabel 3.8):

1. ***Recovery Success Rate* (3.13.1):** Persentase *run* nominal yang berhasil membentuk tepat satu *host* sah, mengumpulkan seluruh *survivor* wajib ke *recovery Lobby*, memuat *level* *checkpoint*, dan meluluskan seluruh pemeriksaan *state* wajib sebelum *deadline*:
   $$\text{Recovery Success Rate} = \frac{\text{Run Nominal Berhasil Penuh}}{\text{Total Run Nominal Sah}} \times 100\%$$
   Skenario negatif (misalnya penolakan 403/409 atau *timeout* yang disengaja) dilaporkan terpisah agar tidak mencampur penolakan sah dengan kegagalan *recovery*.
2. ***Reconnection Success Rate* (3.13.2):** Upaya *client* *survivor* (tidak menghitung *replacement host* terhadap dirinya sendiri) yang berhasil mencapai *recovery Lobby* dan memuat *level* dibagi seluruh upaya *reconnect* wajib dikalikan 100%.
3. ***Restoration Accuracy* dan *State Mismatch* (3.13.3):** Jumlah pemeriksaan *state* sesuai *oracle* dibagi seluruh pemeriksaan valid dikalikan 100% (dan *mismatch rate* = pemeriksaan gagal / pemeriksaan valid × 100%). Jika *run* berhenti sebelum *gameplay* dimuat, pemeriksaan dicatat `NOT_CHECKED` dan *run* tetap gagal. Kesalahan pada *state* wajib (seperti *inventory* atau *Objective*) menggagalkan *run* meskipun akurasi agregat tampak tinggi.
4. ***Recovery Time* (3.13.4):** Diukur menggunakan *monotonic clock* dan dipisahkan secara tegas menjadi: (a) waktu otomatis hingga *recovery Lobby* selesai & siap (`recoverySeconds`), (b) waktu tunggu tombol *ready/start* bila dilakukan manual, dan (c) waktu dari *ready/start* hingga *gameplay* dipulihkan dan tervalidasi (`gameplayRestorationSeconds`). Dilaporkan median, minimum, maksimum, jumlah *timeout*, jumlah *run*, serta persentil ke-95 bila jumlah pengulangan memadai.
5. ***Rollback* (3.13.5):** Kemajuan yang hilang sesudah *checkpoint* terakhir yang berhasil disimpan; *rollback* yang sesuai *trigger* bukan merupakan *mismatch*.
6. ***Bandwidth per Connection* dan *Recovery Overhead* (3.13.6):** Trafik *game* Unreal (`UNetConnection` *in/out bytes/sec* dan *Networking Insights*), trafik *backend* HTTP (`http.json`: **hanya menghitung *upstream request/response body bytes***, tidak mencakup *header* HTTP, *overhead* TCP/TLS, maupun trafik *database* Firestore), serta pemakaian kuota Firestore dilaporkan **secara terpisah** dan tidak pernah dijumlahkan ganda dari sisi pengirim dan penerima tautan yang sama.
7. ***Tested Player Limit* (3.13.7):** Jumlah pemain tertinggi yang benar-benar diuji dan memenuhi seluruh kriteria kelulusan pada mesin uji beserta profil CPU/RAM-nya.

*Tabel 3.8 Parameter Evaluasi dan Cara Pengukuran.*

| Parameter | Unit Pengamatan | Cara Ukur / Rumus |
| --- | --- | --- |
| *Recovery Success Rate* | *Run* nominal | *Run* lulus penuh ÷ total *run* nominal × 100% (negatif terpisah). |
| *Reconnection Success Rate* | Upaya *client* | *Client* berhasil kembali ÷ total *reconnect* wajib × 100%. |
| *Restoration Accuracy* | Pemeriksaan *state* | Cek `PASS` ÷ cek valid (`PASS` + `FAIL`) × 100%. |
| *State Mismatch* | Pemeriksaan *state* | Cek `FAIL` ÷ cek valid × 100% + daftar bidang gagal. |
| *Recovery Time* | Detik per tahap | Selisih *monotonic clock*: Lobby (`recoverySeconds`) terpisah dari Gameplay (`gameplayRestorationSeconds`). |
| *Rollback* | Versi / aksi hilang | Selisih perubahan sesudah versi *checkpoint* yang mendarat. |
| *Bandwidth & Overhead* | bps / *bytes* | `UNetConnection`/Insights (game), `http.json` (*body* HTTP), dan kuota Firestore dilaporkan terpisah; dibandingkan *recovery on/off*. |
| *Tested Player Limit* | Jumlah pemain | Jumlah tertinggi teruji yang lulus seluruh kriteria + log CPU/RAM. |

## 3.14 Pencatatan Bukti dan Pengolahan Data

Setiap eksekusi Gauntlet menyimpan satu folder bukti unik di `Saved/GauntletRecovery/<NamaTest>-<Timestamp>-<Id>/` (dan menyalinnya ke artefak Gauntlet `RecoveryEvidence/`). Data mentah JSON tersebut diolah menjadi berkas CSV/*spreadsheet*, tabel rekap, dan grafik tanpa mengubah angka mentah.

*Tabel 3.9 Isi Catatan Pengujian dan Artefak Evaluasi.*

| Berkas Artefak | Informasi yang Dicatat | Fungsi Evaluasi |
| --- | --- | --- |
| `results.json` | Status `PASS`/`FAIL`, `stepResults`, `recoverySeconds`, `gameplayRestorationSeconds`, ringkasan *state*, total *bytes* HTTP | Rekap per *run*, penyebut keberhasilan, dan durasi tiap tahap. |
| `state-checks.json` | Daftar cek per pemilik (`Category`, `Owner`, `Field`, `Expected`, `Actual`, `Tolerance`, `Status`) | Bukti *restoration accuracy* dan daftar *state mismatch*. |
| `http.json` | Setiap permintaan HTTP ke *backend* (*timestamp*, *method*, *path*, kode status, ukuran *body*, *granted*, *attempt*, *lease*) | Audit protokol *host selection* dan *overhead* HTTP. |
| `permissions-overlap.json` | Daftar interval izin *host* tumpang tindih (wajib kosong `[]`) | Bukti ketiadaan *host* ganda (*split-brain*). |
| `game-connections.json` & `system-load.json` | *In/out bytes/sec* per koneksi Unreal serta jumlah proses & RAM (pada *stress test*) | Analisis *bandwidth game* dan beban perangkat keras. |
| `requirements.json`, `parameters.json`, `failure-snapshot.json`, `*.png` | Kriteria lulus, versi *build*/parameter, kondisi saat gagal, dan tangkapan layar UI | Keterlacakan eksperimen, diagnosis kegagalan, dan bukti visual UI. |

*Gambar 3.17. Rancangan alur pencatatan dan penyajian bukti evaluasi.*

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryTextColor': '#111111', 'primaryBorderColor': '#555555', 'lineColor': '#555555', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'mainBkg': '#ffffff', 'nodeBorder': '#555555', 'clusterBkg': '#ffffff', 'clusterBorder': '#777777', 'edgeLabelBackground': '#ffffff', 'fontFamily': 'Arial, sans-serif'}}}%%
flowchart LR
    RUN["Eksekusi RunAutomationTests.cmd<br/>(Build & Parameter Tercatat)"] --> JSON["Artefak JSON & PNG Mentah<br/>(results, state-checks, http,<br/>permissions-overlap, system-load)"]
    JSON --> CSV["Agregasi CSV / Spreadsheet<br/>(Verifikasi ID Unik & Total)"]
    CSV --> REP["Tabel & Grafik Bab 4<br/>(Success Rate, Durasi per Tahap,<br/>Mismatch per Kelompok, Overhead, Stress)"]
```

## 3.15 Kriteria Keberhasilan dan Rencana Pengulangan

Kriteria kelulusan *run* nominal meliputi: tepat satu *host* sah (`permissions-overlap.json` kosong), seluruh *survivor* wajib mencapai *recovery Lobby* yang sama, memuat `LevelIndex` *checkpoint*, meluluskan seluruh cek wajib pada `state-checks.json` (toleransi awal *pilot* posisi ≤ 5 cm dan sisa *timer* ≤ 0,5–2,5 detik yang dibekukan sebelum seri utama), tanpa *crash* tak terencana, dan selesai sebelum *deadline*.

Pengujian dimulai dengan tahap *pilot* singkat untuk membekukan toleransi, profil *latency*/*loss*, dan prosedur. Setelah *build* dibekukan, pengulangan utama direncanakan (misalnya 20 pengulangan per konfigurasi inti sesuai kesepakatan pembimbing, menggunakan parameter `-Repeat` pada `RunAutomationTests.cmd`), sementara skenario khusus/negatif diulang minimal 5 kali atau lebih bila muncul *race condition*. Kedua dimensi—variasi 52 skenario dan jumlah pengulangannya—dilaporkan secara eksplisit.

### 3.15.1 Pembandingan dengan *Baseline* (*Recovery On* vs *Off*)

*Baseline* menggunakan *build* dan skenario *host crash* yang sama dengan mekanisme *recovery* dinonaktifkan (*recovery off*), sehingga dapat dibandingkan secara objektif apakah kelompok dapat melanjutkan *match*, data apa yang hilang tanpa *recovery*, serta berapa tambahan trafik/waktu yang timbul saat *recovery* diaktifkan (dan perbandingan mode *backend* vs mode *local* bila dievaluasi bersama).

### 3.15.2 Pengelompokan Kegagalan

Setiap kegagalan diklasifikasikan pada **tahap pertama yang gagal** (*capture*, *upload*/*backend*, deteksi, pembersihan *session*, *claim* izin *host*, unduh *checkpoint*, *create*, *search*/*join*, *travel*, *restoration* pemain, *restoration* dunia, atau *presentation* UI) serta membedakan kegagalan produk dari kegagalan *setup* lingkungan (seperti *crash* plugin pihak ketiga atau penghentian proses eksternal).

## 3.16 Validitas Evaluasi dan Arah Pengembangan

Ancaman validitas meliputi: keterbatasan eksekusi satu PC (berbagi CPU/RAM/loopback), perbedaan *Null LAN* terhadap *NAT traversal* dan *Steam internet*, ketepatan *oracle* (termasuk pembedaan *rollback* sah dari *mismatch*), pengaruh *harness* uji, dan konsistensi versi *build*. Setiap perbaikan *bug* menghasilkan penanda *build* baru sambil tetap menyimpan hasil kegagalan awal sebagai bukti transparansi evaluasi.

Arah pengembangan setelah tugas akhir ini mencakup autentikasi tiket akun Steam Web API untuk lingkungan publik, penyimpanan *health*/*life state*/*spectating*, penyimpanan data pemain yang absen lintas *checkpoint* baru, *hosting backend* terkelola di *cloud*, serta eksplorasi *seamless host migration* tanpa jeda *Lobby*.

---

# BAB 4 HASIL DAN PEMBAHASAN

*(Bagian ini akan diisi setelah seluruh eksekusi pengujian akhir pada build Development terbaru, pengulangan dengan `-Repeat`, perbandingan recovery on/off, dan stress test 8–12 pemain selesai dijalankan dan direkam oleh peneliti.)*

---

# BAB 5 KESIMPULAN DAN SARAN

*(Bagian ini akan disusun berdasarkan bukti terukur pada Bab 4 untuk menjawab kelima pertanyaan penelitian secara langsung serta memisahkan temuan teruji dari saran pengembangan lanjutan.)*

---

# DAFTAR PUSTAKA

[1] L. Vanhove, “The Host Migration Graveyard: A Feasibility Study in Co-op Games,” *tugas akhir sarjana* Digital Arts and Entertainment, Howest University of Applied Sciences, 2025.

[2] M. Vaz Salles, T. Cao, B. Sowell, A. Demers, J. Gehrke, C. Koch, dan W. White, “An Evaluation of Checkpoint Recovery for Massively Multiplayer Online Games,” *paper ilmiah*, *Proceedings of the VLDB Endowment*, vol. 2, no. 1, hlm. 1258–1269, 2009.

[3] P. Runeson dan M. Höst, “Guidelines for Conducting and Reporting Case Study Research in Software Engineering,” *paper ilmiah*, *Empirical Software Engineering*, vol. 14, no. 2, hlm. 131–164, 2009.

[4] T. Cao, M. Vaz Salles, B. Sowell, Y. Yue, A. Demers, J. Gehrke, dan W. White, “Fast Checkpoint Recovery Algorithms for Frequently Consistent Applications,” *paper ilmiah*, *Proceedings of the 2011 ACM SIGMOD International Conference on Management of Data*, hlm. 265–276, 2011.

[5] K. Zhang, B. Kemme, dan A. Denault, “Persistence in Massively Multiplayer Online Games,” *paper ilmiah*, *Proceedings of the 7th ACM SIGCOMM Workshop on Network and System Support for Games (NetGames)*, hlm. 53–58, 2008.

[6] J. S. Gilmore dan H. A. Engelbrecht, “A Survey of State Persistency in Peer-to-Peer Massively Multiplayer Online Games,” *paper ilmiah*, *IEEE Transactions on Parallel and Distributed Systems*, vol. 23, no. 5, hlm. 818–834, 2012.

[7] H. A. Engelbrecht dan J. S. Gilmore, “Pithos: Distributed Storage for Massive Multi-User Virtual Environments,” *paper ilmiah*, *ACM Transactions on Multimedia Computing, Communications, and Applications (TOMM)*, vol. 13, no. 3, artikel 31, hlm. 1–33, 2017.

[8] B. Knutsson, H. Lu, W. Xu, dan B. Hopkins, “Peer-to-Peer Support for Massively Multiplayer Games,” *paper ilmiah*, *IEEE INFOCOM 2004*, hlm. 96–107, 2004.

[9] S.-Y. Hu, S.-C. Chang, dan J.-R. Jiang, “Voronoi State Management for Peer-to-Peer Massively Multiplayer Online Games,” *paper ilmiah*, *Proceedings of the 5th IEEE Consumer Communications and Networking Conference (CCNC)*, hlm. 1134–1138, 2008.

[10] A. Yahyavi dan B. Kemme, “Peer-to-Peer Architectures for Massively Multiplayer Online Games: A Survey,” *paper ilmiah*, *ACM Computing Surveys*, vol. 46, no. 1, artikel 9, hlm. 1–51, 2013.

[11] F. Bertolotti, W. Cazzola, L. Favalli, D. Ostuni, dan L. Secco, “Netskip—A Novel Architecture for Consistent Multiplayer Videogame State,” *paper ilmiah*, *Journal of Computer Languages*, vol. 85, artikel 101370, 2025.

[12] F. Glinka, A. Ploss, S. Gorlatch, dan J. Müller-Iden, “High-Level Development of Multiserver Online Games,” *paper ilmiah*, *International Journal of Computer Games Technology*, vol. 2008, artikel 327387, hlm. 1–16, 2008.

[13] M. Buras, “Live Multiplayer Games—P2P & Host Migration, a Technical & Cost Analysis of Backend Infrastructures,” *presentasi industri*, Live Service Game Summit, 10 September 2024, transkrip diterbitkan oleh Edgegap, 2024.

[14] Photon, “Disconnect & Reconnect Sample,” *dokumentasi resmi* Photon Fusion 2, diakses 9 Oktober 2026.

[15] S. Norden dan K. Guo, “Support for Resilient Peer-to-Peer Gaming,” *paper ilmiah*, *Computer Networks*, vol. 51, no. 14, hlm. 4212–4233, 2007.

[16] J. Merrill, “Automated Testing for League of Legends,” *artikel teknis industri*, Riot Games Technology, 26 Februari 2016.

[17] Epic Games, *Gauntlet Automation Framework Overview in Unreal Engine*, *dokumentasi resmi* Unreal Engine versi 5.6, diakses 9 Oktober 2026.

[18] R. M. Branch, *Instructional Design: The ADDIE Approach*, *buku teks*. New York: Springer, 2009.

[19] Epic Games, *Networking Overview for Unreal Engine*, *dokumentasi resmi* Unreal Engine versi 5.6, diakses 9 Oktober 2026.

[20] Epic Games, *Networking Insights in Unreal Engine*, *dokumentasi resmi* Unreal Engine versi 5.6, diakses 9 Oktober 2026.

[21] Google Cloud / Firebase, *Cloud Firestore Transactions, Batched Writes, and Usage Quotas*, *dokumentasi resmi* Firebase Firestore, diakses 14 Desember 2026.

[22] R. Fielding, M. Nottingham, dan J. Reschke, “HTTP Semantics (RFC 9110),” *standar teknis resmi*, Internet Engineering Task Force (IETF), 2022.
