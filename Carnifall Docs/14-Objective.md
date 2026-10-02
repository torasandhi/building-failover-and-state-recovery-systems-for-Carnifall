# Objective

## Tujuan

Objective System mengatur objective yang terdiri dari task berurutan. Setiap task memiliki satu atau lebih condition yang diperbarui oleh gameplay event.

## Komponen Utama

- `UObjectiveManagerComponent`: berada pada `AGameplayGameState` dan menyimpan state objective match-wide.
- `UObjectiveDataAsset`: berisi tasks dan daftar event channels.
- `AObjectiveSetupActor`: memilih Objective Data untuk level dan memulai objective pada server.
- `FObjectiveTaskDefinition`: nama, deskripsi, mode condition, dan daftar conditions.
- `FObjectiveConditionProgress`: progress runtime untuk condition aktif.

## Alur

```text
ObjectiveSetupActor BeginPlay pada server
  -> mencari ObjectiveManagerComponent pada GameState
  -> InitializeObjective(ObjectiveData)
  -> bind ke configured Gameplay Event Channels
  -> StartObjective dan aktifkan task pertama

Gameplay system broadcast event
  -> Objective Manager memeriksa task aktif
  -> cocokkan EventTag, SubjectTag, dan ValueType
  -> perbarui Integer atau Boolean progress
  -> jika condition selesai, lanjut ke task berikutnya
  -> setelah task terakhir, status menjadi Success
```

Mode `All` membutuhkan seluruh conditions selesai. Mode `Any` hanya membutuhkan salah satu condition. Progress selalu dibangun ulang ketika task baru aktif.

## Multiplayer

Objective hanya diubah server. `ObjectiveData`, `CurrentTaskIndex`, `ObjectiveStatus`, dan `CurrentConditionProgress` direplikasi. Delegate berbasis `OnRep` memperbarui UI client dan mendukung late join. `OnTaskCompleted` khusus server; delegate current task, progress, status, dan updated tersedia pada server serta client.

## Relevansi Tugas Akhir

Sistem ini menunjukkan replicated match-wide state dan komunikasi lintas-module tanpa dependency langsung. Pengujian dapat memeriksa urutan task, progress serentak, duplicate event, dan late join.

## Source Code Utama

- `Source/Objective/Public/ObjectiveManagerComponent.h`
- `Source/Objective/Public/ObjectiveTypes.h`
- `Source/Objective/Public/ObjectiveDataAsset.h`
- `Source/Objective/Public/ObjectiveSetupActor.h`
- `Source/Carnifall/Public/Core/GameState/GameplayGameState.h`

