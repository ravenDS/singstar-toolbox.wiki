SST lets you import songs from SingStar DLC for later use in your custom edition.

DLCs must be decrypted using an user-specific key in order to be converted. More info below.

## Obtaining DLC songs
Downloaded DLC songs are located in this PS3 folder:

**`/dev_hdd0/game/BCES00011SINGSTARFAMILY/USRDIR/DownloadSong/`**

Transfer the `*.pkg.drm` files to your computer using your preferred method

## Obtaining DLC key (OpenPSID)
DLCs are encrypted using the user's PS3 OpenPSID as a key. There are various way to obtain the OpenPSID.

Using [webMAN MOD](https://github.com/aldostools/webman-mod/), users can obtain their PSID by accessing the following URL from another device while the PS3 is running:

**`http://(your-PS3-ip)/psid.ps3`**

**Example:** http://192.168.1.146/psid.ps3

[More info on the OpenPSID from PSdevWiki](https://www.psdevwiki.com/ps3/OpenPSID)

## Importing DLC songs
- Open the **DLC import** window from the **ISO / DLC** tab > **Import songs from DLC (.drm)..**
- Add as many DLC (.pkg.drm) as wanted to decrypt
- Enter the DLC key 
- DLCs will be decrypted & converted to SSTD files
- SSTD files can be [imported to the main grid](Getting-Started-(Setup-&-Requirements)#importing-songs)

