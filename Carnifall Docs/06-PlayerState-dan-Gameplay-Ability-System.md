# PlayerState dan Gameplay Ability System

## Tujuan

Carnifall menempatkan `AbilitySystemComponent` dan `HealthComponent` pada `APlayablePlayerState`. State tersebut tetap terhubung dengan pemain walaupun playable pawn berubah selama permainan atau seamless travel.

## Pembagian Tanggung Jawab

- `APlayablePlayerState` memiliki `AbilitySystemComponent`, `HealthComponent`, dan `PlayerSlot`.
- `AGameplayPlayerState` menambahkan `LifeState`, bleed out, dan penyimpanan loadout.
- `ACarnifallPlayerCharacter` menjadi avatar yang bergerak dan menjalankan ability.
- `APlayablePlayerController` menerima input lokal dan meneruskannya melalui delegate.

## Alur GAS

```text
Server PossessedBy
  -> Character mendapatkan PlayerState dan ASC
  -> InitAbilityActorInfo(PlayerState, Character)
  -> server memberikan default abilities

Client OnRep_PlayerState
  -> Character mendapatkan ASC yang direplikasi
  -> InitAbilityActorInfo(PlayerState, Character)

Input
  -> PlayerController broadcast ability tag
  -> Character meminta ASC mengaktifkan ability dengan tag tersebut
```

Default ability hanya diberikan server untuk mencegah ability ganda. Weapon abilities juga menggunakan ASC yang sama, tetapi diberikan dan dilepas sesuai weapon aktif.

## Replication

ASC menggunakan replication mode `Mixed`. Persistent player state berada pada PlayerState, sedangkan Character tetap menjadi avatar actor yang menjalankan gerakan, animasi, interaction, weapon, inventory, equipment, dan Cure.

## Relevansi Tugas Akhir

Desain ini dapat dibahas sebagai pemisahan antara identitas/state pemain dan pawn yang sedang dikendalikan. Pengujian dapat memeriksa bahwa ability tersedia pada host dan client serta tidak diberikan dua kali setelah possession atau travel.

## Source Code Utama

- `Source/Carnifall/Public/Core/PlayerState/PlayablePlayerState.h`
- `Source/Carnifall/Public/Core/PlayerState/GameplayPlayerState.h`
- `Source/Carnifall/Private/Core/Character/CarnifallPlayerCharacter_Abilities.cpp`

