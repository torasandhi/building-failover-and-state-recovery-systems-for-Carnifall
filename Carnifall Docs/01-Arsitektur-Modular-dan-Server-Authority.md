# Arsitektur Modular dan Server Authority

## Tujuan

Carnifall membagi fitur gameplay ke beberapa module agar setiap sistem memiliki tanggung jawab yang jelas dan tidak saling bergantung secara bebas.

## Struktur Module

```text
CarnifallCore
  -> fondasi umum: Gameplay Tags, interfaces, event payload, asset streaming

Feature modules
  -> Online, Items, Weapons, Cure, Objective, UI, Systems

Carnifall
  -> menghubungkan feature modules melalui Character, PlayerController,
     PlayerState, GameState, dan GameMode milik game
```

`CarnifallCore` tidak bergantung pada module gameplay. Feature modules menggunakan fondasi umum dari `CarnifallCore`. Module `Carnifall` menjadi integration bridge ketika beberapa sistem perlu bekerja bersama. `Weapons` boleh bergantung pada `Items` karena weapon menggunakan item dan equipment framework.

## Server Authority

Persistent gameplay state diubah oleh server. Client hanya mengirim permintaan melalui Server RPC ketika dibutuhkan. Setelah server menerima dan memvalidasi permintaan, hasilnya disimpan dalam replicated property.

```text
Owning Client Input
  -> Server RPC
  -> Server memvalidasi dan mengubah state
  -> Property direplikasi
  -> OnRep berjalan pada client
  -> UI, VFX, atau presentasi diperbarui
```

Multicast RPC digunakan untuk presentasi sementara, bukan sebagai satu-satunya sumber persistent state. Pola ini membuat late-joining client tetap menerima kondisi terbaru dari replicated property.

## Relevansi Tugas Akhir

Struktur ini menjadi dasar argumen bahwa arsitektur Carnifall mendukung multiplayer co-op: aturan gameplay tetap dikendalikan server, state dapat disinkronkan ke semua client, dan feature modules dapat dikembangkan tanpa membuat dependency dua arah yang tidak diperlukan.

## Source Code Utama

- `Source/Carnifall/Carnifall.Build.cs`
- `Source/CarnifallCore/CarnifallCore.Build.cs`
- seluruh `.Build.cs` pada feature modules

