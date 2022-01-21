### 1、选择版本：

  在Oracle官网上下载 https://www.oracle.com/java/technologies/javase/javase8-archive-downloads.html 下载版本
  注意版本一定要下载正确， 要不然会报无法识别二进制文件的错误， 树莓派是32位系统就下载32位JDK，64位系统就下载64位JDK
  我这里下载的版本是：jdk-8u202-linux-arm32-vfp-hflt.tar.gz 

### 2、解压tar.gz文件

  tar -zxvf  jdk-8u202-linux-arm32-vfp-hflt.tar.gz -C 指定目录

### 3、配置/etc/profile文件
 
  JAVA_HOME=/usr/local/java/jdk1.8.0_202

  PATH=$JAVA_HOME/bin:$PATH

  CLASSPATH=.:$JAVA_HOME/jre/lib/ext:$JAVA_HOME/lib/tools.jar

  export PATH JAVA_HOME CLASSPATH

### 4、使配置立即生效

  执行 source /etc/profile 使profile配置立即生效

### 5、测试是否安装好JDK

  终端输入 java -version 测试



