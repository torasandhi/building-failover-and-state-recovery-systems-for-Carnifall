# Statistik Akhir dan Tampilan Game Over

## Tujuan

Sistem ini mengumpulkan statistik pemain selama Gameplay, membawanya melewati seamless travel, lalu menampilkan statistik akhir yang sama pada host dan client di GameOver. Server menentukan nilai statistik; client menerima hasilnya melalui replikasi `PlayerState`.

## Pengumpulan Statistik di Gameplay

`AGameplayPlayerState` menyiapkan empat entri dalam `AccumulatedStats`: `CLEAR_TIME`, `ENEMIES_KILLED`, `REVIVES`, dan `DAMAGE_DEALT`. Map ini hanya diubah pada server melalui `AddAccumulatedStat`. Kode C++ senjata menambah `DAMAGE_DEALT`, sedangkan alur revive memanggil penambahan `REVIVES`.

Waktu penyelesaian dihitung per level oleh `AGameplayMode`. Setelah seluruh `PlayerState` yang diharapkan siap, GameMode menyimpan `GetWorld()->GetTimeSeconds()` sebagai waktu mulai level. GameMode sudah berlangganan ke `UObjectiveManagerComponent::OnObjectiveStatusChanged` sejak `InitGameState`. Saat status menjadi `Success`, server menghitung selisih waktu, lalu menambah hasil yang sama ke `CLEAR_TIME` setiap `AGameplayPlayerState`. Waktu mulai ditandai selesai agar event berikutnya tidak menambah durasi dua kali.

Yang dibawa ke level berikutnya adalah **jumlah durasi**, bukan timestamp dari world sebelumnya. Dengan demikian, waktu loading dan waktu menunggu seluruh pemain siap di level berikutnya tidak dihitung. Pengukuran ini mengikuti game time dari `GetTimeSeconds`, sehingga pause dan time dilation memengaruhi hasilnya. Jika sesi berakhir karena seluruh pemain mati sebelum objektif berhasil, durasi level yang gagal tidak ditambahkan ke `CLEAR_TIME`.

## Perpindahan PlayerState dan Finalisasi

Perpindahan antarlevel menggunakan seamless travel. `ACarnifallPlayerStateBase::CopyProperties` menyalin `AccumulatedStats` dari `PlayerState` lama ke yang baru. Map kosong dari state sebelumnya tidak boleh menimpa empat entri default milik `AGameplayPlayerState`. Kasus ini pernah menyebabkan `FinalStats` kosong dan dicatat terpisah pada `19-FinalStats-Seamless-Travel.txt`.

Pada perpindahan Gameplay ke GameOver, `AGameOverMode::HandleSeamlessTravelPlayer` memanggil implementasi induk terlebih dahulu. Setelah data tersalin ke `AGameOverPlayerState` baru, fungsi tersebut memanggil `SubmitFinalStats`. Fungsi ini membentuk array `FinalStats` dari map `AccumulatedStats`, menyiarkan `OnFinalStatsChanged` di host, dan meminta pembaruan jaringan. `FinalStats` adalah replicated property dengan `OnRep_FinalStats`; client menyiarkan event yang sama saat data hasil replikasi tiba. Map `AccumulatedStats` sendiri bukan sumber tampilan yang direplikasi ke client.

## Mengatasi Perbedaan Urutan Inisialisasi

Submit saat `AGameOverPlayerState::BeginPlay` terlalu awal: `BeginPlay` dapat berjalan sebelum `CopyProperties` mengisi map pada `PlayerState` yang baru. Akibatnya, host menerima event dengan statistik kosong. Submit dipindahkan ke `AGameOverMode::HandleSeamlessTravelPlayer`, sesudah pemanggilan `Super`, sehingga data yang disubmit sudah disalin.

Urutan hadirnya `GameState`, `PlayerState`, widget, dan `FinalStats` juga dapat berbeda antara host dan client. `UWidget_GameOver` menangani urutan ini melalui tiga jalur:

1. Mendengarkan `GameStateSetEvent`, sekaligus memeriksa `GameState` yang sudah ada saat widget dibuat.
2. Mendengarkan `AGameOverGameState::OnGameOverPlayerStateAdded` dan membaca `PlayerArray` yang sudah ada ketika mulai berlangganan.
3. Mendengarkan `OnFinalStatsChanged` untuk tiap `AGameOverPlayerState`, lalu membangun ulang daftar saat hasil baru tersedia.

Saat membangun ulang, widget menghapus entri lama, melewati `PlayerState` yang `FinalStats`-nya masih kosong, membuat satu entri per pemain yang datanya sudah tersedia, dan membaca `CLEAR_TIME` untuk teks waktu penyelesaian. Setiap entri menampilkan nama pemain, revive, kill, dan damage. Pembaruan melalui event maupun pembacaan snapshot membuat widget tidak bergantung pada satu urutan replikasi tertentu dan mencegah entri ganda akibat pembaruan berulang.

## Alur Data

```text
Server Gameplay: aktivitas pemain dan objektif
  -> GameplayPlayerState.AccumulatedStats
  -> CopyProperties saat seamless travel
  -> GameOverPlayerState.AccumulatedStats
  -> SubmitFinalStats setelah Super::HandleSeamlessTravelPlayer
  -> GameOverPlayerState.FinalStats (replicated)
  -> host: OnFinalStatsChanged; client: OnRep_FinalStats
  -> Widget_GameOver membangun ulang tampilan
```

## Batas Verifikasi

Dokumen ini menjelaskan alur C++ yang dapat diperiksa. Pemicu perjalanan setelah objektif berhasil berada dalam alur Blueprint yang dijelaskan oleh pengembang, tetapi graph Blueprint tersebut belum diverifikasi dalam dokumen ini. Perubahan clear time dan tampilan GameOver juga belum diuji melalui build atau uji dua pemain setelah perubahan ini.

## Source Code Utama

- `Source/Carnifall/Private/Gameplay/GameplayMode.cpp`
- `Source/Carnifall/Private/Gameplay/GameplayPlayerState.cpp`
- `Source/Carnifall/Private/Shared/CarnifallPlayerStateBase.cpp`
- `Source/Carnifall/Private/GameOver/GameOverMode.cpp`
- `Source/Carnifall/Private/GameOver/GameOverPlayerState.cpp`
- `Source/Carnifall/Private/GameOver/GameOverGameState.cpp`
- `Source/Carnifall/Private/GameOver/Widget/Widget_GameOver.cpp`
- `Source/Carnifall/Private/GameOver/Widget/Widget_PlayerFinalStatsEntry.cpp`
