## 入门
* [cmake文档]([步骤 1：CMake 入门 — CMake 4.2.0 文档 - CMake 构建系统](https://cmake.com.cn/cmake/help/latest/guide/tutorial/Getting%20Started%20with%20CMake.html))
---
### 创建一个CMakeLists.txt
```Linux
touch CMakeLists.txt
``` 


```cmake
cmake_minimum_required(VERSION 3.23) # cmake最小版本，查看方式cmake --version
project(MyProjectName)
add_executable(可执行程序名 源文件名) #生成一个可执行程序
```


### cmake中set的使用

set可将源文件名打包
```cmake
set(src_list add.c sub.c mult.c)
add_executable(app ${src_list}) # 生成可执行程序app文件
```
设置c++标准
```cmake
set(CMAKE_CXX_STANDAN 14) #设置c++14的标准
```
指定输出的路径
```cmake
set(HOME /home/robin/linux/cmake)
set(EXECUTABLE_OUTPUT_PATH ${HOME}/bin)
```
1、定义一个变量用于储存一个绝对路径
2、将拼接好的路径设置给`EXECUTABLE_OUTPUT_PATH`
