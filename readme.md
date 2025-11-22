Phone is Bhima but vayu softwares works perfectly (download Vayu indian firmware)

flash the stock rom (FASTBOOT one through linux just extract the zip and run flash_all.sh)

note : do not flash a file named flash and LOCK something it will relock the bootloader etc and can lead to hard brick!

POCO X3 Pro India	Stable	**Fastboot one**	V14.0.2.0.TJUINXM	Android13.0	

Device: POCO X3 Pro India
Codename: vayu
Version: V14.0.2.0.TJUINXM
Branch: Stable
Type: Fastboot #(not the recovery one)
Size: 4.4 GB
link : https://xmfirmwareupdater.com/miui/vayu/stable/V14.0.2.0.TJUINXM/#google_vignette


Once on stock MIUI flash latest TWRP for Android 15 its version 3.7.1-12
tg link : https://t.me/PocoX3ProUpdates/2213
download link : https://github.com/grepfox/Action-TWRP-Builder/releases/tag/15236327526

flahed twrp now flash the latest crdroid rom
crdroid11 (android 15) - v11.9

once installed Android 15, then 

Make a backup of boot,image(these 2 are main),modem efs,dtbo,persist,etc in twrp

follow this guide for installing windows :
```
https://github.com/Kumar-Jy/WOAInstaller/releases/tag/Vayu_WinInstaller
```

1. Boot to fastboot 

and install this modded TWRP recovery:

https://github.com/n00b69/woa-vayu/releases/tag/Recovery

2. Goto Advance - terminal and enter command partition $ [Replace $ with the size in GB you want for Windows, Ex. - for 40GB type partition 40] (do not add GB at the end.)
(I gave 60GB)
3.If it asks you to run it once again, do so

Reboot to System.

4. In the Android 15 download latest magisk (mine v29) and then boot to recovery and flash magisk.zio first and then install magisk.apk(if needed)
5. Again go back to recovery and flash the latest firmware though it already should work cause of stock rom still once again

link : https://xmfirmwareupdater.com/firmware/vayu/#google_vignette

stable	V14.0.2.0.TJUINXM	13.0	India (Note : v14.0.3.0 is for global , if flashed the global stock rom then use that firmware)

Note : again Make a backup of boot,image(these 2 are main),modem efs,dtbo,persist,etc in twrp

Now, we can see 2 Partition 60Gb for android and same for windows

Time to install windows 
- r8 works fine for win 23H2 (https://github.com/Kumar-Jy/WOAInstaller/releases/download/Vayu_WinInstaller/Vayu_WinInstaller_R8.3.2_310725.zip)
- download the arm windows file ESD file(23H2) and wininstaller
- ESD file should be in the Download folder of your phone storage and wininstaller can also be downloads folder
- go to recovery and simply flash the wininstaller it will work and then boot to android once done and use woa helper to switch between them

debugging:

anything went wrong while installing windows 

- boot to modded twrp (this will restore the boot.img it made when flashing windows)
Open terminal and type 
```
dd if=/sdcard/backup/boot.img of=/dev/block/by-name/boot
```
restart , it will boot to android 15 as normal
- then again goto recovery 
Open terminal and type 
```
format
```
it will delete the corrupted windows data completely, you will see full storage that allocated in the twrp for windows again

-try  reinstalling

- if having 0 mb internal storage error then  

Open terminal and type 
```
parted /dev/block/sda p free
```
this will most prob deleted the win partition and make internal storage full

- flash the modded twrp recovery again and do these steps again if still not working 

support groups on tg :
https://t.me/wininstaller
https://t.me/WaLoVayu
