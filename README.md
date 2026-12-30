# Ninja Cop Saizou: Redone v1.0

By RetchERezzed

Patch-only release for the original Japanese Famicom/NES game. Download the ZIP from [Releases](../../releases/tag/v1.0).

The other edition is available at [Ninja Cop Saizou: English Translation](https://github.com/RetchERez/Ninja-Cop-Saizou-English-Translation).

<p align="center">
<img src="images/screenshot-1.png" alt="Ninja Cop Saizou: Redone, picture 1" width="32%">
<img src="images/screenshot-2.png" alt="Ninja Cop Saizou: Redone, picture 2" width="32%">
<img src="images/screenshot-3.png" alt="Ninja Cop Saizou: Redone, picture 3" width="32%">
</p>

## Patch readme

Ninja Cop Saizou - Redone v1.0
By RetchERezzed

Apply ONE included BPS patch to your own clean Ninja Cop Saizou (Japan) NES file, including its 16-byte header. Do not patch Wrath of the Black Manta or apply on top of another patch. A BPS patcher checks the source checksum.

Clean Japanese full-file CRC32: 62EEB523
Clean Japanese payload CRC32: 9E777EA5
Clean Japanese full-file SHA-256: 090821ddd6526b307d4adc6fe5153535baf23c39ed5195160e1d67be02dca288

Known limitations
- One original Stage 3 letter is translated and displayed in an isolated test, but its normal in-game access has not been established. It has not been proven inaccessible.
- One original Stage 2 secret record has not been located or proven inaccessible. Its possible effect on a full secret count is unverified.
- The English presentation changes dialogue and letter duration. Some music and sound timing, and some top-edge graphics during native bank switches, differ from the Japanese recording. In one faithful FCEUX campaign comparison, the upper playfield differed on 40 of 102,733 aligned gameplay frames; all 17 monitored gameplay fields matched. Audio waveforms are not identical.
- Tested in emulators; physical hardware has not been tested. Emulator and hardware timing can differ.

Both choices include the English translation. Apply only one to the clean Japanese ROM.
- redone-default.bps: Boss Rush appears on the title menu after a genuine ordinary campaign clear during the powered session.
- redone-boss-rush-unlocked.bps: Boss Rush is available from the title immediately.
The original hidden Boss Rush code remains available. The menu unlock is session-only and does not create battery-backed saves. On the title menu use Left/Right or Select to choose and Start to enter.

Redone includes the airborne-throw movement correction, direct Left/Right selection on the Ninpo group screen, rescue rewards and result counts, cues at verified secret walls, and an additional message for rescuing all 18 children. In the Ninpo group screen A opens the original submenu where available, B returns, and Start exits. Original staff credits remain.

Testing: FCEUX libretro SVN 1a4f550d completed ordinary and 18-child perfect campaigns in both variants. A recorded hidden Boss Rush and sampled secret and continue routes were also checked. The exact release's Mesen results are described below.

Normal edition
Output SHA-256: 8f531007907af8e1d81eb52e00cc2342387af302518d7fc7bca72c41eb0496c3
BPS SHA-256: 514d5df6e8588d7be0905d9742003367256715462145f3f44b8302ee18b4dceb

Boss Rush unlocked edition
Output SHA-256: eda42180ccc771b3fc377d3897f147f123cd0d7e374b7cc66b110933a0813a00
BPS SHA-256: a346a64433fa66a9899963a214cc2b663461e0d8c1c1dc809d8979fe787dfef9

Mesen 2.2.1: each recorded perfect campaign completed; 6 of 6 selected checkpoints matched FCEUX in each edition for sampled game state and nametable bytes. This is not continuous full-screen or hardware verification.

---

Unofficial fan project. Ownership, reuse and warranty: [legal notice](LEGAL.md)
