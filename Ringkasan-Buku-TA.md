# Perancangan Implementasi dan Evaluasi Sistem *Failover* dan *State Recovery* pada Game *Co-op* Carnifall Menggunakan Unreal Engine 5

Tora Sandhi Kamulian  
NRP 5223600013  
Program Studi Sarjana Terapan Teknologi Game  
Politeknik Elektronika Negeri Surabaya

Naskah ringkas ini mengembangkan isi [buku TA](<5223600013_Tora Sandhi Kamulian_11GT-A_Design, implement, and evaluate Failover and State Recovery.docx>). Bagian rancangan mengikuti cakupan DOCX saat ini. Hasil pengukuran belum dicantumkan.

## BAB 1 PENDAHULUAN

### 1.1 Latar Belakang

Carnifall adalah game *co-op* untuk maksimal empat pemain yang bekerja sama menyelesaikan *objective* dalam beberapa level. Permainan menggunakan model *listen server*: satu pemain menjadi *host* yang menjalankan server sekaligus bermain, sedangkan pemain lain terhubung sebagai *client*. Server menentukan hasil tindakan, seperti perubahan jumlah item, penggunaan ammo, dan perkembangan *objective*.

Ketergantungan pada komputer *host* menimbulkan masalah ketika aplikasi *host* berhenti atau koneksinya terputus. Pemain lain kehilangan server yang menjalankan permainan bersama. Membuat *session* baru saja belum cukup untuk melanjutkan permainan, karena server baru perlu mengetahui level, item, statistik, dan perkembangan *objective* sebelumnya.

Data kondisi permainan disebut *game state*. Selama koneksi berjalan, server mengirim perubahan *game state* melalui *replication*. Salinan yang diterima *client* digunakan untuk menjalankan tampilan dan perilaku permainan lokal. Data tersebut dapat berada pada objek yang dihancurkan ketika level atau koneksi berakhir. Karena itu, *replication* perlu dilengkapi penyimpanan data yang memang disiapkan untuk *recovery*.

Penelitian ini menggunakan *checkpoint*, yaitu salinan data pada titik tertentu dalam permainan. Ketika *host* hilang, pemain yang menjadi *replacement host* membentuk *session* baru. Pemain lain bergabung kembali, kemudian *game state* diterapkan dari *checkpoint*. Pengalihan peran *host* disebut *failover*, sedangkan penerapan kembali data disebut *state restoration*.

Pemulihan menerima jeda dan *rollback*, yaitu kembalinya kondisi permainan ke *checkpoint*. Perubahan sesudah *checkpoint* dapat hilang. Contohnya, ammo yang digunakan setelah *checkpoint* dapat kembali ke jumlah sebelumnya. Hasil tersebut dinilai berdasarkan kebijakan *checkpoint*, sehingga acuan pemeriksaan harus jelas.

Kontribusi penelitian adalah integrasi dan evaluasi mekanisme tersebut pada sistem Carnifall. Pembuktiannya mencakup kemampuan membentuk layanan pengganti, menghubungkan pemain kembali, dan mempertahankan hubungan data yang diperlukan untuk melanjutkan permainan.

### 1.2 Permasalahan

1. Bagaimana pemain yang tersisa dapat melanjutkan *match* Carnifall setelah *host disconnect*?
2. *Game state* apa saja yang perlu disimpan dalam *checkpoint* agar *progress* pemain dan *match* dapat dipulihkan?
3. Mekanisme apa yang diperlukan untuk memilih *replacement host* ketika beberapa pemain mencoba melakukan *recovery* pada *match* yang sama?
4. Apakah *restoration* pada *replacement session* menghasilkan *game state* yang sesuai dengan *checkpoint* terakhir?
5. Berapa *recovery success rate*, *recovery time*, dan *network overhead* pada skenario yang diuji?

### 1.3 Tujuan

1. Mengembangkan alur *failover* agar pemain dapat membentuk dan bergabung kembali ke *replacement session* setelah *host disconnect*.
2. Menentukan cakupan *game state* yang disimpan dalam *checkpoint* beserta kebijakan penyimpanannya.
3. Menerapkan *host selection* untuk mengoordinasikan upaya *recovery* dari beberapa pemain.
4. Mengimplementasikan *state restoration* pada *replacement session* dan memeriksa kesesuaiannya dengan *checkpoint*.
5. Mengukur *recovery success rate*, *recovery time*, dan *network overhead* melalui skenario pengujian yang dapat diulang.

### 1.4 Manfaat

Pemain mendapat kesempatan melanjutkan *match* dari *checkpoint* setelah kehilangan *host*. Developer memperoleh pembagian tanggung jawab yang menjelaskan sumber data, saat penyimpanan, dan tujuan penerapannya kembali. Evaluasi menghasilkan bukti mengenai kondisi saat *recovery* berhasil maupun gagal, sehingga batas sistem dapat dijelaskan kepada pengembang lain.

### 1.5 Batasan Penelitian

Rancangan dalam DOCX menggunakan Unreal Engine 5.6 dan *listen server* untuk maksimal empat pemain. Pemulihan melalui *replacement session* dan Lobby memperbolehkan jeda serta *rollback*. Kelanjutan persis pada setiap *frame* sebelum kegagalan tidak menjadi target.

*Checkpoint* mencakup data pemain dan objek penting yang ditentukan dalam rancangan. Seluruh *enemy*, efek sementara, dan detail dunia tidak disimpan sebagai salinan lengkap. Pengujian utama menggunakan Online Subsystem Null dan LAN; pengujian Steam memerlukan bukti tersendiri.

