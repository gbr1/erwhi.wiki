based on this [odroid forum topic](https://forum.odroid.com/viewtopic.php?f=52&t=1674)
<br />
**NOTE: do everything as superuser (sudo su)<br />**
<br />
<br />
### 1. kernel updates<br />
`wget http://builder.mdrjr.net/tools/kernel-update.sh`<br />
`chmod +x kernel-update.sh`<br />
`sudo ./kernel-update.sh`<br /><br />

### 2. kernel sources in /usr/src/linux<br />
**NOTE: check version on github:<br />**
`wget https://github.com/hardkernel/linux/archive/odroidxu4-4.14.y.zip`<br />
`mv odroidxu4-4.14.y.zip /usr/src/linux.zip`<br />
`cd /usr/src`<br />
`7z x -y linux.zip`<br />
`ln -s linux-odroidxu4-4.14.y linux`<br /><br />

### 3. check kernel version<br />
**NOTE: extraversion should be with minus e.g. 4.14.5-92 -> extraversion is -92<br />**
`cd /usr/src/linux`<br />
`uname -a`<br />
now check and edit Makefile using nano<br />
`head Makefile`<br /><br />

### 4. copy required configuration<br />
`ll arch/arm/configs`<br />
`cp arch/arm/configs/odroidxu4_defconfig ./.config`<br /><br />

### 5. install ncurses library<br />
`apt-get install libncurses5-dev`<br /><br />

### 6. run kernel source configuration<br />
**NOTE: just exit<br />**
`make menuconfig`<br />
`make prepare`<br />
`make modules_prepare`<br /><br />

### 7. download driver<br />
`git clone https://github.com/lwfinger/rtl8188eu`<br /><br />

### 8. build it<br />
`cd rtl8188eu`<br />
`make clean`<br />
``CONFIG_RTL8188EU=m make -C /usr/src/linux M=`pwd` ``<br /><br />

### 9. copy it<br />
`cp 8188eu.ko /lib/modules/`uname -r`/kernel/drivers/net/wireless/`<br />
`depmod -a`<br />
`modprobe 8188eu`<br />
**NOTE: if errors appear use dmesg<br /><br />**

### 10. test wifi<br />
`lsmod`<br />
`iwlist wlan0 scan`<br /><br />

### 11. configure<br />
`nmtui`<br />
check using<br />
`nmcli c`<br />
`ifconfig -a`<br /><br />







