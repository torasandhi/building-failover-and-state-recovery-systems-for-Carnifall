# Health dan Player Life State

## Tujuan

Sistem ini memisahkan health umum dari aturan hidup pemain. `UHealthComponent` dapat digunakan oleh actor lain, sedangkan `AGameplayPlayerState` mengatur alur khusus pemain: `Alive`, `Downed`, dan `Dead`.

## Health Umum

`UHealthComponent` menyimpan `CurrentHealth`, `MaxHealth`, `CharacterState`, dan informasi penyebab kematian. Semua state utama direplikasi. Damage diterapkan oleh server melalui `ReceiveDamage`.

Secara default, actor langsung menjadi dead saat health mencapai nol. Untuk pemain, `bAutoDieWhenHealthReachesZero` dimatikan karena zero health harus masuk ke `Downed` terlebih dahulu.

## Alur Pemain

```text
Server menerima damage
  -> CurrentHealth mencapai 0
  -> AGameplayPlayerState mendeteksi perubahan health
  -> LifeState: Alive -> Downed
  -> server menyimpan BleedOutEndServerTime
  -> pemain masih dapat bergerak dengan kecepatan crawl

Bleed out selesai
  -> loadout disimpan
  -> HealthComponent menjadi Dead
  -> LifeState: Downed -> Dead
  -> PlayerController masuk ke spectating
```

`RecoverDownedPlayer` disediakan untuk interaksi revive/pick-up pemain downed. Fungsi tersebut menghapus timer, memulihkan health, dan mengembalikan `LifeState` ke `Alive`. Revive pemain yang sudah `Dead` belum menjadi bagian dari flow saat ini.

## Multiplayer

Perubahan health, timer bleed out, dan `LifeState` ditentukan server. Client menghitung sisa bleed out menggunakan synchronized server time. `OnRep_LifeState` menjalankan presentasi dan pembatasan ability pada client.

## Relevansi Tugas Akhir

Sistem ini cocok untuk menguji state transition, sinkronisasi timer, konsistensi status antar-client, dan late join ketika pemain sedang downed.

## Source Code Utama

- `Source/Carnifall/Public/Actors/Components/HealthComponent.h`
- `Source/Carnifall/Public/Core/PlayerState/GameplayPlayerState.h`
- `Source/Carnifall/Private/Core/Character/CarnifallPlayerCharacter_LifeState.cpp`

