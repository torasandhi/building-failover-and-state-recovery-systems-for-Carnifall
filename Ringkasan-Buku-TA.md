# Ringkasan Buku TA Carnifall

**Judul:** Perancangan Implementasi dan Evaluasi Sistem *Failover* dan *State Recovery* pada Game *Co-op* Carnifall Menggunakan Unreal Engine 5

**Penulis:** Tora Sandhi Kamulian — NRP 5223600013

Ringkasan [buku TA](<5223600013_Tora Sandhi Kamulian_11GT-A_Design, implement, and evaluate Failover and State Recovery.docx>) untuk dosen pembimbing. Bab 1–3 mengikuti DOCX saat ini; Bab 4–5 merupakan rencana isi setelah pengujian.

Penelitian membahas kelanjutan permainan ketika *host* berhenti atau koneksinya terputus. *Host* menjalankan server sekaligus bermain; *client* adalah pemain lain yang terhubung. Sistem membentuk *session* pengganti dan mengembalikan kondisi permainan dari *checkpoint*, yaitu salinan data pada titik tertentu.

## Bab 1 Pendahuluan

### Latar belakang

Carnifall merupakan game *co-op* untuk maksimal empat pemain. Kehilangan *host* menghentikan sumber keputusan *gameplay* kelompok. Penelitian menentukan data yang dilindungi, cara membentuk *replacement session*, dan penerapan kembali data agar kelompok dapat melanjutkan *match*.

### Permasalahan

1. Bagaimana pemain yang tersisa dapat melanjutkan *match* Carnifall setelah *host disconnect*?
2. *Game state* apa saja yang perlu disimpan dalam *checkpoint* agar *progress* pemain dan *match* dapat dipulihkan?
3. Mekanisme apa yang diperlukan untuk memilih *replacement host* ketika beberapa pemain mencoba melakukan *recovery* pada *match* yang sama?
4. Apakah *restoration* pada *replacement session* menghasilkan *game state* yang sesuai dengan *checkpoint* terakhir?
5. Berapa *recovery success rate*, *recovery time*, dan *network overhead* pada skenario yang diuji?

### Tujuan

1. Mengembangkan alur *failover* agar pemain dapat membentuk dan bergabung kembali ke *replacement session* setelah *host disconnect*.
2. Menentukan cakupan *game state* yang disimpan dalam *checkpoint* beserta kebijakan penyimpanannya.
3. Menerapkan *host selection* untuk mengoordinasikan upaya *recovery* dari beberapa pemain.
4. Mengimplementasikan *state restoration* pada *replacement session* dan memeriksa kesesuaiannya dengan *checkpoint*.
5. Mengukur *recovery success rate*, *recovery time*, dan *network overhead* melalui skenario pengujian yang dapat diulang.

Bab ini juga menjelaskan manfaat dan batas penelitian.

## Bab 2 Kajian Pustaka

Kajian mencakup *checkpoint recovery*, penyimpanan salinan *state*, penggantian pengelola *state* ketika gagal, serta *host migration* pada game *co-op*.

Landasan teknis menjelaskan pihak yang menentukan hasil permainan (*authority*), perbedaan *replication* dan *backup*, masa hidup data, serta *rollback* ke *checkpoint*. Gauntlet mengatur proses pengujian, *test controller* memeriksa hasil, dan Networking Insights mengamati *traffic* jaringan.

Kontribusi penelitian berupa penerapan dan evaluasi *recovery* sesuai hubungan data Carnifall.

## Bab 3 Metodologi dan Rancangan Sistem

### Metode dan konteks permainan

Pengembangan mengikuti ADDIE: *Analysis*, *Design*, *Development*, *Implementation*, dan *Evaluation*.

Alur permainan yang dijelaskan dalam buku:

```text
Main Menu → create atau find/join session → Lobby → ready
→ Gameplay → selesaikan Objective → level berikutnya
→ Game Over → Main Menu atau play again melalui Lobby
```

Objective berisi urutan *task* yang dikerjakan kelompok. Cure adalah objek yang dibawa pemain dan dipasang pada *dock* untuk menjalankan proses terkait Objective.

### Pemilik data dan cakupan checkpoint

Bab ini memetakan tanggung jawab class Unreal dan sistem pemilik data. RecoverySubsystem mengumpulkan data tersebut dan menyimpan salinan yang bertahan saat level berganti.

