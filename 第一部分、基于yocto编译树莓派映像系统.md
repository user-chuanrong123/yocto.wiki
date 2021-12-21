第一步：更新系统软件：

     sudo apt update & sudo apt upgrade -y

第二步：安装yocto项目所需软件包

      sudo apt install -y gawk wget git-core diffstat zstd unzip texinfo gcc-multilib build-essential chrpath socat cpio python python3 python3-pip python3-pexpect xz-utils debianutils iputils-ping libsdl1.2-dev xterm

第三步：创建yocto项目

      mkdir ~/yocto && cd ~/yocto

第四步：在yocto目录克隆poky

      git clone git://git.yoctoproject.org/poky

第五步：在poky目录克隆树莓派层

       cd poky
       git clone git://git.yoctoproject.org/meta-raspberrypi

第六步：在poky目录设置环境

      source oe-init-build-env rpi-build

第七步：在poky目录增加树莓派层

      bitbake-layers add-layer meta-raspberrypi/

第八步：在poky目录下克隆

      git clone git://git.openembedded.org/meta-openembedded