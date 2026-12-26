# HAZE Package Joiner

Large PS5 and PS4 game updates download from Sony's servers in numbered pieces
(`..._0.pkg`, `..._1.pkg`, `..._2.pkg` and so on). HAZE Package Joiner puts the pieces back
together into one installable `.pkg` and checks the result. It works for any game and any number of pieces.
Small packages such as add-ons come as a single `NAME.pkg` with its `NAME_sc.pkg`; the joiner puts those two
together the same way.

## Download

**[Download HazePackageJoiner.exe](https://github.com/haze7714/HAZE-PACKAGE-JOINER/releases/latest/download/HazePackageJoiner.exe)** (also in this repo's file list and on the [Releases](../../releases) page)
and run it. Nothing needs to be installed or unzipped. It runs on 64-bit Windows 10 and 11.

## How to use it

1. **Download every numbered piece of one update (or the single `.pkg` of a small add-on), and its `_sc.pkg`,** into the same folder (for
   example from the update's page on Prospero Patches: every "Download Piece PKG" button, plus **SC**
   under Additional Files). Don't rename the files.
2. **Optional, recommended:** also save the update's `.json` file into the same folder. Its link is
   the same as the `_0.pkg` link with `_0.pkg` replaced by `.json`. With it, every piece is checked
   against Sony's own sizes and SHA-256 hashes before the package is saved.
3. Open `HazePackageJoiner.exe` and click **Choose parts folder…**.
4. If the folder holds more than one update, pick the one you want in the **Package** list.
5. Click **Choose output folder…**. To put the package straight on a USB drive, choose the drive's top folder.
   For a single-piece add-on, choose a folder other than the downloads folder: the joined package has the same name as the piece.
6. Click **Join and verify package** and wait for **Package ready**.

## Good to know

- **Don't skip the `_sc.pkg`.** It holds the package's title and info and goes at the end of the
  package. Without it the PS5 shows the package as unknown. The joiner checks the package header and
  won't start if a PS5 package needs an `_sc.pkg` that is missing.
- **Your downloads are never changed.** The pieces are only read. The finished package is written
  under a temporary name and only appears once it has been read back and checked.
- **USB drives must be exFAT.** A FAT32 drive cannot hold a file over 4 GB, and the joiner tells you
  before it starts if the drive is FAT32 or too full.
- **If a piece is missing**, the joiner names it and won't start.
- **Check the update before you install it.** The joiner doesn't download anything and doesn't know
  whether an update matches your game, region or console firmware. Make sure the update's required
  firmware is not higher than your console's.
