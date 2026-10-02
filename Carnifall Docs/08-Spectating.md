# Spectating

## Tujuan

Spectating memungkinkan pemain yang sudah `Dead` melihat perspective pemain lain yang masih `Alive`.

## Pembagian Tanggung Jawab

- `AGameplayPlayerState` hanya menyimpan dan mereplikasi `LifeState`.
- `AGameplayController` memilih target dan mengatur camera milik local player.
- `GameState::PlayerArray` hanya digunakan sebagai sumber daftar calon target.
- `GameMode` tidak memilih target spectating.

## Alur

```text
LifeState direplikasi menjadi Dead
  -> GameplayController menerima OnPlayerLifeStateChanged
  -> server melakukan UnPossess
  -> local controller membaca GameState::PlayerArray
  -> pilih PlayerState lain yang Alive dan memiliki Pawn
  -> SetViewTarget ke Pawn tersebut
  -> Server_SetSpectateTarget menyamakan view target pada server
```

`SpectateNextPlayer` dan `SpectatePreviousPlayer` mengganti target secara melingkar. Controller mengikat event ke target saat ini. Jika target mati atau pawn dihancurkan, controller memilih target hidup berikutnya. Jika tidak ada target valid, view kembali ke controller sendiri.

Server juga diberi tahu tentang target yang dipilih. Hal ini membantu Unreal mereplikasi view rotation milik pawn yang ditonton kepada owning client, sehingga camera client mengikuti rotasi target.

## Multiplayer

Pemilihan target dilakukan oleh local `PlayerController` karena camera hanya relevan bagi pemain tersebut. Server tetap memvalidasi target melalui Server RPC. Tidak ada replicated manager tambahan untuk daftar spectator.

## Relevansi Tugas Akhir

Sistem ini dapat diuji pada host dan client untuk memastikan perpindahan perspective, pergantian target, kematian target, dan kondisi tidak ada pemain hidup menghasilkan state yang sama dan camera yang benar.

## Source Code Utama

- `Source/Carnifall/Public/Core/PlayerController/GameplayController.h`
- `Source/Carnifall/Private/Core/PlayerController/GameplayController.cpp`
- `Source/Carnifall/Public/Core/PlayerState/GameplayPlayerState.h`

