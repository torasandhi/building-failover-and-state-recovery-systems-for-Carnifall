# Inventory dan Equipment

## Tujuan

Inventory menyimpan item yang dimiliki Character. Equipment menentukan item instance mana yang ditempatkan pada slot dan item mana yang sedang aktif.

## Inventory

`UInventoryComponent` menggunakan `FItemSlotArray` dengan Unreal `Fast Array Replication`. Perubahan item dapat dikirim sebagai delta, sehingga array tidak harus selalu dikirim ulang seluruhnya.

Setiap `FItemSlot` memiliki `SlotID` berupa `FGuid`. `SlotID` adalah identitas item instance. `ItemData` hanya menjelaskan jenis item, sehingga dua item dengan data asset yang sama tetap dapat dianggap sebagai dua instance berbeda.

## Equipment

`UEquipmentComponent` menyimpan:

- `EquippedSlots`: pasangan equipment slot tag dan `SlotID`;
- `ActiveSlot`: slot yang sedang dipilih;
- hubungan dengan `InventoryComponent` untuk mengambil item instance yang benar.

## Alur Singkat

```text
Pickup item
  -> server menambah FItemSlot ke Inventory
  -> Fast Array mengirim perubahan ke client
  -> Equipment menempatkan item equippable pada slot
  -> ActiveSlot direplikasi
  -> Character mengaktifkan action milik item tersebut

Drop atau swap
  -> owning client mengirim Server RPC
  -> server mengubah Inventory dan Equipment
  -> item actor dimunculkan kembali di world
```

Sistem juga memiliki `CaptureLoadout` dan `RestoreLoadout`. Ketika pemain bleed out dan menjadi dead, inventory, equipped slots, dan active slot dapat disimpan pada `AGameplayPlayerState` untuk digunakan kembali oleh flow respawn pada masa depan.

## Multiplayer

Add, remove, drop, swap, active slot, dan pemulihan loadout dilakukan server. Client menampilkan hasil berdasarkan replicated array dan `OnRep_ActiveSlot`.

## Relevansi Tugas Akhir

Sistem ini dapat diuji melalui pickup bersamaan, duplicate item data dengan `SlotID` berbeda, stacking, swap, drop, dan konsistensi inventory pada seluruh client.

## Source Code Utama

- `Source/Items/Public/Item/InventoryComponent.h`
- `Source/Items/Public/Item/Structs/ItemSlot.h`
- `Source/Items/Public/Item/Structs/ItemSlotArray.h`
- `Source/Items/Public/Equipment/EquipmentComponent.h`

