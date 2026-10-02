# Lobby dan Ready State

## Tujuan

Lobby menampilkan pemain yang terhubung, menyimpan `Ready State`, dan memulai perpindahan ke Gameplay setelah semua pemain siap.

## Komponen Utama

- `ALobbyPlayerState`: menyimpan replicated property `bIsReady` untuk setiap pemain.
- `ALobbyGameState`: menyimpan `TotalPlayers`, `ReadyCount`, dan `bGameStarting`.
- `ALobbyMode`: menjalankan aturan server untuk login, logout, pengecekan ready, dan mulai game.
- `ULobbySubsystem`: menyediakan delegate sederhana untuk request ready dan leave; fungsi cache slot lama sudah deprecated.

## Alur Ready

```text
Owning Client menekan Ready
  -> request mencapai server
  -> ALobbyPlayerState::SetReady
  -> bIsReady berubah
  -> ALobbyGameState menghitung ulang ReadyCount
  -> replicated state memperbarui UI setiap client
```

Ketika `ReadyCount` mencapai jumlah pemain, `ALobbyMode` mengubah `bGameStarting`. Setiap client dapat menyelesaikan persiapan lokal, kemudian host memulai travel. Terdapat failsafe timer agar proses tidak tertahan tanpa batas.

## Multiplayer

`bIsReady`, jumlah pemain, jumlah pemain siap, dan status game mulai berasal dari server. Client menggunakan `OnRep` dan delegate untuk menampilkan perubahan.

## Relevansi Tugas Akhir

Lobby dapat digunakan untuk menguji konsistensi replicated state, pemain yang keluar ketika ready, dan keberhasilan seluruh pemain berpindah dari Lobby ke Gameplay.

## Source Code Utama

- `Source/Carnifall/Public/Core/PlayerState/LobbyPlayerState.h`
- `Source/Carnifall/Public/Core/GameState/LobbyGameState.h`
- `Source/Carnifall/Public/Core/GameMode/LobbyMode.h`
- `Source/Online/Public/Lobby/LobbySubsystem.h`

