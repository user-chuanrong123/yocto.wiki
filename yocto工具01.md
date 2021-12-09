第一步：检查系统版本，目前yocto支持以下版本：

      Ubuntu 16.04 (LTS)
      Ubuntu 18.04 (LTS)
      Ubuntu 20.04 (LTS)
      Fedora 30
      Fedora 31
      Fedora 32
      CentOS 7.x
      CentOS 8.x
      Debian GNU/Linux 8.x (Jessie)
      Debian GNU/Linux 9.x (Stretch)
      Debian GNU/Linux 10.x (Buster)
      openSUSE Leap 15.1


第二步：下载poky

      git clone git clone -b honister git://git.yoctoproject.org/poky.git

第三步：在软件源中添加源

      sudo vim /etc/apt/source.list  编辑source.list文件
            添加deb http://cz.archive.ubuntu.com/ubuntu lucid main到source.list
      sudo apt-get update  更新源

第四步：如果你需要构建 Yocto 项目文档手册，则需要安装的包

      sudo apt install make python3-pip
      sudo pip3 install sphinx sphinx_rtd_theme pyyaml

第五步：安装“构建映像系统所需的包”

      sudo apt install gawk wget git diffstat unzip texinfo gcc build-essential chrpath socat cpio python3 python3-pip python3-pexpect xz-utils debianutils iputils-ping python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev pylint3 xterm python3-subunit mesa-common-dev zstd liblz4-tool

第六步：安装所需要的git, tar, Python, gcc版本

      git 1.8.3.1 或更高版本      查看版本命令： git --version        
      tar 1.28 或更高             查看版本命令： tar --version
      Python 3.6.0 或更高版本     查看版本命令： python
      gcc 5.0 或更高版本          查看版本命令： gcc -v

第七步：BitBake介绍

      BitBake 是一个通用的任务执行引擎， 在某些方面类似于 GNU Make。
      BitBake 根据提供的元数据执行任务。元数据存储在配方文件( .bb) 和追加文件 ( .bbappend) 、配置文件 ( .conf) 和底层包含 ( .inc) 文件以及类 ( .bbclass) 文件中。
      BitBake 有一个 fetcher 库， fetcher 这个库可以从不同的网站去获取源代码

      OpenEmbedded 叫做元数据集，主要用来构建和维护Linux发行版。 BitBake根据这个元数据集去执行任务， 所以BitBake也叫做任务执行器， 最初BitBake是OpenEmbedded的一部分，后来OpenEmbedded团队为了方便把他们分开。
      当然，BitBake还有许多其他的功能，这里不作多介绍，请查看官方文档：https://docs.yoctoproject.org/bitbake/bitbake-user-manual/bitbake-user-manual-intro.html#introduction

第八步：加载程序所需环境，执行poky目录下的oe-init-build-env文件，使bitbake生效，并创建build目录

      cd poky      
      sudo source oe-init-build-env