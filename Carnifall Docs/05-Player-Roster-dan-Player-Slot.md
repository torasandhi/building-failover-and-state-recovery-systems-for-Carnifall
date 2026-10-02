# Player Roster dan Player Slot

## Tujuan

Sistem player roster menyediakan daftar pemain yang stabil untuk Lobby dan Gameplay tanpa menyimpan daftar kedua di subsystem.

## Komponen Utama

- `APlayableGameState`: membaca `PlayerArray`, menyaring `APlayablePlayerState`, dan memberi slot kosong.
- `APlayablePlayerState`: menyimpan replicated property `PlayerSlot`.
- `OnPlayerListChanged`: memberi tahu UI bahwa daftar perlu dibaca ulang.
- `OnPlayerSlotUpdated`: memberi tahu perubahan slot milik satu pemain.

## Alur

```text
Pemain masuk
  -> Unreal menambahkan PlayerState ke PlayerArray
  -> APlayableGameState::AddPlayerState
  -> server mencari nomor slot yang belum digunakan
  -> PlayerSlot disimpan pada APlayablePlayerState
  -> PlayerSlot direplikasi
  -> UI membaca ulang daftar dan mengurutkannya berdasarkan slot
```

Nama pemain tetap berasal dari `APlayerState::PlayerName`. `PlayerSlot` hanya menentukan posisi pemain pada daftar; slot bukan nama dan bukan identitas akun.

Saat seamless travel mengganti PlayerState, `CopyProperties` meneruskan `PlayerSlot` ke PlayerState baru. Oleh karena itu, cache slot lama pada `ULobbySubsystem` sudah deprecated dan tidak lagi menyimpan roster.

## Multiplayer

Hanya server yang menetapkan slot. Client menerima slot dan nama melalui replication. `APlayableGameState` tersedia pada server dan setiap client sehingga UI dapat membaca player list lokal yang sudah disinkronkan.

## Relevansi Tugas Akhir

Sistem ini menunjukkan penggunaan state bawaan Unreal (`PlayerArray` dan `PlayerState`) tanpa membuat salinan data yang mudah berbeda antar-client.

## Source Code Utama

- `Source/Carnifall/Public/Core/GameState/PlayableGameState.h`
- `Source/Carnifall/Private/Core/GameState/PlayableGameState.cpp`
- `Source/Carnifall/Public/Core/PlayerState/PlayablePlayerState.h`
- `Source/Carnifall/Private/Core/PlayerState/PlayablePlayerState.cpp`