Cakupan penyimpanan yang tertulis dalam DOCX masih memakai *memory* satu *backup host* yang aplikasinya tetap berjalan. Pemulihan setelah seluruh aplikasi ditutup dan mekanisme backend/database belum menjadi bagian dari cakupan naskah tersebut. Perbedaan ini perlu diselaraskan sebelum buku final menyatakan cakupan sistem yang sudah dikembangkan lebih lanjut.

## BAB 2 KAJIAN PUSTAKA DAN LANDASAN TEORI

### 2.1 Penelitian yang Berkaitan

Vaz Salles dan rekan membahas *checkpoint recovery* untuk game multiplayer berskala besar [1]. Persoalan yang berkaitan dengan Carnifall adalah kebutuhan mempertahankan *state* sambil memperhatikan biaya pembuatan *checkpoint* dan proses *recovery*. Lingkungan MMO pada penelitian tersebut berbeda dari kelompok empat pemain yang menggunakan komputer pemain sebagai server.

Gilmore dan Engelbrecht membahas *state persistency* pada game multiplayer berbasis *peer-to-peer*, termasuk pihak yang menyimpan salinan data dan ketersediaannya [2]. Pada Carnifall, pemilihan tempat menyimpan *backup* menentukan jenis kegagalan yang dapat ditangani. Salinan pada satu komputer dapat membantu ketika *host* lama hilang, tetapi ikut hilang jika proses penyimpannya berhenti.

Kedua pembanding tersebut mendasari pemisahan antara data permainan aktif dan data untuk *recovery*. Penelitian Carnifall menerapkan pemisahan itu pada alur *session*, perpindahan level, dan hubungan data pemain dengan *objective*.

### 2.2 *Listen Server* dan *Authority*

Pada *listen server*, proses milik *host* menjalankan keputusan server sekaligus pemain lokal [3]. *Authority* menunjukkan pihak yang menentukan hasil sah permainan. Sebagai contoh, *client* meminta pengambilan item, kemudian server memeriksa dan mengubah *inventory*. Hasilnya dikirim kepada pemain yang perlu mengetahui perubahan tersebut.

Ketika satu *client* keluar, server masih dapat melayani pemain lain. Ketika *listen host* berhenti, seluruh kelompok kehilangan sumber keputusan. *Replacement host* harus menjalankan peran server dalam *session* baru dan memiliki data yang cukup untuk meneruskan *match*.

*Gambar 2.1. Tahapan failover, reconnection, dan restoration setelah host berhenti.*

```mermaid
flowchart TD
A["Host tidak tersedia"] --> B["Failover: host pengganti"]
    B --> C["Replacement session"]
    C --> D["Reconnection: pemain bergabung"]
    D --> E["Restoration: terapkan<br/>checkpoint"]
    E --> F["Gameplay dapat dilanjutkan"]
```

### 2.3 *Replication* dan *Backup*

*Replication* mengirim pembaruan *state* selama hubungan server dan *client* masih berjalan. *Remote Procedure Call* atau RPC mengirim pemanggilan fungsi melalui jaringan sesuai aturan kepemilikan dan arah pemanggilan Unreal Engine [3]. Keduanya digunakan dalam permainan aktif, tetapi keberadaannya belum menjamin data tetap tersedia setelah koneksi berakhir.

*Backup* memiliki tujuan penyimpanan yang berbeda. Data disalin ke tempat yang masa hidupnya sesuai kebutuhan *recovery*. Jika *inventory* aktif berada pada karakter yang akan dihancurkan saat level berganti, salinan *checkpoint* perlu disimpan di luar karakter tersebut. Setelah karakter baru terbentuk, salinan itu dapat digunakan untuk mengisi kembali datanya.

*Gambar 2.2. Salinan state pada peer backup sebagai sumber data bagi pengganti.*

```mermaid
flowchart TD
A["Pengelola state aktif"] -->|"Salinan state"| B["Peer backup"]
    A --> C["Pengelola aktif gagal"]
    C --> D["Pengganti memakai salinan<br/>tersedia"]
    B --> D
```

### 2.4 *Lifetime* Data dan *Player Identity*

*Lifetime* adalah rentang waktu suatu objek atau data tersedia. *World* Unreal Engine menampung level dan objek permainan. Actor dan component di dalamnya dapat berakhir ketika level ditutup. GameInstance tetap tersedia selama proses game berjalan, sehingga GameInstance subsystem dapat menyimpan data melewati pergantian level.

Masa hidup data juga menentukan batas pemulihan. Data dalam *memory* GameInstance hilang ketika proses aplikasi berhenti. *Persistent storage* mempertahankan data setelah proses ditutup, tetapi membutuhkan mekanisme penyimpanan dan pembacaan tambahan.

*Gambar 2.3. Perbandingan lifetime data dalam memory dan persistent storage.*

```mermaid
flowchart TD
A["Data recovery"] --> B["Memory GameInstance"]
    A --> C["Persistent storage"]
    B --> D["Bertahan saat level berganti"]
    D --> E["Hilang saat proses ditutup"]
    C --> F["Tetap tersedia setelah proses<br/>ditutup"]
```

Identitas pemain digunakan untuk mencocokkan data yang kembali. Nama tampilan dapat sama antarpemain, sedangkan urutan kedatangan dapat berubah. Karena itu, *inventory* tidak dipasangkan berdasarkan nama atau posisi dalam daftar. *Player identity* menjadi kunci pencocokan, sementara nama dan slot digunakan untuk tampilan.

