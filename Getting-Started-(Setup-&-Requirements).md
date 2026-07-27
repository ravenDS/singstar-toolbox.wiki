You're one step away from creating **your very own SingStar edition!** Please read the guides below to get familiar with SST and its interface.

## Initial Setup
Before using SingStar Toolbox, you need to install the **.NET 8.0 Desktop Runtime** from Microsoft. If it is not already installed on your computer, you will be prompted to download it automatically when launching the software.

Another **mandatory requirement** is to **download the latest version of ffmpeg.exe [(direct link for Win10/11)](https://www.gyan.dev/ffmpeg/builds/ffmpeg-git-full.7z)** and place it in the same folder as SingStar Toolbox.

## UltraStar Song Requirements
Before getting started, please make sure your UltraStar songs meet the following requirements:
- Each song **MUST** have **at least one video OR audio file**. Songs that use online videos are not supported.
- Each song **MUST** have artwork in **JPG, BMP, or PNG** format.

## Importing Songs
You can import one song at a time using the '**+**' button _(alternatively, File > Add Song)_, or import all songs in a directory by browsing to a folder _('**...**' button)_.
> Folder import includes all subdirectories.

Imported songs can be in UltraStar .txt format, [SST2 format](SST2-files-(PS2)), [SST3 format](SST3-files-(PS3)) or [SSTD format](SSTD-files-(PS3-&-PS4)).

You can also [convert songs from existing SingStar discs](https://github.com/RavenDS/singstar-toolbox/wiki/Importing-songs-from-existing-discs/) to the SST2 or SST3 format, or [convert DLC songs](Importing-DLC-songs) to the SSTD format.


## Navigating Songs & Workflow
- Songs can be moved in the list using the **up and down arrow buttons**. This determines their order in the PS2 in-game menu.
- Songs can be previewed using the **Play/Stop** button.
- If a song’s `.txt` file was edited after being added to the list, **refresh the song list** using **Songs > Refresh songs list**.

### Color Codes
- A song shown in **Blue** indicates [SST2 format](https://github.com/RavenDS/singstar-toolbox/wiki/SST2-files-(PS2)).
- A song shown in **Red** indicates [SST3 format](https://github.com/RavenDS/singstar-toolbox/wiki/SST3-files-(PS3)).

## Building Data
Once your song list is fully set up, select the target console (**PS2** or **PS3**) and click the **MAKE DISC** button.

Please refer to the corresponding articles for the next steps:
- [Building a disc (PS2)](https://github.com/RavenDS/singstar-toolbox/wiki/Building-a-disc-(PS2))
- [Building a song library (PS3, local)](https://github.com/RavenDS/singstar-toolbox/wiki/Building-a-Library-(PS3))
- [Updating an existing library (PS3, local or FTP)](Update-a-library-(PS3))