# Dash Ability

## Tujuan

`UGA_Dash` memberi gerakan dash yang responsif menggunakan Gameplay Ability System.

## Alur

```text
PlayerController menerima input Dash
  -> broadcast Player.Ability.Dash
  -> Character meminta ASC mengaktifkan ability dengan tag tersebut
  -> UGA_Dash menentukan arah dari acceleration atau input terakhir
  -> CommitAbility memeriksa dan menerapkan cooldown
  -> LaunchCharacter menjalankan dash
```

Jika Character berada di tanah, `GroundedDashUpwardStrength` menambahkan sedikit dorongan ke atas agar gerakan dash terlihat lebih jelas. Jika tidak ada input arah, dash menggunakan forward vector Character.

## Cooldown dan Multiplayer

Ability memakai `LocalPredicted`, sehingga owning client mendapat respons cepat sementara GAS tetap menyinkronkan activation dengan server. `UGA_DashCooldown` adalah duration Gameplay Effect selama tiga detik dan memberikan cooldown tag `Player.Cooldown.Dash`.

## Relevansi Tugas Akhir

Dash dapat menjadi contoh pengujian kemampuan predicted: respons local client, persetujuan server, cooldown konsisten, dan hasil movement replication yang terlihat oleh pemain lain.

## Source Code Utama

- `Source/Carnifall/Public/Core/Abilities/GA_Dash.h`
- `Source/Carnifall/Private/Core/Abilities/GA_Dash.cpp`
- `Source/Carnifall/Public/Core/Effects/GA_DashCooldown.h`
- `Source/Carnifall/Private/Core/Effects/GA_DashCooldown.cpp`

