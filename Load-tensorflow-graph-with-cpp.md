# 1. 环境配置：  
OS Platform and Distribution (e.g., Linux Ubuntu 16.04):  
Linux Ubuntu 16.04  
TensorFlow version (use command below):  
1.6.0  
Python version:  
3.6.1  
Bazel version (if compiling from source):  
0.11.1  
protobuf version:  
3.5.1
GCC/Compiler version (if compiling from source):  
5.4.1  
CUDA/cuDNN version:  
N/A  
GPU model and memory:  
N/A  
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
[Ubuntu14.04下安装protobuf 2.6.1](http://blog.csdn.net/lwplwf/article/details/76532804)  

# 安装 Eigen, 用于矩阵运算  
sudo apt install libeigen3-dev  
[ubuntu16.04+eigen3安装](https://www.cnblogs.com/newneul/p/8256803.html)

# 2. 下载编译tensoeflow源代码：
从github下载tensorflow源代码  
git clone --recursive https://github.com/tensorflow/tensorflow   
进入根目录后编译  
./configure  
一路回车  
编译生成.so文件, 编译C++ API的库  
bazel build //tensorflow:libtensorflow_cc.so  
bazel build //tensorflow:libtensorflow_framework.so  
编译成功，在tensorflow根目录下出现 bazel-bin, bazel-genfiles 等文件夹, 按顺序执行以下命令将对应的libtensorflow_cc.so文件和其他文件拷贝进入 /usr/local/lib/ 目录  
mkdir /usr/local/include/tf  
cp -r bazel-genfiles/ /usr/local/include/tf/  
cp -r tensorflow /usr/local/include/tf/  
cp -r third_party /usr/local/include/tf/  
cp -r bazel-genfiles/tensorflow /usr/local/include/tf/  
cp -r bazel-bin/tensorflow/libtensorflow_cc.so /usr/local/lib/ 
cp -r bazel-bin/tensorflow/libtensorflow_framework.so /usr/local/lib/ 

# 2. C++API调用模型和编译  
下载main function 等:  
[link for main function ](https://github.com/kaifengcai/tensorflow_to_c-)  
cd 到上一步下载的文件的目录下编译:  
g++ -std=c++11 -o tfcpp_demo -I/usr/local/include/tf -I/usr/local/include/eigen3 -g -Wall -D_DEBUG -Wshadow -Wno-sign-compare -w  `pkg-config --cflags --libs protobuf` -L/usr/local/lib -ltensorflow_cc -ltensorflow_framework main.cpp ann_model_loader.cpp

# BUG 1
 main.cpp:9:10: fatal error: 'tensorflow/core/public/session.h' file not found   
原因: 这个应该就是编译阶段没有找到之前编译好的tensorflow_cc.so 文件，检查-I和-L的路径参数

# BUG 2
fatal error: 'google/protobuf/stubs/common.h' file not found 
没有成功安装 protobuf文件 

# BUG 3
/usr/local/include/tf/third_party/eigen3/unsupported/Eigen/CXX11/Tensor:1:10: fatal error: 'unsupported/Eigen/CXX11/Tensor' file not found
原因： 没有安装或找到Eigen的路径 

# BUG 4 
nsync_cv.h: No such file or directory
原因：mutex.h 文件引用路径不全
解决：
sudo find / -name nsync_cv.h
找到 nsync_cv.h 和 nsync_mu.h 的路径
替换 /usr/local/include/tf/tensorflow/core/platform/default/mutex.h 的头文件为nsync_cv.h 和 nsync_mu.h 的路径  
例如:  
#include "tensorflow/contrib/makefile/downloads/nsync/public/nsync_cv.h"  
#include "tensorflow/contrib/makefile/downloads/nsync/public/nsync_mu.h"  
[参考链接](https://github.com/kaldi-asr/kaldi/issues/1898)

# 3.运行  
运行可执行文件，输入参数 model_path指向之前的包含参数的模型文件 [nn_model_frozen.pb](https://github.com/kaifengcai/tensorflow_to_c-/blob/master/nn_model_frozen.pb)， 输入13 featrue 的值  
model_path=${folder_dir}/nn_model_frozen.pb    
./tfcpp_demo ${model_path} 45.39599991 8.120588303 0.896000028 0.904999971 0.898000002 62.44499969 127.1699982 62.57600021 0.123000003 0.748000026 0.708999991 67.13899994 4.762000084  

# 4.参考链接

[Tensorflow C++ 编译和调用图模型](http://blog.csdn.net/rockingdingo/article/details/75452711)  
[freeze_graph.py 整合模型文件和权重文件](http://blog.csdn.net/czq7511/article/details/72452985)  
[Tensorflow C++库的编译和使用方法](http://blog.csdn.net/xinchen1234/article/details/78750079)  
[Exporting trained TensorFlow models to C++ the RIGHT way](https://medium.com/@hamedmp/exporting-trained-tensorflow-models-to-c-the-right-way-cf24b609d183)  
[bug for "undefined reference to `tensorflow::SessionOptions::SessionOptions()"](https://github.com/tensorflow/tensorflow/issues/12539)