### 2.5 *Checkpoint* dan Konsistensi Data

*Checkpoint* menyimpan kondisi pada titik yang dipilih. Isinya perlu mempertahankan hubungan antardata. Jika *objective* menunjukkan Cure sudah dipasang, *checkpoint* juga perlu menjelaskan kondisi Cure dan *dock* terkait. Mengembalikan *objective* tanpa objek yang sesuai dapat membuat tugas tampak selesai sementara dunia berada pada kondisi awal.

*Gambar 2.4. Hubungan data yang perlu konsisten dalam satu checkpoint.*

```mermaid
flowchart LR
A["Capture pada satu titik<br/>permainan"] --> B["Objective dan condition<br/>progress"]
    A --> C["Objek dan pembawanya"]
    A --> D["Proses dan sisa waktu"]
    B --> E["Hubungan state diperiksa<br/>bersama"]
    C --> E
    D --> E
```

*Match ID* mengenali rangkaian permainan yang sedang dipulihkan. Nomor versi *checkpoint* mengenali urutan pembaruan di dalam *match* tersebut. *Session* pengganti dapat memiliki identitas layanan yang berbeda, tetapi tetap dikaitkan dengan *match* yang sama. Pencocokan ini membantu pemain menemukan tujuan yang benar; identitas *match* sendiri tidak membuktikan identitas atau izin pemain.

### 2.6 Pengujian Otomatis

Gauntlet mengatur peluncuran proses game, peran, parameter, pemantauan, dan hasil pengujian [4]. *Test controller* di dalam game menjalankan tindakan serta pemeriksaan yang memahami aturan Carnifall. Contohnya, controller membuat *session*, menunggu pemain bergabung, lalu memeriksa apakah keduanya mencapai Lobby yang sama.

*Gambar 2.5. Hubungan konfigurasi Gauntlet dengan test controller di dalam game.*

```mermaid
flowchart TD
A["Gauntlet dan konfigurasi C#"] --> B["Luncurkan proses game"]
    B --> C["Test controller tiap proses"]
    C --> D["Jalankan aksi skenario"]
    D --> E["Baca state dan bandingkan<br/>acuan"]
    E --> F["Pass atau fail dan artefak<br/>hasil"]
```

Pemeriksaan membutuhkan *test oracle*, yaitu acuan hasil yang diharapkan. Untuk *recovery*, acuan diambil dari *checkpoint* yang tersedia sebelum kegagalan. Setelah *restoration*, controller membaca data aktif dan membandingkannya dengan acuan. Pengujian dilakukan per skenario dan kelompok data, sehingga tidak perlu menambahkan pencatatan keberhasilan pada setiap RPC.

Networking Insights digunakan untuk mengamati *traffic* per koneksi, arah, dan interval waktu [5]. Data tersebut menunjukkan biaya jaringan. Ketepatan isi *inventory* atau *objective* tetap diperiksa melalui pembacaan *state* oleh controller.

## BAB 3 METODOLOGI DAN RANCANGAN SISTEM

### 3.1 Metode Pengembangan

Penelitian mengadaptasi ADDIE, yaitu *Analysis*, *Design*, *Development*, *Implementation*, dan *Evaluation* [6]. Pada tahap *Analysis*, kebutuhan diturunkan dari dampak kehilangan *host* terhadap pemain dan data permainan. Tahap *Design* menentukan cakupan *checkpoint*, pemilik *backup*, pencarian *session* pengganti, dan urutan *restoration*.

Tahap *Development* menghasilkan mekanisme penyimpanan dan pemulihan. Pada tahap *Implementation*, mekanisme tersebut dihubungkan dengan kesiapan pemain dan perubahan *task* dalam Carnifall. Tahap *Evaluation* menguji alur lengkap, membandingkan hasil dengan *checkpoint*, dan mencatat biaya serta durasinya. Versi build dan prosedur dicatat agar hasil sebelum dan sesudah perbaikan dapat dibedakan.

*Gambar 3.1. Tahapan ADDIE untuk pengembangan dan evaluasi sistem recovery.*

```mermaid
flowchart TD
A["Analysis: kebutuhan recovery"] --> B["Design: alur dan cakupan data"]
    B --> C["Development: prototype"]
    C --> D["Implementation: integrasi<br/>gameplay"]
    D --> E["Evaluation: data pengujian"]
```

### 3.2 Alur Permainan Carnifall

Pada Main Menu, setiap aplikasi masih dapat berjalan sendiri. Pemain yang ingin menjadi *host* membuat *session*, kemudian pemain lain mencari dan bergabung. Setelah koneksi terbentuk, pemain masuk ke Lobby yang sama. Lobby menyimpan daftar peserta dan *ready state*. Ketika syarat *start* terpenuhi, server membawa kelompok ke level *gameplay*.

Dalam *gameplay*, pemain mengerjakan Objective, yaitu tujuan kelompok yang terdiri atas beberapa *task*. Pada alur Cure, pemain mengambil Cure, membawanya, dan memasangnya pada *dock*. Proses pada *dock* menggunakan timer dan berkaitan dengan penyelesaian Objective. Kelompok dapat berpindah ke level berikutnya sampai rangkaian permainan selesai, kemudian melihat hasil di Game Over.

*Gambar 3.2. Alur permainan normal dari Main Menu hingga Game Over.*

