附上顺利编译安装完成的过程
------

### 0x01. 环境
```
> 系统：windows-10-wsl2-ubuntu20.04
> CPU: i5-9600KF
> 内存：16G
> 全程时间：10分钟（make -j4）
```

### 0x02. 安装并启用gcc-10为默认编译器：
```
sudo apt update -y
sudo apt upgrade -y
sudo apt install -y build-essential
sudo apt install -y gcc-10 g++-10 cpp-10
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-10 100 --slave /usr/bin/g++ g++ /usr/bin/g++-10 --slave /usr/bin/gcov gcov /usr/bin/gcov-10
```
### 0x03. 安装git-lfg
```
curl -s https://packagecloud.io/install/repositories/github/git-lfs/script.deb.sh | sudo bash
sudo apt install git-lfs
git lfs install
```

### 0x04. 安装依赖
```
apt install -y \
libsdl2-dev \
libsdl2-image-dev \
libsdl2-mixer-dev \
libsdl2-ttf-dev \
libsdl2-gfx-dev \
libpng-dev \
liblua5.3-dev \
libfltk1.3-dev
```

### 0x05. clone到本地：
```
$ git clone https://github.com/etorth/mir2x.git
$ cd mir2x
```

### 0x06. 有3处需要手动修改

- 1. 文件 `mir2x/CMakeLists.txt` : 调整C++版本

`SET(CMAKE_CXX_STANDARD 23)`

改为

`SET(CMAKE_CXX_STANDARD 20)`

- 2. 文件 **mir2x/client/src/CMakeLists.txt**：15行：

`TARGET_LINK_LIBRARIES(client ${LUA_LIBRARIES} )`

改为：

`TARGET_LINK_LIBRARIES(client ${LUA_LIBRARIES} ${CMAKE_DL_LIBS} )`

- 3. 文件 **mir2x/client/src/sdldevice.hpp**：补上`std::mutex`头文件
```
#pragma once
#include <array>
#include <vector>
#include <algorithm>
#include <unordered_map>
//补上 std::mutex 头文件
#include <mutex>
#include <SDL2/SDL.h>
```

### 0x07. 开始编译(make -j4 启动4线程编译)：
```
$ mkdir build
$ cd build
$ cmake .. -DCMAKE_INSTALL_PREFIX=install
$ make -j4
$ make install
```