# [Meitou Client] It. Tickles. Me. Port

**[Report a bug or suggest a fix](https://github.com/dxseba/Meitou-ItTicklesMe/issues/new) · [Open issues](https://github.com/dxseba/Meitou-ItTicklesMe/issues) · [Submit a pull request](https://github.com/dxseba/Meitou-ItTicklesMe/compare)**

[Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3841647083)

# It. Tickles. Me (port)

Port of the RE_Kenshi stumble-spam fix (workshop 3731488940). A melee hit whose stagger damage (cut + blunt + pierce + extra stun) is below a share
(default 0.33) of the victim's stumble threshold no longer starts a light stagger; heavy staggers are unchanged. Settings: on/off and the share.
The share's default is read, as the original reads it, from a LOCATIONAL_DAMAGE record named `It Tickles Me - Light Stagger Ratio` (its
`affects move speed`, clamped 0..1) when the original's data mod is loaded; a value set on the settings page wins over it.

Hook: an `IBlowReactionFilter` answers `None` for a melee blow the game reacts to as `Light` when its `StaggerDamage` is under share x `Threshold`
(and the threshold is above 0). No Harmony patches.

- **Verified** against the original DLL (decompiled): it hooks `Character::_startStumble` and skips it when the hit has a source and an attacker,
  the threshold (`calculateStumbleThresholdDamageAmount`) is above 0, the summed damage (four `Damages` components, each floored at 0) is below the
  threshold and below ratio x threshold; the record name, field and 0..1 clamp, default 0.33. Bolts stagger only heavy in Meitou, so the melee
  path is the only light one.
- **Observed** (2026-11-18, windowed sandbox, user play, with the earlier Harmony version of the same rule): weak hits no longer stagger; with the
  filter off they do. The hook version is not checked in game.

## Shared co-op (Meitou 0.46.2)

Install matching builds on the server and clients. The server determines stagger reactions. Both clients observed the same threshold ratio and suppressed hit count with `tickles-status`, including a filtered hit in Free Clans PvP.

## Build this port

Install the .NET 11 SDK and clone [MeitouClient](https://github.com/VlcekM/MeitouClient) alongside this repository. For a different location set `MEITOU_CLIENT_PATH` to the engine checkout. From this repository run

```sh
dotnet build mods/ItTicklesMe/Meitou.ItTicklesMe.csproj -c Release
```

The project builds the code for this port. Install the original mod and any required assets separately as described above.