```mermaid
flowchart TD
A["Main Menu"] --> B["Create atau find dan join<br/>session"]
    B --> C["Lobby dan ready"]
    C --> D["Gameplay dan Objective"]
    D -->|"Level berikutnya"| D
    D --> E["Game Over"]
    E -->|"Play again"| C
    E -->|"Leave"| A
```

*Recovery* menggunakan Lobby untuk mengumpulkan pemain kembali. Pemain tetap menjalankan alur *ready* dan *start*. Level tujuan berasal dari *checkpoint*, sehingga kelompok dapat kembali ke level yang sedang dipulihkan.

### 3.3 Pembagian Tanggung Jawab

GameMode menjalankan keputusan pada server. GameState menyediakan data bersama yang dapat diterima *client*. PlayerState menyimpan data per pemain, sedangkan Character memiliki komponen avatar, seperti *Inventory*, *Equipment*, dan *Weapon*. PlayerController menyediakan jalur komunikasi serta koordinasi milik pemain.

RecoverySubsystem mengikuti masa hidup GameInstance pada setiap proses. Instance pada *host* lama menyimpan hasil pengambilan data, sedangkan instance pada *backup host* menyimpan salinan yang diterima. Dua subsystem dengan nama class yang sama pada dua aplikasi tetap memiliki *memory* masing-masing.

*Gambar 3.3. Sumber data yang dikumpulkan RecoverySubsystem menjadi checkpoint.*

```mermaid
flowchart LR
A["PlayerState: identity dan<br/>stats"] --> E["RecoverySubsystem"]
    B["Character: inventory equipment<br/>ammo"] --> E
    C["Objective Manager: task dan<br/>progress"] --> E
    D["Cure dan dock: state dan timer"] --> E
    E --> F["Checkpoint pemain dan dunia"]
```

