# Dokumentasi Tugas Akhir Carnifall

Folder ini merangkum sistem Carnifall yang berhubungan dengan Tugas Akhir bertema arsitektur multiplayer **client-host**, **server-authoritative**, dan **replication** pada game co-op empat pemain.

Dokumentasi ini dibuat berdasarkan source code C++ saat ini. Perilaku Blueprint yang tidak dapat dibaca dari source code tidak dianggap sebagai fakta di dalam dokumen.

## Daftar Dokumentasi

1. [Arsitektur Modular dan Server Authority](01-Arsitektur-Modular-dan-Server-Authority.md)
2. [Online Session](02-Online-Session.md)
3. [Game Flow dan Level Travel](03-Game-Flow-dan-Level-Travel.md)
4. [Lobby dan Ready State](04-Lobby-dan-Ready-State.md)
5. [Player Roster dan Player Slot](05-Player-Roster-dan-Player-Slot.md)
6. [PlayerState dan Gameplay Ability System](06-PlayerState-dan-Gameplay-Ability-System.md)
7. [Health dan Player Life State](07-Health-dan-Player-Life-State.md)
8. [Spectating](08-Spectating.md)
9. [Inventory dan Equipment](09-Inventory-dan-Equipment.md)
10. [World Item dan Asset Preloading](10-World-Item-dan-Asset-Preloading.md)
11. [Weapons](11-Weapons.md)
12. [Dash Ability](12-Dash-Ability.md)
13. [Cure](13-Cure.md)
14. [Objective](14-Objective.md)
15. [Gameplay Event Channel](15-Gameplay-Event-Channel.md)
16. [Multiplayer UI dan Input](16-Multiplayer-UI-dan-Input.md)
17. [Friends dan Invite](17-Friends-dan-Invite.md)
18. [Rencana Evaluasi Multiplayer](18-Rencana-Evaluasi-Multiplayer.md)
19. [Catatan Bug FinalStats saat Seamless Travel](19-FinalStats-Seamless-Travel.txt)
20. [Statistik Akhir dan Tampilan Game Over](20-Statistik-Akhir-dan-Game-Over.md)

## Fokus untuk Laporan

Bagian yang paling kuat untuk dibahas sebagai hasil Tugas Akhir adalah:

- pembagian tanggung jawab antara server dan client;
- sinkronisasi persistent state menggunakan replicated property dan `OnRep`;
- penggunaan RPC untuk permintaan dari owning client;
- pemisahan sistem melalui gameplay modules dan `Gameplay Event Channel`;
- pengujian session, konsistensi state, propagation delay, RPC, dan bandwidth.
