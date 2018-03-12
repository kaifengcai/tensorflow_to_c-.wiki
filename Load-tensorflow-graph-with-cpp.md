环境配置：
系统安装 Bazel，Eigen，Protobuf

安装Bazel：
sudo apt-get update && sudo apt-get install bazel

[link for bazel install ](https://docs.bazel.build/versions/master/install-ubuntu.html)

安装Protobuf：
git clone https://github.com/google/protobuf.git    
brew install automake libtool  
./autogen.sh  
./configure  
make check  
make && make install  

[link for protubuf install](http://blog.csdn.net/xiangxianghehe/article/details/78928629)

安装 Eigen, 用于矩阵运算  
sudo apt install libeigen3-dev