| Bagian | Tanggung jawab dalam recovery |
| --- | --- |
| SessionSubsystem | Membuat, mencari, bergabung, dan menyelesaikan *session*. |
| GameFlowSubsystem | Mengarahkan perpindahan menuju Main Menu, Lobby, atau level tujuan. |
| RecoverySubsystem | Mengumpulkan *checkpoint*, menyimpan *backup*, dan mengoordinasikan pemulihan. |
| PlayerState dan komponen Character | Menjadi sumber data pemain dan tujuan penerapan kembali data. |
| ObjectiveManagerComponent | Menyediakan definisi Objective, *task* aktif, status, dan *progress*. |
| CureActor dan CureDockComponent | Menyediakan kondisi objek, hubungan pembawa/*dock*, dan timer. |
| UI lokal | Membaca hasil *restoration* dan memperbarui tampilan. |

Koordinasi antarsistem berada pada lapisan integrasi Carnifall. Feature module menyediakan operasi yang diperlukan, sehingga tanggung jawab menyimpan keseluruhan *checkpoint* tidak ditambahkan ke setiap sistem.

*Gambar 3.4. Pembagian lapisan modul. Arah panah menunjukkan dependency, bukan urutan loading.*

```mermaid
flowchart TD
A["Carnifall: integrasi game"] -->|"Menggunakan"| B["Feature modules"]
    B -->|"Menggunakan kontrak bersama"| C["CarnifallCore"]
    A -->|"Menggunakan"| C
```

### 3.4 Data *Checkpoint*

*Checkpoint* menyimpan nilai dan identitas yang dapat dipakai kembali setelah level dimuat. Referensi objek dari *world* lama tidak cukup, karena objek tujuan pada *world* baru merupakan instance yang berbeda.

| Kelompok data | Isi dan alasan penyimpanan |
| --- | --- |
| *Match* | *Match ID*, versi *checkpoint*, dan level tujuan untuk mengenali permainan serta titik pemulihannya. |
| Pemain | Identitas pemain, *inventory*, jumlah item, *equipment*, slot aktif, ammo, lokasi, dan statistik agar data kembali ke pemain yang tepat. |
| Objective | Definisi, *task* aktif, status, dan *condition progress* agar tujuan tidak dimulai ulang. |
| Cure | Kondisi, posisi, *health*, dan pembawa agar objek yang digunakan Objective sesuai dengan kemajuan tersimpan. |
| *Dock* | Identitas *dock*, hubungan dengan Cure, dan sisa timer agar proses dapat dibentuk kembali. |

*Inventory* dan *equipment* mempunyai peran berbeda. *Inventory* menyatakan item yang dimiliki, sedangkan *equipment* menyatakan item instance yang dipasang pada slot. Dua senjata dengan tipe yang sama tetap perlu dibedakan menurut identitas instance, agar ammo dan slotnya tidak tertukar.

*Gambar 3.5. Hubungan inventory, equipment, dan ammo dalam checkpoint loadout.*

```mermaid
flowchart TD
A["Inventory menyimpan item<br/>instance"] --> B["Equipment merujuk identity<br/>item"]
    B --> C["Active slot memilih item"]
    C --> D["WeaponComponent: ammo aktif"]
    A --> E["ItemAction: ammo senjata tidak<br/>aktif"]
    D --> F["Checkpoint loadout"]
    E --> F
```

Data yang direset juga ditetapkan. Pada cakupan DOCX, *health* pemain, *life state*, dan target *spectating* belum termasuk *checkpoint*. *Enemy* dan efek sementara dibuat ulang. UI dibangun dari data yang dipulihkan, sehingga gambar icon dan objek widget tidak perlu menjadi isi *checkpoint*.

### 3.5 Pembuatan dan Pengiriman *Checkpoint*

Pengambilan data atau *capture* dilakukan pada server dari *authoritative state*. Trigger dalam naskah adalah kesiapan awal *gameplay* dan perubahan *current task* pada Objective. Pengambilan berbasis kejadian tersebut membatasi frekuensi penyalinan dan pengiriman data.

Pada setiap *capture*, sistem membaca kelompok data pemain dan dunia, kemudian membentuk versi *checkpoint* berikutnya. Definisi Objective yang valid tetapi berstatus *Inactive* tetap memiliki arti: Objective tersedia tetapi belum dimulai. Sumber wajib yang belum tersedia tidak diperlakukan sebagai *backup* lengkap.

Dalam rancangan lokal DOCX, *backup host* dipilih dari *client* valid dengan slot terendah. *Host* menggunakan PlayerController milik pemain tersebut untuk mengirim *Client RPC*. RPC tiba pada aplikasi pemilik controller, lalu data disimpan pada RecoverySubsystem lokal. Pemain lain menerima informasi identitas *match* dan calon pengganti.

*Gambar 3.6. Capture dan distribusi checkpoint pada rancangan backup lokal.*

```mermaid
flowchart TD
A["Gameplay ready atau current<br/>task berubah"] --> B["Capture data pada host"]
    B --> C["Checkpoint versi berikutnya"]
    C --> D["Pilih backup host"]
    D --> E["Kirim isi checkpoint ke backup"]
    D --> F["Kirim informasi match dan<br/>backup ke client"]
```

Aturan satu calon pengganti membagi tugas pembuatan *session*. Batasnya adalah ketergantungan pada calon tersebut tetap hidup. Naskah ini belum menjadikan pilihan lokal itu sebagai mekanisme izin terpusat untuk menangani beberapa calon pengganti yang bersaing.

Pengiriman juga memiliki celah waktu. Tanpa *acknowledgement* sebagai syarat melanjutkan permainan, server belum dapat menjamin versi terbaru telah tersimpan hanya karena fungsi pengiriman dipanggil. Pengujian perlu membaca versi yang benar-benar tersedia pada *backup host* sebelum memicu kasus kegagalan utama.

*Gambar 3.7. Jalur Client RPC menuju RecoverySubsystem milik backup host.*

```mermaid
flowchart TD
A["Host memiliki checkpoint"] --> B["Controller milik backup pada<br/>server"]
    B -->|"Client RPC"| C["Aplikasi owning client"]
    C --> D["RecoverySubsystem lokal<br/>menyimpan backup"]
```

### 3.6 Deteksi Kegagalan dan *Reconnect*

Client mengikuti notifikasi *network failure* dari engine. Setelah kehilangan server, aplikasi menyelesaikan hubungan *session* lama agar operasi baru tidak memakai koneksi yang sudah berakhir. Selanjutnya, *backup host* membuat *replacement session*, sedangkan pemain lain mencarinya.

*Gambar 3.8. Pembagian peran setelah network failure pada rancangan backup lokal.*

```mermaid
flowchart TD
A["Network failure yang relevan"] --> B["Selesaikan session lama"]
    B --> C{"Peran lokal"}
    C -->|"Backup"| D["Create recovery session"]
    C -->|"Client lain"| E["Cari Match ID yang sama"]
    D --> F["Recovery Lobby"]
    E -->|"Join dan travel berhasil"| F
```

*Replacement session* diberi penanda *recovery* dan dikaitkan dengan *Match ID*. Client memeriksa keduanya agar tidak masuk ke permainan lain. Jika pencarian dimulai sebelum *session* tersedia, pencarian berikutnya perlu menemukan layanan yang selesai dibuat. Hasil pencarian saja belum membuktikan keberhasilan: client harus menjalankan *join*, melakukan *travel*, dan mencapai Lobby yang benar.

*Gambar 3.9. Pencarian dan join recovery session dengan Match ID yang sesuai.*

```mermaid
flowchart TD
A["Find menghasilkan daftar"] --> B["Filter recovery dan Match ID"]
    B --> C{"Hasil cocok tersedia"}
    C -->|"Belum"| A
    C -->|"Ya"| D["Join session yang dipilih"]
    D --> E["Travel ke host tujuan"]
    E --> F["Konfirmasi Lobby dan peserta"]
```

*Gambar 3.10. Alur dari recovery Lobby menuju level checkpoint melalui ready dan start.*

```mermaid
flowchart TD
A["Pemain reconnect ke Lobby"] --> B["Ready sesuai aturan Lobby"]
    B --> C["Start melalui alur terminal"]
    C --> D["Baca level pada checkpoint"]
    D --> E["Travel dan tandai restoration<br/>tertunda"]
    E --> F["Restoration ketika gameplay<br/>siap"]
```

Penghentian proses *host* dan *leave* melalui menu diuji terpisah. Menu dapat menjalankan *destroy session* atau tindakan lain sebelum koneksi terputus. Penghentian proses menguji hilangnya *host* tanpa kesempatan menjalankan penyelesaian tersebut.

### 3.7 *Restoration* Setelah Level Siap

*Restoration* menunggu objek tujuan tersedia. Level yang sudah terlihat belum tentu memiliki pawn, PlayerState, dan komponen yang diperlukan. Karena itu, jalur kesiapan *gameplay* digunakan untuk menentukan kapan data dapat diterapkan.

*Gambar 3.11. Urutan restoration pemain dan dunia setelah objek tujuan siap.*

```mermaid
flowchart TD
A["Restore pemain pada world yang<br/>siap"] --> B["Restore Cure dan dock"]
    B --> C["Bentuk remaining timer"]
    C --> D["Restore task status dan<br/>progress Objective"]
    D --> E["Jalankan task action yang<br/>diperlukan"]
    E --> F["Teruskan gameplay ready dan<br/>replication"]
```

Replacement host mencocokkan pemain yang hadir dengan identitas dalam *checkpoint*. *Inventory* dibentuk kembali, lalu *equipment*, ammo, statistik, dan lokasi diterapkan. Data tersimpan menggantikan nilai awal yang sesuai; menambahkan seluruh item di atas *default loadout* berisiko menghasilkan duplikasi.

Cure dan *dock* dipulihkan sebelum Objective. Jika Cure tersimpan dalam kondisi *Carried*, sistem mencari pemain pembawanya. Apabila pembawa tidak kembali, kebijakan pemulihan menempatkan Cure sebagai *Ground* pada posisi *checkpoint*. Jika kondisinya *Planted*, Cure dihubungkan ke *dock* yang sesuai.

Timer dibentuk dari sisa waktu yang disimpan. Waktu menunggu di Lobby tidak mengurangi nilai tersebut. Timer dari *world* lama tidak dipakai kembali, karena proses baru perlu memiliki jadwal timer sendiri.

*Gambar 3.12. Restoration Cure berdasarkan state dan ketersediaan pembawa atau dock.*

```mermaid
flowchart LR
A["State Cure pada checkpoint"] --> B["Ground: terapkan transform"]
    A --> C["Carried: periksa pembawa"]
    A --> D["Planted: hubungkan dock dan<br/>timer"]
    C --> E["Kembali: hubungkan ke pembawa"]
    C --> F["Tidak ada: Ground pada<br/>checkpoint"]
```

Objective kemudian menerima definisi, *current task*, status, dan *condition progress*. Jalur memulai Objective dari awal harus dibedakan dari jalur *restoration*. *Task action* yang diperlukan membentuk kembali efek dunia, seperti aktivasi *spawner*, sesuai kebijakan pemulihan. Enemy yang dibuat ulang tetap merupakan hasil *reset*, bukan salinan setiap enemy lama.

Selama tahap ini, *capture* baru ditahan agar nilai awal level tidak menimpa *checkpoint* yang sedang diterapkan. Setelah selesai, server menyampaikan hasil melalui *replication*. UI membaca nilai saat ini dan mengikuti perubahan berikutnya. Widget yang baru dibuat perlu menginisialisasi icon, ammo, dan Objective meskipun event perubahan sudah terjadi sebelumnya.

*Gambar 3.13. Inisialisasi UI dari state yang tersedia, lalu mengikuti event perubahan.*

```mermaid
flowchart TD
A["Widget siap"] --> C["Baca state dan asset yang<br/>diperlukan"]
    B["Data hasil replication<br/>tersedia"] --> C
    C --> D["Tampilkan icon ammo dan<br/>Objective"]
    D --> E["Ikuti event perubahan<br/>berikutnya"]
```

### 3.8 Rancangan Pengujian

Gauntlet menjalankan Development build sebagai proses terpisah. Penghentian satu proses *host* tidak boleh sekaligus menghentikan *client*. Online Subsystem Null dan LAN memungkinkan pengujian beberapa instance pada satu komputer tanpa beberapa akun Steam.

*Gambar 3.14. Konfigurasi proses host dan client pada pengujian Gauntlet dengan Null LAN.*

```mermaid
flowchart TD
A["Gauntlet: konfigurasi Null LAN"] --> B["Proses listen host"]
    A --> C["Proses client 1"]
    A --> D["Proses client 2 atau 3"]
    B --> E["Log dan hasil tiap proses"]
    C --> E
    D --> E
```

Setiap skenario memiliki kondisi awal, tindakan, acuan hasil, dan batas waktu. Sebelum kegagalan, controller menyimpan acuan dari *checkpoint* yang tersedia. Setelah *recovery*, controller membaca data pada server pengganti dan *client* yang relevan. Hasil dicatat sebagai *expected*, *actual*, serta *pass* atau *fail*.

*Gambar 3.15. Test oracle membandingkan actual state dengan acuan checkpoint.*

```mermaid
flowchart TD
A["Simpan acuan dari backup<br/>tersedia"] --> B["Picu host failure"]
    B --> C["Jalankan recovery"]
    C --> D["Baca actual state"]
    A --> E["Bandingkan expected dan actual"]
    D --> E
    E --> F["Catat sesuai berbeda atau<br/>tidak tersedia"]
```

Naskah memuat 35 skenario dengan kelompok berikut.

| Kelompok | Contoh pemeriksaan |
| --- | --- |
| Main Menu dan Lobby | *Create/find/join*, hasil pencarian kosong, *ready/unready*, dan perpindahan ke *gameplay*. |
| *Capture* | Versi *backup*, Objective yang belum dimulai, sumber data belum siap, dan *rollback* dalam *task* yang sama. |
| *Failover* | *Host* dihentikan, *session* belum tersedia, *Match ID* berbeda, *backup host* ikut keluar, dan pemain terlambat kembali. |
| Data pemain | Dua item bertipe sama, jumlah *stack*, slot kosong, ammo aktif/tidak aktif, lokasi, statistik, dan penggunaan senjata setelah *restoration*. |
| Data dunia | Cure *Ground/Carried/Planted*, pembawa hilang, timer *dock*, *progress* Objective, dan efek *task action*. |
| UI | Widget terbentuk sebelum atau sesudah data tiba; icon dan nilai awal tetap sesuai. |
| Siklus dan jaringan | Level berikutnya, *failover* berulang, *match* baru, variasi jumlah pemain, serta kegagalan saat transfer *backup*. |

Konfigurasi utama menggunakan dua, tiga, dan empat pemain. Variasi *latency* dan *packet loss* ditetapkan sebelum seri pengujian. Pada dua pemain, kehilangan *host* menyisakan satu pemain sebagai *replacement host*. Pada tiga atau empat pemain, pengujian juga memeriksa pemain lain yang melakukan *reconnect*.

### 3.9 Parameter Evaluasi

*Gambar 3.16. Unit pengamatan untuk setiap parameter evaluasi.*

```mermaid
flowchart LR
A["Satu percobaan recovery"] --> B["Per run: recovery success"]
    A --> C["Per client: reconnect success"]
    A --> D["Per pemeriksaan: accuracy<br/>mismatch"]
    A --> E["Per tahap: recovery time"]
    A --> F["Per koneksi: bandwidth<br/>overhead"]
```

#### *Recovery success rate*

Satu percobaan berhasil apabila *replacement host* terbentuk, pemain yang diwajibkan kembali, level *checkpoint* dimuat, dan semua pemeriksaan *restoration* wajib terpenuhi. *Timeout* atau kegagalan pada salah satu tahap membuat percobaan gagal.

```text
Recovery success rate = percobaan berhasil / seluruh percobaan nominal × 100%
```

Sebagai contoh perhitungan, 18 percobaan berhasil dari 20 menghasilkan 90%. Angka ini merupakan ilustrasi. Laporan hasil tetap menyebut jumlah percobaan dan konfigurasinya, termasuk ketika seluruh percobaan berhasil.

#### *Reconnection success rate*

Metrik ini menghitung upaya client mencapai *recovery Lobby* yang benar. Pemain yang membuat *session* tidak dihitung sebagai client yang bergabung ke dirinya sendiri. Host lama yang prosesnya dihentikan juga tidak otomatis diwajibkan kembali.

```text
Reconnection success rate = upaya reconnect berhasil / upaya yang diwajibkan × 100%
```

Pencatatan per pemain membantu menemukan kondisi ketika *session* tersedia tetapi salah satu client terus gagal bergabung.

#### *Restoration accuracy* dan *state mismatch*

*Restoration accuracy* menunjukkan bagian pemeriksaan valid yang sesuai dengan *checkpoint*. *Mismatch* adalah hasil yang berbeda setelah kebijakan *reset*, *fallback*, dan toleransi diterapkan.

```text
Restoration accuracy = pemeriksaan sesuai / pemeriksaan valid × 100%
Mismatch rate = pemeriksaan berbeda / pemeriksaan valid × 100%
```

Identitas, jumlah item, slot, dan status dapat diperiksa secara persis. Posisi dan sisa timer menggunakan toleransi yang ditetapkan sebelum pengujian. Jika percobaan gagal sebelum pembandingan dapat dilakukan, data pemeriksaannya dicatat tidak tersedia. Kegagalan percobaan tersebut tetap masuk perhitungan *recovery success rate*.

#### *Recovery time*

Durasi dicatat per tahap: penghentian *host* hingga notifikasi kegagalan, notifikasi hingga pemain mencapai Lobby pengganti, serta *start* dari Lobby hingga *restoration gameplay* tervalidasi. Waktu menunggu pemain menekan *ready* dipisahkan dari durasi mekanisme otomatis.

Pengukuran memakai selisih waktu pada sumber waktu yang dapat dibandingkan. Timestamp dari dua komputer tidak langsung dikurangkan tanpa sinkronisasi. Laporan menampilkan median, minimum, maksimum, dan jumlah *timeout*, sehingga percobaan gagal tetap terlihat.

*Gambar 3.17. Pembagian tahap recovery time; waktu ready pemain dicatat terpisah.*

```mermaid
flowchart TD
A["Host dihentikan"] -->|"Detection time"| B["Failure teramati"]
    B -->|"Session recovery time"| C["Recovery Lobby tercapai"]
    C -->|"Waktu ready manusia dipisahkan"| D["Start gameplay"]
    D -->|"Restoration time"| E["State tervalidasi dan siap<br/>dipakai"]
```

#### *Rollback*

Pengujian membedakan perubahan sebelum dan sesudah *checkpoint*. Jika ammo berkurang setelah *checkpoint*, kembalinya ammo ke nilai *checkpoint* merupakan *rollback* yang diterima. Jika nilai yang sudah tersimpan gagal dikembalikan, hasil tersebut menjadi kesalahan *restoration*. Acuan ini mencegah dua kondisi berbeda dianggap sebagai masalah yang sama.

*Gambar 3.18. Rollback mengulang progress yang terjadi sesudah checkpoint tersedia.*

```mermaid
flowchart TD
A["Checkpoint tersimpan"] --> B["Progress sesudah checkpoint"]
    B --> C["Host berhenti"]
    C --> D["Muat checkpoint terakhir yang<br/>tersedia"]
    D --> E["Progress sesudah checkpoint<br/>diulang"]
```

#### *Bandwidth* dan *backup overhead*

*Bandwidth* diamati per koneksi, arah pengiriman, dan interval waktu. Interval *idle*, aktivitas *gameplay*, pengiriman *checkpoint*, dan *reconnect* dipisahkan. Rata-rata dihitung dari total data dibagi durasi pengamatan.

```text
Bandwidth dalam bit/s = total bit pada interval / durasi interval dalam detik
```

*Backup overhead* diperoleh dari kontribusi pengiriman *checkpoint* jika tersedia pada trace, atau estimasi selisih antara percobaan dengan kondisi yang sebanding. Ukuran seluruh file trace tidak dianggap sebagai ukuran *bandwidth*. Penelitian tidak menetapkan satu angka aman yang berlaku untuk semua game.

*Gambar 3.19. Pengukuran bandwidth dan backup overhead berdasarkan koneksi serta interval.*

```mermaid
flowchart TD
A["Pilih instance koneksi dan<br/>arah"] --> B["Pilih interval pengamatan"]
    B --> C["Total bit dibagi durasi<br/>interval"]
    B --> D["Pisahkan idle combat capture<br/>reconnect"]
    D --> E["Attribution checkpoint atau<br/>baseline"]
    C --> F["Laporkan satuan dan batas<br/>tracing"]
    E --> F
```

### 3.10 Bukti dan Kriteria Keberhasilan

Setiap percobaan mencatat identitas skenario, versi build, peserta, kondisi jaringan, tahap terakhir, dan hasil. CSV atau JSON menampung rekap terstruktur; log menjelaskan diagnosis; *network trace* menyediakan bukti biaya jaringan. Screenshot membantu menjelaskan UI, sedangkan kesesuaian data diperiksa melalui controller.

*Gambar 3.20. Alur bukti pengujian dari skenario hingga tabel, grafik, dan pembahasan.*

```mermaid
flowchart TD
A["Skenario dan konfigurasi run"] --> B["Controller mencatat hasil dan<br/>marker"]
    B --> C["CSV atau JSON per run"]
    A --> D["Network trace per koneksi"]
    C --> E["Spreadsheet tabel dan grafik"]
    D --> E
    E --> F["Analisis keberhasilan dan<br/>kegagalan"]
```

Pengujian awal atau *pilot* memeriksa apakah lingkungan, acuan, dan batas waktu sudah sesuai. DOCX mengusulkan 20 pengulangan per konfigurasi utama sebagai rencana kerja yang dapat disesuaikan bersama pembimbing. Jumlah tersebut bukan standar universal. Hasil dilaporkan per konfigurasi beserta jumlah percobaan yang benar-benar dilakukan.

Percobaan tanpa *recovery* digunakan sebagai *baseline* atau kondisi pembanding. Dengan kondisi awal dan kegagalan yang sama, pengujian memeriksa apakah kelompok dapat melanjutkan permainan dan data apa yang bertahan. Kasus di luar cakupan, seperti hilangnya satu-satunya *backup host*, dilaporkan terpisah dari percobaan pemulihan nominal.

## BAB 4 HASIL DAN PEMBAHASAN

Hasil pengukuran belum tersedia dalam naskah ini. Tabel keberhasilan, durasi, *mismatch*, dan biaya jaringan diisi setelah pengujian dijalankan. Konfigurasi serta jumlah percobaan harus menyertai setiap hasil.

Pembahasan membedakan kegagalan *capture*, transfer *backup*, pencarian, *join*, *travel*, *restoration*, dan UI. Sebagai contoh, *inventory* yang sudah benar tetapi icon kosong menunjukkan masalah tampilan yang perlu diperiksa terpisah. Session yang ditemukan tetapi gagal dimasuki menunjukkan alur koneksi belum selesai. Pemisahan tahap membantu menelusuri penyebab dari bukti yang tercatat.

## BAB 5 KESIMPULAN DAN SARAN

Kesimpulan keberhasilan penelitian belum ditetapkan sebelum data pengujian tersedia. Jawaban akhir akan mengacu pada kemampuan melanjutkan *match*, kesesuaian data dengan *checkpoint*, durasi, dan biaya mekanisme pada kondisi yang diuji. Saran pengembangan diturunkan dari kegagalan serta batas yang ditemukan selama evaluasi.

## DAFTAR PUSTAKA

Daftar berikut menggunakan rujukan yang sudah tercantum dalam DOCX sumber.

[1] M. Vaz Salles, T. Cao, B. Sowell, A. Demers, J. Gehrke, C. Koch, dan W. White, “An Evaluation of Checkpoint Recovery for Massively Multiplayer Online Games,” *Proceedings of the VLDB Endowment*, vol. 2, no. 1, hlm. 1258–1269, 2009.

[2] J. S. Gilmore dan H. A. Engelbrecht, “A Survey of State Persistency in Peer-to-Peer Massively Multiplayer Online Games,” *IEEE Transactions on Parallel and Distributed Systems*, vol. 23, no. 5, hlm. 818–834, 2012.

[3] Epic Games, *Networking Overview for Unreal Engine*. Dokumentasi Unreal Engine versi 5.6, diakses 9 Oktober 2026.

[4] Epic Games, *Gauntlet Automation Framework Overview in Unreal Engine*. Dokumentasi Unreal Engine versi 5.6, diakses 9 Oktober 2026.

[5] Epic Games, *Networking Insights in Unreal Engine*. Dokumentasi Unreal Engine versi 5.6, diakses 9 Oktober 2026.

[6] R. M. Branch, *Instructional Design: The ADDIE Approach*. New York: Springer, 2009.
