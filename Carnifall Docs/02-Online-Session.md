# Online Session

## Tujuan

Sistem ini menangani lifecycle multiplayer session: membuat, mencari, bergabung, memulai, mengakhiri, meninggalkan, dan menghancurkan session.

## Komponen Utama

- `USessionSubsystem`: `GameInstanceSubsystem` yang tetap tersedia selama perpindahan level.
- `FCFSessionCreateParams`: parameter pembuatan session.
- `FCFSessionSearchParams`: filter pencarian session.
- `FCFSessionSearchResult`: hasil pencarian yang aman digunakan oleh Blueprint.
- Online Subsystem: layanan dasar Unreal yang menjalankan operasi session.

## Alur Utama

```text
CreateSession
  -> kirim pengaturan ke Online Subsystem
  -> callback selesai
  -> simpan Room Code dan broadcast hasil

FindSessions
  -> Online Subsystem mencari session
  -> hasil dikonversi dan disimpan di cache
  -> UI menerima daftar session

JoinSession
  -> Online Subsystem menyelesaikan alamat server
  -> PlayerController melakukan ClientTravel
```

`CurrentState` mencegah beberapa operasi session berjalan bersamaan. Delegate `Started` dan `Complete` memberi informasi kepada UI tanpa membuat UI mengatur session secara langsung. Sistem juga menangani session invitation yang diterima pengguna.

## Multiplayer

Host membuat listen-server session. Client menemukan atau menerima invite, kemudian masuk melalui connect string dari Online Subsystem. Karena subsystem berada pada `GameInstance`, state operasi session tidak hilang hanya karena world berganti.

## Relevansi Tugas Akhir

Sistem ini dapat dievaluasi melalui `Session Creation Success Rate`, `Session Find Success Rate`, `Session Join Success Rate`, serta keberhasilan leave dan destroy pada beberapa kondisi jaringan.

## Source Code Utama

- `Source/Online/Public/Session/SessionSubsystem.h`
- `Source/Online/Private/Session/SessionSubsystem.cpp`
- `Source/Online/Public/Session/SessionTypes.h`

