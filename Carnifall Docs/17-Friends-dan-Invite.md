# Friends dan Invite

## Tujuan

Sistem Friends menyediakan daftar teman dari Online Subsystem, avatar cache, pengiriman session invite, dan penerimaan invite.

## Komponen Utama

- `UMultiplayerFriendsSubsystem`: membaca friends list, menyimpan hasil, mengambil avatar, dan mengirim invite.
- `FMultiplayerFriendInfo`: data yang digunakan UI untuk satu teman.
- `USessionSubsystem`: menerima callback ketika user menerima session invitation dan melanjutkan proses join.

## Alur

```text
UI meminta RefreshFriends
  -> Online Subsystem membaca friends list
  -> hasil disimpan pada CachedFriends
  -> OnFriendsUpdated memperbarui UI

Host memilih teman
  -> SendInvite
  -> platform mengirim session invitation

Teman menerima invite
  -> SessionSubsystem menerima callback
  -> join session dijalankan
  -> client travel ke host
```

Avatar disimpan dalam cache lokal agar data texture tidak perlu dibuat ulang setiap kali UI meminta avatar yang sama.

## Multiplayer

Friends list dan avatar adalah data lokal milik platform user. Invite menghubungkan user ke session, tetapi authoritative gameplay baru dimulai setelah user berhasil masuk ke server.

## Relevansi Tugas Akhir

Fitur ini dapat menjadi bagian dari evaluasi aksesibilitas session, terutama keberhasilan invite accepted dan join. Namun, pengujian harus membedakan kegagalan arsitektur game dari kegagalan layanan platform atau koneksi eksternal.

## Source Code Utama

- `Source/Online/Public/Friends/MultiplayerFriendsSubsystem.h`
- `Source/Online/Private/Friends/MultiplayerFriendsSubsystem.cpp`
- `Source/Online/Private/Session/SessionSubsystem.cpp`

