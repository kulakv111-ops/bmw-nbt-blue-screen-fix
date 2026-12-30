# BMW NBT: blue screen fix and "USB not readable" map update fix

[Українська версія](README.uk.md)

A real repair case: BMW F11, original NBT head unit (HU_NBT, **not** NBT Evo), December 2026.

**Short answer**

- **Blue screen:** four SWFL firmware parts were missing. Flashing them with E-Sys, with HTTP transfer turned off, brought the menu back.
- **Map update fails about 3 seconds after Start with "USB not readable":** the `nav` folders were missing on the head unit's hard disk. Creating `/mnt/share/nav` and `/mnt/data/nav` over SSH fixed it.

## Symptoms

1. The NBT shows a blue screen and the menu never loads, but HU_NBT (diagnostic address 0x63) still answers over ENET.
2. After the firmware is repaired, the NBT detects the map USB drive and asks for the activation code. About 3 seconds after Start it says the USB device is not readable.

## Cause

- **Confirmed:** four SWFL parts were missing from the unit. The blue screen went away once they were flashed.
- **Confirmed:** there was no `nav` folder on the disk. Maps installed once it was created.
- **Likely, not proven:** it all started with an accidental "Prepare HDD/SSD" (HDD replacement) run, which formats the NBT disk. Navigation disappeared after it, then the blue screen came. The disk was not replaced; the unit was repaired with its original one.

## Fix 1: blue screen

E-Sys failed with `UPDATE_ERROR ... HTTP-Server 0`. The NBT requested the file with a double slash in the path (`/IStufenFlash//SWFL_...`), and the E-Sys 25.10 HTTP server did not handle it.

1. Check that HU_NBT answers in E-Sys over ENET.
2. Read and save FA and SVT. Compare the SVT with the full NBT firmware set to see which SWFLs are missing.
3. In E-Sys open **TAL-Processing > Parameters** and tick **Deactivate HTTP-Transmission**. Flashing then uses UDS.
4. Build a TAL for **HU_NBT only**. Flash the missing SWFLs one at a time, one TAL each. In this case: `00001FAB`, `000021D2`, `00001E6B`, `00002219`, all version 3.13.1.
5. The blue screen was gone and the main menu appeared after these four.
6. Code the NBT (here CAFD `00000DED`). Navigation was greyed out before coding.

Part numbers depend on your unit and version. Take them from your own SVT, not from this list.

> **Warning:** use an external power supply on the car battery while flashing. This repair was done without one and worked, but a voltage drop can kill the unit.

## Fix 2: maps will not install, "USB not readable"

The message was misleading. The same error appeared with an SSD and two USB sticks, with both FAT32 and NTFS. The installer had nowhere to write.

What was on the NBT disk, seen over SSH:

| Path | Found | Meaning |
| --- | --- | --- |
| `/mnt/data` | Only `.boot`, a link `iba` and an empty `iba.nbt` | Map partition is empty, no `nav` folder |
| `/mnt/share` | `car`, `conn`, `multimediafile`, `ons`, `speech` | Normal working folders, but no `nav` |
| `/mnt/quota/mm` | Full set of folders | Media and music import work |
| `/var/opt/nav/nav_db.ini` | Entry for the old Europe East Next 2024 map | Leftover: the map files themselves are gone |

Steps:

1. Log in to the NBT over SSH as root.
2. Check for the `nav` folders: `ls -la /mnt/share /mnt/data`
3. If they are missing, create them. `/mnt/data` is mounted read-only, so remount it for writing first:

```sh
mkdir /mnt/share/nav
chmod 777 /mnt/share/nav
mount -uw /mnt/data
mkdir /mnt/data/nav
chmod 777 /mnt/data/nav
mount -ur /mnt/data
```

4. Start the map update from USB again. You need a valid map activation code.

The `mkdir` and `chmod` commands match what was done. The exact remount commands were not recorded; the ones above are standard QNX syntax.

`nav_db.ini` did not need manual editing. `iba` and other unfamiliar files were left alone.

### USB layout

- Keep folders `1` to `5` in the root of the drive, together with `config.nfm`, the `.pkg` and the `.pkg.sig`. Do not merge the contents of the folders into the root: the NBT then does not see the update.
- One large stick is not required. This 28 GB map was installed in three parts: folders 1+2, then 3+4, then 5, with the three service files on every stick.
- Afterwards `/mnt/data/nav` held about 30 GB and the map opened normally.

## What not to do

- Do not run "Prepare HDD/SSD" or HDD replacement unless you are really replacing the disk.
- Do not flash a whole-car TAL when only the NBT is broken.
- Do not run `create_hdd.sh` with `-i`, `-c partition` or `-c format`: it wipes the disk.
- Do not run the diagnostic routines `PARTITION_HDD` (F015) or `NAVI_MAP` (A03A) blindly. The first partitions the disk, the second deletes the map.
- Do not pull the disk without a reason. It is locked with an ATA password and could not be read on a laptop.
- Do not post your VIN or FSC codes when asking for help.

## Disclaimer

This describes one car. Flashing can permanently damage the head unit. You do this at your own risk.
