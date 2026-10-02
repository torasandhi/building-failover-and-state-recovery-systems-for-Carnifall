# Multiplayer UI dan Input

## Tujuan

UI menampilkan state gameplay yang sudah diterima local client. Input diproses oleh local `PlayerController`, lalu diteruskan ke Character atau component yang bertanggung jawab atas gameplay.

## UI

- `UUserInterfaceSubsystem` mengelola primary layout dan widget stacks.
- `UWidget_PrimaryLayout` menyimpan stack berdasarkan Gameplay Tag.
- `UWidget_ActivatableBase` menggunakan Common UI untuk activation dan deactivation.
- Widget class dapat dimuat secara async sebelum dimasukkan ke stack.
- Stack yang tersedia mencakup Frontend, Game HUD, Weapon HUD, Game Menu, dan Modal.

```text
Replicated state berubah
  -> OnRep atau delegate berjalan pada client
  -> local PlayerController atau widget membaca state terbaru
  -> widget diperbarui atau dimasukkan ke stack
```

UI tidak menjadi sumber kebenaran gameplay. Contohnya, Objective UI membaca replicated Objective Manager dan Weapon UI mengikuti weapon aktif milik player.

## Input

`APlayablePlayerController` memasang Enhanced Input mapping untuk local controller. Input kemudian dibroadcast melalui delegate seperti move, interaction, weapon attack, reload, equipment slot, ability, dan Cure action. Character dan component terkait melakukan bind ke delegate tersebut.

Input mapping dapat berubah sesuai context. Saat membawa Cure, weapon/equipment context dilepas dan Cure context ditambahkan. Pause menu memakai UI input mode tanpa mengubah shared match state.

## Multiplayer

Local input boleh memberi prediction atau mengirim Server RPC, tetapi hasil persistent gameplay tetap berasal dari server. Client lain tidak menjalankan UI atau input milik controller tersebut.

## Relevansi Tugas Akhir

Bagian ini menjelaskan batas antara local presentation dan replicated gameplay state. Pengujian perlu memastikan UI host dan client menampilkan data yang sama tanpa membuat mutation gameplay dari widget.

## Source Code Utama

- `Source/UI/Public/Subsystem/UserInterfaceSubsystem.h`
- `Source/UI/Public/Widgets/Widget_PrimaryLayout.h`
- `Source/Carnifall/Public/Core/PlayerController/PlayablePlayerController.h`
- `Source/Carnifall/Private/Core/PlayerController/PlayablePlayerController.cpp`

