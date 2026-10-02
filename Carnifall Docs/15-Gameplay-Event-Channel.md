# Gameplay Event Channel

## Tujuan

`UGameplayEventChannel` memungkinkan feature modules mengirim notification tanpa mengetahui class penerima. Sistem ini terutama digunakan untuk menghubungkan gameplay event dengan Objective System.

## Struktur Payload

`FGameplayEventPayload` memiliki:

- `EventTag`: jenis kejadian;
- `SubjectTag`: jenis object atau subjek;
- `ValueType`: `None`, `Integer`, `Boolean`, atau `Struct`;
- nilai yang sesuai dengan `ValueType`.

Payload dibungkus dengan `FInstancedStruct`, sehingga satu jenis event channel dapat membawa generic payload tanpa membuat fungsi broadcast terpisah untuk setiap tipe nilai.

## Alur

```text
Feature system pada server
  -> membuat FGameplayEventPayload
  -> GameplayEventChannel::Broadcast
  -> ObjectiveManager yang sudah bind menerima payload
  -> ObjectiveManager mencocokkan event dengan condition aktif
  -> hasil progress disimpan dalam replicated state
```

Contoh publisher adalah world item dan Cure dock. Publisher tidak perlu mengambil reference langsung ke `UObjectiveManagerComponent` dan module tersebut tidak perlu bergantung pada module `Objective`.

## Batas Multiplayer

Event channel adalah notification lokal dan tidak direplikasi. Karena itu, gameplay event authoritative harus dibroadcast pada server. Yang dikirim ke client adalah hasil persistent state dari Objective Manager, bukan event channel itu sendiri.

## Relevansi Tugas Akhir

Sistem ini dapat dibahas sebagai cara mengurangi coupling antar-module tanpa mengorbankan server authority atau late-join support.

## Source Code Utama

- `Source/CarnifallCore/Public/Events/GameplayEventChannel.h`
- `Source/CarnifallCore/Public/Events/GameplayEventPayload.h`
- `Source/Objective/Private/ObjectiveManagerComponent.cpp`
