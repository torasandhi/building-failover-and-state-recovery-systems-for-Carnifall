# Rencana Evaluasi Multiplayer

## Tujuan

Evaluasi menunjukkan apakah sistem Carnifall berjalan sesuai kebutuhan sebagai game co-op empat pemain dengan client-host dan server-authoritative replication. Pengujian memeriksa hasil action pada host dan client, termasuk kondisi gagal yang memang harus ditolak.

Kontribusi tugas akhir adalah integrasi dan evaluasi sistem multiplayer Carnifall. Evaluasi tidak menjanjikan metode networking baru atau latency yang lebih rendah dari Unreal Engine.

## Status Saat Ini

Pembaruan: 1 Oktober 2026.

- Workflow Gauntlet sudah digunakan untuk menjalankan build lokal.
- `CreateSessionTest` sudah dilaporkan Passed pada run sebelumnya: Main Menu → create Null LAN session → Lobby.
- Test untuk find/join, Lobby, dan travel sudah tersedia dalam kode. Sebagian besar belum memiliki hasil run yang terverifikasi.
- Run terakhir `FindJoinTest` Failed karena dua listener mencoba `JoinSession`: widget Main Menu dan test controller.
- Test controller sudah diperbarui untuk memanggil fungsi widget yang tersedia, `BindSessionDelegates(false)`, sebelum request session. Perubahan ini masih perlu rebuild dan pengujian ulang. File gameplay tidak diubah untuk menambahkan kondisi Gauntlet.
- Belum ada hasil evaluasi lengkap atau persentase keberhasilan seluruh arsitektur.

Hasil satu run yang berhasil adalah bukti untuk scenario tersebut, bukan bukti bahwa seluruh sistem selalu berhasil.

## Metode Pengujian

### Gauntlet dan Null LAN

Pengujian awal menggunakan satu PC dengan beberapa proses game, `OnlineSubsystemNull`, dan `-nosteam`. Semua proses mulai dari Main Menu.

```text
C# test script → membuka proses game dan memilih controller
Host controller → create session → travel ke Lobby
Joiner controller → find session → join session → masuk Lobby
Lobby controller → menjalankan action dan memeriksa hasil
Gauntlet → menyimpan log dan menentukan Passed atau Failed
```

Pada suite baru, setiap proses harus menghasilkan `CFTEST_PASS`. Launcher tetap memeriksa kegagalan proses; keluar dengan exit code 0 saja tidak cukup. Batas waktu saat ini adalah 180 detik untuk dua proses dan 240 detik untuk empat atau lima proses. Batas ini adalah timeout test, bukan target latency gameplay.

Controller memanggil fungsi subsystem dan RPC secara langsung. Test ini belum memeriksa click pada tombol, isi widget, animation, VFX, atau sound. Nilai UI yang tidak muncul saat widget pertama dibuat tetap membutuhkan pemeriksaan UI tersendiri.

Null LAN digunakan untuk menguji flow dan state tanpa akun Steam. Hasilnya belum membuktikan Steam matchmaking atau invite bekerja. Pengujian Steam dilakukan terpisah ketika perangkat dan akun yang diperlukan tersedia.

### Manual Test Logger

`UMultiplayerTestLoggerSubsystem` sudah tersedia untuk menyimpan hasil yang dikirim melalui `StartTest`, `RecordEvent`, `RecordResult`, dan `EndTest` ke CSV.

Logger tidak otomatis menemukan action, RPC, atau replicated property. Suite Gauntlet saat ini juga belum mengirim hasil ke logger tersebut; bukti yang tersedia dari suite adalah log dan laporan Gauntlet.

### Network Insights

Gunakan Network Insights untuk pengukuran bandwidth dari `.utrace`. Simpan trace asli sebagai bukti, kemudian susun tabel atau CSV dari data yang dapat diekspor atau diekstrak dengan tool yang telah diverifikasi.

Project utility UE 5.7 merupakan opsi terpisah jika tool analisis membutuhkannya. Kompatibilitas pembacaan trace UE 5.6 dan cakupan export network data harus diperiksa dahulu. Project utama Carnifall tetap UE 5.6.

## Test Main Menu, Lobby, dan Travel

Nama pada kolom pertama adalah nama class untuk parameter `-test=CarnifallTests.<NamaTest>`, bukan nama file C#.

