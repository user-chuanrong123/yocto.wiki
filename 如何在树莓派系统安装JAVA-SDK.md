### 选择版本：

  在Oracle官网上下载 https://www.oracle.com/java/technologies/javase/javase8-archive-downloads.html 下载版本
  注意版本一定要下载正确， 要不然会报无法识别二进制文件的错误， 树莓派是32位系统就下载32位JDK，64位系统就下载64位JDK
  我这里下载的版本是：jdk-8u202-linux-arm32-vfp-hflt.tar.gz 

### 2、BSP命名约定

  BSP 由基目录内的文件结构组成。总的来说，您可以将基目录、其文件结构和内容视为一个 BSP 层。 尽管不是严格要求。
  但 Yocto 项目中的 BSP 层使用以下完善的命名约定：
      meta-xxxx-xxxx     例：meta-bsp_root_name