1. 环境配置：
# 系统安装 Bazel，Eigen，Protobuf

# 安装Bazel：
sudo apt-get update && sudo apt-get install bazel

[link for bazel install ](https://docs.bazel.build/versions/master/install-ubuntu.html)

# 安装Protobuf：
git clone https://github.com/google/protobuf.git    
brew install automake libtool  
./autogen.sh  
./configure  
make check  
make && make install  

[link for protubuf install](http://blog.csdn.net/xiangxianghehe/article/details/78928629)

安装 Eigen, 用于矩阵运算  
sudo apt install libeigen3-dev

2. 下载编译tensoeflow源代码：
# 从github下载tensorflow源代码  
git clone --recursive https://github.com/tensorflow/tensorflow  


  
## 进入根目录后编译  
./configure
一路回车
# 编译生成.so文件, 编译C++ API的库 (建议)  
bazel build //tensorflow:libtensorflow_cc.so  
  
# 也可以选择,编译C API的库  
bazel build //tensorflow:libtensorflow.so  

# 在等待30多分钟后, 如果编译成功，在tensorflow根目录下出现 bazel-bin, bazel-genfiles 等文件夹, 按顺序执行以下命令将对应的libtensorflow_cc.so文件和其他文件拷贝进入 /usr/local/lib/ 目录
mkdir /usr/local/include/tf  
cp -r bazel-genfiles/ /usr/local/include/tf/  
cp -r tensorflow /usr/local/include/tf/  
cp -r third_party /usr/local/include/tf/  
cp -r bazel-genfiles/tensorflow /usr/local/include/tf/  
cp -r bazel-bin/tensorflow/libtensorflow_cc.so /usr/local/lib/ 
cp -r bazel-bin/tensorflow/libtensorflow_framework.so /usr/local/lib/ 

2. C++API调用模型和编译

g++ -std=c++11 -o tfcpp_demo -I/usr/local/include/tf -I/usr/local/include/eigen3 -g -Wall -D_DEBUG -Wshadow -Wno-sign-compare -w  `pkg-config --cflags --libs protobuf` -L/usr/local/lib -ltensorflow_cc -ltensorflow_framework main.cpp ann_model_loader.cpp




