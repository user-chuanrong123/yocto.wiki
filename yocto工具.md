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

第三步：安装“构建映像系统所需的包”

      sudo apt install gawk wget git diffstat unzip texinfo gcc build-essential chrpath socat cpio python3 python3-pip python3-pexpect xz-utils debianutils iputils-ping python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev pylint3 xterm python3-subunit mesa-common-dev zstd liblz4-tool

第四步：