| Test | Proses game | Kondisi yang diperiksa | Status hasil |
| --- | --- | --- | --- |
| `CreateSessionTest` | 1 | Create Null LAN session berhasil dan host mencapai `L_Lobby`. | Passed pada run sebelumnya. |
| `FindJoinTest` | 2 | Host membuat session, joiner menemukan dan bergabung; kedua proses melihat dua Lobby PlayerState dengan slot valid dan berbeda. | Passed pada run sebelumnya. |
| `WrongRoomCodeTest` | 2 | Joiner terlebih dahulu menemukan room yang benar, kemudian pencarian room code salah menghasilkan daftar kosong dan tetap di Main Menu. | Passed pada run sebelumnya. |
| `FullRoomTest` | 5 | Empat pemain mengisi Lobby; proses kelima baru dibuka setelah host melihat empat pemain. Test memeriksa room tidak ditawarkan, tidak punya slot kosong, atau `JoinSession` ditolak. | Passed pada run sebelumnya. |
| `ReadyToggleTest` | 2 | Joiner ready lalu unready; host dan client melihat ReadyCount berubah dari 1 ke 0 tanpa memulai game. | Belum diverifikasi. |
| `AllReadyTravelTest` | 2 | Kedua pemain ready, mengirim acknowledgement, lalu mencapai `L_Gameplay_Level_1` dengan dua PlayerState. | Belum diverifikasi. |
| `FourPlayerReadyTravelTest` | 4 | Keempat pemain ready dan setiap proses mencapai Gameplay dengan empat PlayerState. | Belum diverifikasi. |
| `LobbyRejoinTest` | 2 | Joiner ready, leave, kembali ke Main Menu, lalu join lagi. Host melihat ReadyCount kembali 0; pemain yang kembali unready dan roster memiliki slot berbeda. | Belum diverifikasi. |
| `GameplayStartupTest` | 2 | Setelah travel, local pawn dan Gameplay PlayerState tersedia, ASC local menunjuk avatar yang benar, roster memiliki slot valid dan berbeda, serta LifeState pemain Alive. | Belum diverifikasi. |
| `DelayedTravelTest` | 2 | Join dan travel tetap mencapai kondisi startup Gameplay dengan incoming packet lag 750 ms pada joiner. | Belum diverifikasi. |

`FullRoomTest` perlu dibaca sesuai jalur hasilnya. Room yang tidak ditemukan atau ditandai penuh belum membuktikan bahwa server menolak koneksi langsung dari pemain kelima.

`DelayedTravelTest` menguji koneksi dengan lag, bukan join setelah game dimulai. Kode session saat ini menolak join ketika `SESSION_STARTED` aktif. Travel dari Lobby tetap memakai flow game yang ada, termasuk event `BP_OnStartGameTriggered`; test memeriksa apakah hasil travel benar-benar tercapai.

## Metric dan Cara Menghitung

### 1. Session Success Rate dan Scenario Pass Rate

Untuk action valid seperti create, find, join, leave, atau travel:

```text
Session Success Rate = action valid yang berhasil / total percobaan action valid × 100%
```

Untuk seluruh scenario, termasuk room code salah dan room penuh:

```text
Scenario Pass Rate = run dengan hasil sesuai harapan / total run scenario × 100%
```

Penolakan yang memang diharapkan dihitung sebagai scenario Passed, bukan session join yang berhasil. Simpan hasil setiap run dan hitung per scenario; satu ringkasan Passed untuk gabungan find/join tidak memberikan success rate terpisah bagi masing-masing action.

### 2. State Synchronization Accuracy

Tentukan nilai yang harus benar setelah action, misalnya ReadyCount, PlayerSlot, SlotID inventory, ammo, health, LifeState, Cure state, atau Objective progress. Periksa pada host dan client setelah state memiliki kesempatan untuk tersinkronisasi.

```text
Accuracy = pemeriksaan state yang sesuai / total pemeriksaan state × 100%
```

Controller saat ini memeriksa beberapa nilai terhadap kondisi yang diharapkan, tetapi belum menyimpan jumlah setiap pemeriksaan atau pasangan snapshot server-client. Hasil Passed dapat dipakai sebagai bukti correctness scenario; persentase accuracy per property membutuhkan pencatatan pemeriksaan tersebut.

### 3. State Mismatch Frequency

Satu mismatch adalah pemeriksaan state yang masih berbeda setelah batas waktu sinkronisasi yang ditetapkan untuk scenario. Jangan menghitung perbedaan sementara selama replication sebagai kegagalan akhir.

```text
Mismatch Rate = pemeriksaan yang tidak sesuai / total pemeriksaan × 100%
```

Laporkan juga jumlah mismatch. Jika memakai jumlah mismatch per detik atau menit, tetapkan durasi dan interval pemeriksaan yang sama untuk semua run. Controller saat ini menunggu kondisi benar atau test berhenti; belum menghitung mismatch secara otomatis. Timeout juga tidak otomatis berarti mismatch: penyebabnya dapat berupa action atau travel yang gagal.

### 4. State Propagation Delay

