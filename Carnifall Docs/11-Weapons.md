# Weapons

## Tujuan

Sistem Weapons menghubungkan equipment, weapon data, Gameplay Ability System, ammo, damage, projectile, dan presentation effect.

## Komponen Utama

- `UWeaponComponent`: menyimpan weapon aktif, resource/ammo, weapon state, asset cache, dan ability handles.
- `UWeaponData`: konfigurasi damage, attack rate, spread, magazine size, reload time, trace distance, abilities, dan soft asset references.
- `UItemAction_Weapon`: mengaktifkan atau menonaktifkan weapon ketika item equipped.
- `UGA_FireHitscan`, `UGA_FireProjectile`, `UGA_Melee`, `UGA_Reload`, dan `UGA_AimDownSight`.
- Gameplay Cues: menampilkan VFX, SFX, dan animation presentation.

## Alur Equip

```text
Equipment memilih item weapon
  -> UItemAction_Weapon::OnItemEquipped
  -> WeaponComponent menerima WeaponData
  -> state weapon direplikasi
  -> asset lokal dimuat secara async
  -> server memberikan weapon abilities ke ASC
  -> weapon UI diperbarui pada owning client
```

## Alur Hitscan

```text
Owning client menembak
  -> Local Predicted Gameplay Ability berjalan
  -> client menghitung trace dan mengirim Target Data
  -> server melakukan trace sendiri
  -> server menerapkan damage dari hasil validasinya
  -> replicated health menjadi hasil gameplay utama
  -> Gameplay Cue menampilkan efek tembakan
```

Ammo/resource dan weapon state direplikasi. Projectile asli dibuat oleh server, sedangkan presentasi projectile untuk pemain lain dapat dikirim melalui unreliable multicast.

## Relevansi Tugas Akhir

Weapons adalah contoh penting client prediction dengan server validation. Pengujian dapat memeriksa fire rate, ammo, reload, damage, target mismatch, packet loss, dan konsistensi hasil pada host serta client.

## Source Code Utama

- `Source/Weapons/Public/WeaponComponent.h`
- `Source/Weapons/Public/WeaponData.h`
- `Source/Weapons/Private/WeaponAbilities/Firing/GA_FireHitscan.cpp`
- `Source/Weapons/Private/WeaponAbilities/Firing/GA_FireProjectile.cpp`
- `Source/Weapons/Private/WeaponAbilities/Melee/GA_Melee.cpp`

