# Cure

## Tujuan

Cure adalah objective object utama yang dapat diambil, dibawa, dijatuhkan, ditanam pada dock, diperbaiki, dan dihancurkan.

## Komponen Utama

- `ACureActor`: menyimpan health dan state `Ground`, `Carried`, `Planted`, atau `Destroyed`.
- `UCureComponent`: dipasang pada Character dan menangani carry, drop, plant, repair, serta input mapping.
- `UCureDockComponent`: menerima Cure, menyimpan timer cleansing, dan menerbitkan event objective.

## Alur

```text
Pemain berinteraksi dengan Cure
  -> server memvalidasi pickup
  -> CureState menjadi Carried
  -> CurrentCure pada CureComponent direplikasi

Pemain melakukan plant
  -> owning client mengirim Server RPC
  -> server mencari dock terdekat
  -> CureState menjadi Planted
  -> CureDock memulai timer berdasarkan server time

Timer selesai
  -> server menjalankan gameplay event
  -> state dock dan timer direplikasi untuk client
```

Ketika Cure dibawa, `UCureComponent` meminta owning client mengganti input mapping. Saat Cure dilepas, equipment dan weapon mapping dapat digunakan kembali.

## Replication dan Delegate

State Cure, health, carrier, dock, dan timer end time direplikasi. Delegate pada `UCureDockComponent` dipisahkan menjadi server-authoritative gameplay event dan presentation event yang juga muncul pada client melalui `OnRep`.

## Relevansi Tugas Akhir

Cure menguji interaksi beberapa pemain pada satu shared actor, ownership, RPC, state transition, synchronized timer, dan late join ketika Cure sudah carried atau planted.

## Source Code Utama

- `Source/Cure/Public/CureActor.h`
- `Source/Cure/Public/CureComponent.h`
- `Source/Cure/Public/CureDockComponent.h`

