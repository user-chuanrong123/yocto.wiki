第一步：更新系统软件：

     sudo apt update & sudo apt upgrade -y

第二步：安装yocto项目所需软件包

      sudo apt-get install  gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath socat cpio python python3 python3-pip python3-pexpect xz-utils debianutils iputils-ping python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev pylint3 xterm zstd

      构建yocto项目文档手册所需的软件包
      sudo apt-get install make xsltproc docbook-utils fop dblatex xmlto

第三步：创建yocto项目

      mkdir ~/yocto && cd ~/yocto

第四步：在yocto目录克隆poky

      git clone -b  honister git://git.yoctoproject.org/poky

第五步：在poky目录克隆树莓派层

       cd poky
       git clone -b  honister  git://git.yoctoproject.org/meta-raspberrypi

第六步：在poky目录设置环境

      source oe-init-build-env rpi-build

第七步：在rpi-build目录增加树莓派层

      bitbake-layers add-layer ../meta-raspberrypi/

第八步：在poky目录下克隆OE

      git clone -b  honister  git://git.openembedded.org/meta-openembedded

第九步：添加OE中的层

      cd ~/yocto/poky/rpi-build
      bitbake-layers add-layer ../meta-openembedded/meta-oe/
      bitbake-layers add-layer ../meta-openembedded/meta-python/
      bitbake-layers add-layer ../meta-openembedded/meta-multimedia/
      bitbake-layers add-layer ../meta-openembedded/meta-networking/

第十步：在rpi-build目录下指定机器名称及编译时使用的线程数量

      vim /conf/local.conf
      MACHINE ?= "raspberrypi4-64"

      BB_NUMBER_THREADS = "8"
      PARALLEL_MAKE = "-j 8"
      
第十一步：编译映像系统
 
      cd rpi-build
      bitbake core-image-base

第十二步： 分支

      查看所有分支：
        git branch -a

      查看当前使用分支(结果列表中前面标*号的表示当前使用分支)       
        git branch

      切换分支
        git checkout 分支名

第十三：yocto官网

      https://git.yoctoproject.org/meta-raspberrypi/commit/?h=honister
      








