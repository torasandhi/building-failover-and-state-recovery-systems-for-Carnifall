# Game Flow dan Level Travel

## Tujuan

`UGameFlowSubsystem` menyediakan satu tempat untuk perpindahan antara Main Menu, Lobby, Gameplay, dan Game Over.

## Alur

```text
Main Menu
  -> TravelToLobby
  -> Lobby dibuka sebagai listen server

Lobby Host
  -> TravelToGameplay
  -> ServerTravel membawa host dan client ke Gameplay

Gameplay Host
  -> TravelToGameOver
  -> ServerTravel membawa seluruh pemain ke Game Over

Leave
  -> TravelToMainMenu
  -> pemain kembali ke Main Menu
```

Referensi map disimpan sebagai soft reference di `UCarnifallDeveloperSettings`. `TravelToLevel` memilih `ServerTravel` untuk perpindahan satu session multiplayer dan `OpenLevelBySoftObjectPtr` untuk membuka level lokal atau listen server.

## Multiplayer

Perpindahan Lobby ke Gameplay dan Gameplay ke Game Over dilakukan oleh server agar seluruh pemain mengikuti world yang sama. Lobby menggunakan opsi `listen` saat dibuka agar host menerima koneksi client.

## Relevansi Tugas Akhir

Sistem ini menunjukkan bahwa lifecycle session dan lifecycle world dipisahkan. Hal yang dapat diuji adalah keberhasilan semua client mengikuti server travel dan tetap terhubung setelah pergantian level.

## Source Code Utama

- `Source/Online/Public/GameFlow/GameFlowSubsystem.h`
- `Source/Online/Private/GameFlow/GameFlowSubsystem.cpp`
- `Source/CarnifallCore/Public/DeveloperSettings/CarnifallDeveloperSettings.h`

