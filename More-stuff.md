# Fastboot

> Fastboot requires replacing the little kernel (lk) that can be downloaded from the Fairphone website. After that,
booting with volume up+power will present you with a choice menu to boot into normal, recovery or fastboot mode.

Source: https://forum.xda-developers.com/showpost.php?p=55076272&postcount=69 (typos fixed)

Meaning, that the file `lk.bin` in the `FP1-Fairphone_OS_v1_8_7_Image_2015081400.zip` archive (md5: `2d7a2e804b976624dfc89707dd9a546b`) from [the Fairphone OS downloads for Fairphone 1 site](https://support.fairphone.com/hc/en-us/articles/201189497-Fairphone-OS-downloads-for-Fairphone-1) can be flashed to the `uboot` partition on the FP1 (command: `dd if=/lk.bin of=/dev/uboot`)

# Partition layout file generation

```
export MTK_PLATFORM=MT6589
export PROJECT=ahong89_wet_jb2
export MTK_LCA_PRJ=no
export MTK_PAGE_SIZE=2K
export MTK_EMMC_SUPPORT=yes
export MTK_SHARED_SDCARD=yes

perl ./mediatek/build/tools/ptgen/MT6589/ptgen.pl
```
Reference: https://github.com/keesj/alps-fairphone-gpl/commit/db3064c34e6e70e337bf98c278decc59b19b9104

Uses the sheet called `emmc eng` in the file `mediatek/build/tools/ptgen/MT6589/partition_table_MT6589.xls` to generate the files:
```
mediatek/misc/MT6589_Android_scatter_emmc.txt
mediatek/custom/ahong89_wet_jb2/common/partition_define.h
mediatek/config/ahong89_wet_jb2/configs/EMMC_partition_size.mk
/out/MBR EBR1 EBR2
```
