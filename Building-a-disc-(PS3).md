Building **PS3 data** requires a one-time setup in order to work properly.

PS3 versions are technically superior to PS2 discs, as they can hold a **virtually unlimited number of songs** and **use less disk space** thanks to different video and audio formats.

- If you are building PS3 data for the first time, follow this guide.
- If you want to update an existing PS3 song library via FTP, [check out this article](FTP).

> While we use the term _"Disc"_ for consistency, we are not actually going to build a PS3 ISO.

## Requirements

### Disc Image
**A Base PS3 SingStar disc** is required for the initial setup. The correct way to do this is to obtain a disc and dump it from your PS3 Blu-ray drive using appropriate software.

At the time of writing, one edition is confirmed to work and is **the only one fully supported**:

> **BCES00617** - SingStar Starter Pack (Europe) — CRC32: `1CABE00C`

However, SST also supports decrypting other SingStar PS3 discs. Attempting to decrypt any other type of PS3 dump with SST will fail.

It does not matter whether your system is NTSC or PAL. Do not pick a base edition based on that factor.

_**Note:** Using other editions as a base will cause issues & incompatibilities._

### MultiMan/WebMAN
[**MultiMan**](https://store.brewology.com/ahomebrew.php?brewid=24) is required to launch the extracted folder on PS3. [**WebMAN**](https://github.com/aldostools/webman-mod/releases) is also an option.

### Internal Disk Storage
While the extracted ISO data can be launched from any drive, the **Song Library** (`FileSystem` folder) must be placed at the root of the internal PS3 hard drive. Please make sure there is enough free disk space for your intended use.

## Decrypting & Extracting Data
SST supports both encrypted and decrypted ISO images. Transfer to the PS3 must be done manually.
_Please make sure your computer has enough free disk space for the extraction before continuing._

- Open the **ISO** tab and select **Extract (+ Decrypt) ISO data...**
- Browse to the desired ISO file. SST will automatically prompt you to decrypt it if needed.
- When prompted to "prepare game data", choose yes
- Transfer the prepared game data folder to **/dev_hdd0/GAMES/** on your PS3 using your preferred method.

If all steps are followed correctly, the PS3 folder structure should be:

**/dev_hdd0/GAMES/BCES00617**

## Manual process
While decryption and extraction are automated, advanced users are free to handle this process themselves. Here is the detailed process in case you want to do it yourself:

- Decrypt/extract the ISO
- Once the process is complete, browse to **(extracted folder)/PS3_GAME/USRDIR/** and **delete all `.PKD` files**.
<br/>**DO NOT** remove `.PKF` files.
- Rename **(extracted folder)** to the game code (for example: **/BCES00617/**).
- Transfer this folder to **/dev_hdd0/GAMES/** on your PS3 using your preferred method.

If all steps are followed correctly, the PS3 folder structure should be:

**/dev_hdd0/GAMES/BCES00617**

You can now launch the extracted folder via MultiMan. The song list should be empty. The ISO and extracted folder can then be safely deleted from your computer.

## Building Data
Building PS3 data is straightforward. There are no additional options, as almost everything is handled by the PS3 at runtime.  
Language is set according to your system language, and menu music can be toggled in the in-game settings.

Please note that **all contents** of the selected output directory **will be deleted**. Make sure all important data has been backed up before selecting an output directory.

Once the build process is complete, follow the final step to transfer your new song library to your PS3.

## Transferring Data
The Song Library must follow a specific folder structure in order to be loaded by SingStar.

- Transfer the **FileSystem** folder to **/dev_hdd0/** on your PS3 using your preferred method.

If all steps are followed correctly, the final folder structure should be:

**/dev_hdd0/FileSystem/Export/config.xml**

> The folder names are case-sensitive. Make sure they are named exactly **/FileSystem/Export/**.

## Launching the Game
Launch SingStar via MultiMan/WebMAN. Your song library should now be available.

Enjoy!