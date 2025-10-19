Type these commands in the source directory:
```
./linguas.sh
echo $?
```
```
./bootstrap
echo $?
```
```
mkdir -p temp/inst
```
```
./configure --with-platform=efi --target=x86_64 --prefix="$PWD/temp/inst"
    --disable-werror # if failed
echo $?
```
Output should looks like:
```
*******************************************************
GRUB2 will be compiled with following components:
Platform: x86_64-efi
With devmapper support: Yes
With memory debugging: No
With disk cache statistics: No
With boot time statistics: No
efiemu runtime: No (not available on efi)
grub-mkfont: Yes
grub-mount: Yes
starfield theme: Yes
With DejaVuSans font from /usr/share/fonts/TTF/DejaVuSans.ttf
With libzfs support: Yes
Build-time grub-mkfont: Yes
With unifont from /usr/share/fonts/misc/unifont.bdf
With liblzma from -llzma (support for XZ-compressed mips images)
With stack smashing protector: No
*******************************************************
```
Then:
```
make
echo $?
```
```
make install
echo $?
```
```
echo "configfile \${cmdpath}/grub.cfg" > temp/grub0.cfg
temp/inst/bin/grub-mkstandalone -O x86_64-efi --locales=zh_CN --compress=xz -o temp/grubx64sa.en-cn.xz.efi --modules="part_msdos part_gpt fat btrfs exfat ext2 ntfs ntfscomp iso9660 udf lvm http tftp f2fs hfs hfsplus hfspluscomp minix minix2 minix3 squash4 ufs1 ufs2 xfs zfs" "boot/grub/grub.cfg=temp/grub0.cfg"
```
Note that all modules are included in the embedded memdisk. The `--modules` list is to "pre-load" modules in order to find `${cmdpath}/grub.cfg`.

The result image file is at `temp/grubx64.efi`.