| Kelompok | Isi yang dibahas |
| --- | --- |
| *Match* | Identitas *match*, versi *checkpoint*, dan level tujuan. |
| Pemain | Identitas, *inventory*, *equipment*, *active slot*, *ammo*, lokasi, dan statistik. |
| Objective | Definisi Objective, *current task*, status, dan *condition progress*. |
| Cure dan *dock* | Kondisi Cure, posisi, *health*, pembawa, *dock* terkait, dan sisa waktu proses. |
| Data yang dibuat ulang | *Enemy*, efek sementara, dan tampilan lokal mengikuti kebijakan *reset* atau dibangun dari data hasil *restoration*. |

Sistem *inventory*, senjata, *health*, *spectating*, dan UI dijelaskan sebagai konteks sumber data serta dampak *recovery*.

### Alur failover dan restoration

```text
Gameplay siap atau current task berubah
→ host membuat checkpoint dan mengirim backup
→ host disconnect
→ backup host membentuk replacement session
→ client mencari match yang sama dan bergabung ke recovery Lobby
→ pemain ready dan memulai permainan
→ level checkpoint dimuat dan objek yang diperlukan siap
→ data pemain, Cure/dock, dan Objective dipulihkan
→ hasil diteruskan ke client dan UI diperbarui
```

Rancangan membahas pencocokan identitas, duplikasi item, kelanjutan timer, dan urutan *restoration* agar data tidak tertimpa nilai awal level.

**Batas DOCX saat ini:** *backup* berada dalam *memory* satu *backup host* yang harus tetap berjalan. Mekanisme backend/database dan *recovery* setelah seluruh aplikasi ditutup belum masuk cakupan naskah. Cakupan ini perlu diselaraskan untuk buku final.

### Rencana pengujian dan evaluasi

Gauntlet menjalankan proses terpisah melalui Online Subsystem Null dan LAN dengan dua, tiga, dan empat pemain, lalu variasi *latency* dan *packet loss*. Pengujian Steam pada beberapa perangkat dilaporkan terpisah.

Rencana 35 skenario mencakup *session*/Lobby, *checkpoint*, kehilangan *host*, pencarian *session*, *restoration* data pemain dan dunia, UI, pergantian level, serta *recovery* berulang. Pelaksanaannya dilaporkan sesuai bukti yang tersedia.

| Metrik | Cara penilaian |
| --- | --- |
| *Recovery success rate* | Percobaan *recovery* lengkap yang berhasil dibagi seluruh percobaan yang masuk cakupan, dikali 100%. |
| *Reconnection success rate* | Upaya *client* yang mencapai *recovery Lobby* yang benar dibagi seluruh upaya yang diwajibkan, dikali 100%. |
| *Restoration accuracy* dan *mismatch* | Bandingkan hasil dengan *checkpoint* acuan; catat jumlah nilai sesuai dan berbeda, dengan toleransi yang ditetapkan. |
| *Recovery time* | Ukur durasi deteksi, pembentukan/koneksi *session*, dan *restoration*; pisahkan waktu menunggu tindakan pemain. |
| *Rollback* | Catat *progress* yang dipertahankan dan perubahan sesudah *checkpoint* yang hilang. |
| *Bandwidth* dan *backup overhead* | Ukur *traffic* per koneksi dan arah pengiriman, serta kontribusi pengiriman *checkpoint* atau selisih terhadap kondisi pembanding. |

Data CSV/JSON dan *network trace* mencatat konfigurasi, hasil, dan kegagalan tiap percobaan. Percobaan berhasil jika pemain yang diwajibkan kembali, level benar dimuat, dan *state* penting sesuai acuan. Percobaan yang melewati batas waktu tetap dihitung gagal.

## Bab 4 Hasil dan Pembahasan

Implementasi, konfigurasi eksperimen, hasil per skenario, jumlah pengulangan, perbandingan dengan kondisi tanpa *recovery*, dan analisis kegagalan. Hasil disajikan dalam tabel/grafik beserta keterbatasan pengujiannya.

## Bab 5 Kesimpulan dan Saran

Jawaban atas permasalahan berdasarkan hasil pengujian, batas keberhasilan sistem, dan saran berdasarkan masalah yang ditemukan.

## Daftar Pustaka dan Gambar

Literatur terkait dan sumber teknis, disertai gambar model *client-host*, alur permainan, distribusi *checkpoint*, *failover*, urutan *restoration*, dan penyajian hasil evaluasi.