Pengukuran ini memerlukan ID action yang sama serta timestamp saat perubahan diterapkan di server dan diterima client. Kedua timestamp harus memakai acuan waktu yang sebanding.

```text
Propagation Delay = waktu client menerima perubahan − waktu server menerapkan perubahan
```

Instrumentasi tersebut belum tersedia pada suite saat ini. Durasi run Gauntlet dan incoming lag 750 ms bukan hasil pengukuran propagation delay. Gunakan metric ini jika instrumentasinya dibuat dan kondisi jaringan dicatat; jangan mengklaim arsitektur menghasilkan delay lebih baik tanpa pembanding.

### 5. RPC Success Rate

Pilih request gameplay yang diuji dalam scenario, misalnya ready atau pickup. Catat request valid yang dikirim dan apakah hasil server yang diharapkan tercapai.

```text
RPC Action Success Rate = request valid dengan hasil sesuai / total request valid yang diuji × 100%
```

Ini mengukur keberhasilan action yang memakai RPC, bukan persentase seluruh paket RPC yang dikirim engine. Request yang sengaja tidak valid dicatat sebagai test penolakan terpisah. Suite sekarang belum menghitung request individual; jangan menyimpulkan RPC success rate seluruh project dari satu scenario Passed.

### 6. Bandwidth per Connection

Pilih instance server dan connection milik remote client yang diuji. Catat outgoing dan incoming secara terpisah menggunakan durasi rekaman yang sama.

```text
Average kbps = total packet bits / durasi pengamatan dalam detik / 1.000
Average bytes per second = total packet bits / 8 / durasi pengamatan dalam detik
```

Laporkan average, peak dalam jendela waktu tetap seperti satu detik, packet count, dan packet size. Net Stats dapat membantu mencari actor, component, property, atau RPC terbesar; jangan menjumlahkan semua nilai inclusive karena parent dan child dapat menghitung data yang sama.

Pisahkan fase startup/join, idle, dan gameplay aktif. Bandingkan konfigurasi satu, dua, dan empat pemain dengan action yang sebanding. Host local tidak memiliki connection remote untuk dirinya sendiri. Test satu PC membuktikan fungsi pada proses lokal; hasil kapasitas jaringan dan performanya belum mewakili beberapa PC atau internet.

## Kriteria Keberhasilan

- Tetapkan hasil yang diharapkan dan timeout setiap scenario sebelum pengambilan data akhir.
- Sistem dinyatakan lulus scenario ketika seluruh pemeriksaan yang diwajibkan benar dan tidak terjadi crash atau failure yang tidak diharapkan.
- Tetapkan jumlah pengulangan, target success rate, dan budget bandwidth sesuai kebutuhan game serta kesepakatan dengan dosen pembimbing. Angka target tersebut belum ditetapkan dalam dokumen ini.
- Laporkan jumlah percobaan bersama persentasenya. Contoh: 10/10 berhasil berarti 100% dari sepuluh percobaan yang diamati, bukan jaminan selalu berhasil.
- Pisahkan hasil sebelum dan setelah perbaikan. Kegagalan test controller dicatat sebagai masalah tooling, lalu scenario dijalankan ulang sebelum dipakai menilai gameplay.

## Pengujian Lanjutan

Setelah suite Main Menu, Lobby, dan travel stabil, lanjutkan scenario inventory, equipment, weapons, health dan life state, spectating, Cure, Objective, serta gameplay UI/input. Untuk tiap sistem, pilih action utama, action yang harus ditolak, perubahan ownership/lifecycle, dan action bersamaan yang relevan.

Travel Gameplay → level berikutnya → Game Over → Main Menu atau Lobby rematch belum dicakup oleh suite di atas. Pengujian disconnect saat travel, packet loss, invite Steam, dan isi UI juga belum dicakup.

## Bukti untuk Laporan

- Daftar scenario, expected result, konfigurasi pemain, dan kondisi jaringan.
- Laporan dan log Gauntlet untuk setiap run, termasuk failure.
- Tabel jumlah percobaan, Passed/Failed, serta success rate per scenario.
- Tabel pemeriksaan state jika data pemeriksaan sudah direkam.
- Trace Network Insights dan tabel bandwidth per connection.
- Data propagation delay atau RPC action success rate hanya jika benar-benar diukur.
- Versi build, versi engine, spesifikasi mesin, dan perubahan yang dilakukan setelah menemukan failure.

File `Build/Scripts/MainMenuLobbyTravelTests.cs` adalah kumpulan test class, bukan nama test yang bisa dijalankan. Gunakan nama seperti `CarnifallTests.FindJoinTest`. Perubahan C++ controller memerlukan build dan staging baru sebelum menjalankan test; `RunUnreal -build=local` memakai build lokal yang tersedia, bukan otomatis membangun ulang game.
