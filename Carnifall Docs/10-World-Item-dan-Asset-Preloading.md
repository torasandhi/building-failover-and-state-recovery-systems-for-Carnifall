# World Item dan Asset Preloading

## Tujuan

Sistem world item menampilkan item yang dapat diambil pemain. Asset preloading mengurangi jeda visual ketika item atau weapon baru digunakan.

## Komponen Utama

- `AItemActor`: actor item di world dan implementasi `IInteractable`.
- `UItemDataAsset`: data jenis item, mesh, icon, item tags, dan `ItemAction`.
- `UItemAction`: perilaku saat item masuk inventory, equipped, atau unequipped.
- `UItemPreloadComponent`: mencari item di sekitar Character setiap 0,5 detik.
- `UAssetStreamingManager`: mengelola async load dengan request key.
- `AItemSpawner`: membuat item melalui server.

## Alur Pickup

```text
Character mendeteksi AItemActor di sekitar
  -> ItemPreloadComponent meminta preload asset item
  -> ItemAction menambahkan asset khususnya ke preload request

Pemain berinteraksi
  -> server memvalidasi pickup
  -> item masuk Inventory
  -> AItemActor menjadi tidak aktif atau kembali ke pool
  -> perubahan direplikasi ke client
```

Jika `ItemAction` adalah weapon action, `GetPreloadAssets` juga memasukkan asset dari `WeaponData`, seperti mesh, montage, SFX, VFX, dan weapon UI. Default items juga dipreload saat komponen dimulai.

`AItemActor` berasal dari `AFluxPoolActor`, sehingga actor dapat digunakan ulang melalui object pool. `Item` dan `bItemActive` direplikasi agar visual serta collision dapat mengikuti state server.

## Relevansi Tugas Akhir

Bagian multiplayer yang penting adalah server-authoritative pickup dan kesamaan state item aktif. Preloading dan pooling dapat dibahas sebagai dukungan performa, tetapi bukan bukti utama kebenaran replication.

## Source Code Utama

- `Source/Items/Public/Item/ItemActor/ItemActor.h`
- `Source/Items/Public/Item/ItemDataAsset.h`
- `Source/Carnifall/Public/Actors/Components/ItemPreloadComponent.h`
- `Source/CarnifallCore/Public/Asset/AssetStreamingManager.h`
