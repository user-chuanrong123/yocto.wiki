第一步：格式化SD卡

      mkfs.ext4 /dev/sdb1

第二步：取消挂载

      sudo umount /dev/sdb1

第三步：解压core-image-base-raspberrypi4-64.wic.bz2文件得到core-image-base-raspberrypi4-64.wic文件

      bunzip2 /home/tang/yocto/poky/rpi-build/tmp/core-image-base-raspberrypi4-64.wic.bz2

第四步：烧录系统到SD卡

      sudo dd if=/home/tang/yocto/poky/rpi-build/tmp/deploy/images/raspberrypi4-64/core-image-base-raspberrypi4-64.wic of=/dev/sdb

第五步：拔出SD卡插入到树莓派卡槽中， 启动树莓派即可。