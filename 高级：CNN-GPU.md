# 前言
在 [PR#764 修复cnn人脸检测](https://github.com/yoshiko2/Movie_Data_Capture/pull/764) 中提到

>以CUDA方式跑cnn模型速度很快，但需要nvidia显卡硬件，且dlib模块需要手动编译安装，pip3默认安装的dlib无法开启CUDA GPU加速。

并提供了测试cuda是否开启的命令：
```
PS Z:\> python -c "import dlib;print(dlib.DLIB_USE_CUDA);print(dlib.cuda.get_num_devices());print(dlib.__version__)"
True
1
19.23.99
```

但没有给出如何启用cuda进行人脸识别剪裁封面的具体教程。那么我来补全这一块拼图。

**注意！本教程的目的在于启用CUDA进行人脸识别封面裁剪的加速。**

**对于影片刮削量不大，没有人脸识别裁剪封面需求，使用核显或AMD显卡，或者仅仅不愿意过多折腾的用户，本教程完全可以略过。**

# 准备
最主要的工作是手动编译 `dlib` 模块，在此之前有一些准备工作。

## 下载安装 `Python` 环境

不赘述了，网上教这个的汗牛充栋。

如果你真的没装，我提一个最简单的，在 `Microsoft Store` 搜索 `Python` 然后一键安装。

## 下载安装 `CUDA` 与 `cuDNN`

### 1.查看本机的 `CUDA` 驱动适配版本
在桌面右键，菜单中找到 `NVIDIA 控制面板`

进入后在 `帮助->系统信息->组件` 中找到 `NVCUDA.DLL/NVCUDA64.DLL`（一般是第三行）

第三列：产品名称会显示出你需要安装的 `CUDA` 版本

下面以我这里的 11.6 版本为例，但你的具体情况可能有所不同。

### 2.下载安装对应版本的 `CUDA` 和 `cuDNN`

`CUDA` [下载页面](https://developer.nvidia.com/cuda-downloads) 但注意需要注册NVIDIA developer 会员

如果你恰好也是 Windows11上的11.6版本，可以直接从这个[链接下载](https://developer.download.nvidia.com/compute/cuda/11.6.2/local_installers/cuda_11.6.2_511.65_windows.exe)（因为时效性，不对本链接的有效期限做保证，下同）

下载和安装过程不赘述，唯一需要注意的是：一路下一步会默认安装 `NVIDIA EXPERIENCE` 如果你和我一样我并不需要，记得在安装过程中选择自定义，然后取消勾选。

安装完成后，随便找个终端
```
❯ nvcc -V
nvcc: NVIDIA (R) Cuda compiler driver
Copyright (c) 2005-2022 NVIDIA Corporation
Built on Tue_Mar__8_18:36:24_Pacific_Standard_Time_2022
Cuda compilation tools, release 11.6, V11.6.124
Build cuda_11.6.r11.6/compiler.31057947_0
```
即证明 `CUDA` 安装成功。

`cuDNN` [下载页面](https://developer.nvidia.com/rdp/cudnn-download)

`cuDNN v8.4.0 for CUDA 11.x` [压缩包下载链接](https://developer.download.nvidia.com/compute/cudnn/secure/8.4.0/local_installers/11.6/cudnn-windows-x86_64-8.4.0.27_cuda11.6-archive.zip?qM0udyVI_LptSc0uPf4qml_N07gvTxJoxCwxL5xn9v6qvwyFZKZCOzBu7X1rNwCDXA4PIEsyGEfItz_0d_PrQ1dhPzkcNTGiNZrChqPT6qgCZgP6DI-Az2b-BTAey0X80Kzm1GMVb--2LUjbiomN1AllZEfc8tYSgZeDqVUjr0UhPjIfPGfQMhJ4SSm82Y5cGXX16G28BSwoDdeci845Tyzp&t=eyJscyI6ImdzZW8iLCJsc2QiOiJodHRwczpcL1wvd3d3Lmdvb2dsZS5jb20uc2dcLyJ9)

解压 `cuDNN` 压缩包，可以看到 bin、include、lib 文件夹

将这几个目录下的文件分别拷贝到 `CUDA` 安装目录对应的文件夹下

如果按照我上面的步骤来，就应该分别拷贝到 `C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA` 下的 bin、include、lib 文件夹

### 3.添加系统变量

这一步的必要性存疑，但还是写上了，以防此处有坑。

无论 Win10  还是win11 都可以通过 `控制面板->系统和安全->系统->高级系统设置->环境变量` 进入到 `系统变量` 的修改界面

在系统环境变量的Path项下添加这三个路径（如果你自定义了，那自然是加自己修改的路径）：
```
C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA
C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v11.6\lib\x64
C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\include
```

`CUDA` 和 `cuDNN` 的下载安装到此结束。

## 下载安装 `Visual Studio`

`Visual Studio` 是真的不小，我平时用不到它。到这里真有几分 “为了这点醋，包了顿饺子” 的意味。

[这个页面](https://visualstudio.microsoft.com/zh-hans/) 是 `Visual Studio` 的下载页面。我们下载它其实是为了MSVC编译器，所以只需要community版本,工作负载只选择 `使用 C++ 的桌面开发` 就可以。

另外 `Visual Studio` 是在线安装的，对读者的网络连通有一定要求。

## 下载安装 `CMAKE`

`CMAKE` 安装包 [下载链接](https://objects.githubusercontent.com/github-production-release-asset-2e65be/537699/44b11bce-5a0d-46c4-a4ee-10b765b20a58?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20220503%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20220503T092430Z&X-Amz-Expires=300&X-Amz-Signature=d071b0f67cbcdd17b3f8bb20cabca244dab6bacde7dac0960205677385f502fb&X-Amz-SignedHeaders=host&actor_id=28858806&key_id=0&repo_id=537699&response-content-disposition=attachment%3B%20filename%3Dcmake-3.23.1-windows-x86_64.msi&response-content-type=application%2Foctet-stream)

## `dlib` 源码下载

源码压缩包 [下载链接](https://codeload.github.com/davisking/dlib/zip/refs/tags/v19.23) 下载备用

# 编译带GPU加速的 `dlib` 模块

准备工作做好后，将 `dlib` 源码压缩包解压。在 `dlib` 源码文件夹中打开终端。

```
❯ python .\setup.py install
```

编译过程中 `dlib` 自带的脚本会检测当前系统是否有 `CUDA` , `cuDNN` , `MSVC` 必须如前文所述的安装好，才能正确编译出带GPU加速的 `dlib` 模块。

编译好的模块会自动出现在你的 `Python` 安装目录的 `\Lib\site-package` 文件夹下，不要需要手动干预。

到这里就可以使用本教程最初的命令来验证GPU加速是否成功开启了。

```
> python -c "import dlib;print(dlib.DLIB_USE_CUDA);print(dlib.cuda.get_num_devices());print(dlib.__version__)"
True
1
19.23.99
```

如果如上显示，那么就是成功了。

## 踩坑与解决方法
我这里遇到了找不到库文件的报错。简述一下我是如何解决的。

循着报错文本，找到出错的代码：`Python安装目录\Lib\site-packages\dlib-19.23.0-py3.9-win-amd64.egg\dlib\__init__.py`

``` python
# Copyright (C) 2020  Davis E. King (davis@dlib.net)
# License: Boost Software License   See LICENSE.txt for the full license.

def add_lib_to_dll_path(path):
    """ On windows you must call os.add_dll_directory() to allow linking to external DLLs.  See
    https://docs.python.org/3.8/whatsnew/3.8.html#bpo-36085-whatsnew.  This function adds the folder
    containing path to the dll search path.
    """
    try:
        import os
        os.add_dll_directory(os.path.join(os.path.dirname(path), '../../bin'))
        # 这里需要修改一点
    except (AttributeError,KeyError):
        pass

if 'ON' == 'ON':
    add_lib_to_dll_path('C:/Program Files/NVIDIA GPU Computing Toolkit/CUDA/v11.6/lib/cudnn.lib')
    add_lib_to_dll_path('C:/Program Files/NVIDIA GPU Computing Toolkit/CUDA/v11.6/lib/x64/cudart.lib')

    # 这里需要注释掉一行

from _dlib_pybind11 import *
from _dlib_pybind11 import __version__, __time_compiled__
```

注释掉一行，做一点修改后，问题解决。

``` Python
# Copyright (C) 2020  Davis E. King (davis@dlib.net)
# License: Boost Software License   See LICENSE.txt for the full license.

def add_lib_to_dll_path(path):
    """ On windows you must call os.add_dll_directory() to allow linking to external DLLs.  See
    https://docs.python.org/3.8/whatsnew/3.8.html#bpo-36085-whatsnew.  This function adds the folder
    containing path to the dll search path.
    """
    try:
        import os
        os.add_dll_directory(os.path.join(os.path.dirname(path), '../bin'))
    except (AttributeError,KeyError):
        pass

if 'ON' == 'ON':
    add_lib_to_dll_path('C:/Program Files/NVIDIA GPU Computing Toolkit/CUDA/v11.6/lib/cudnn.lib')
    #add_lib_to_dll_path('C:/Program Files/NVIDIA GPU Computing Toolkit/CUDA/v11.6/lib/x64/cudart.lib')

from _dlib_pybind11 import *
from _dlib_pybind11 import __version__, __time_compiled__
```
# 最后简述一下源码运行本项目

和 `dlib` 源码类似，先下载源码，然后解压，在源码文件夹执行
```
pip install -r requirements.txt
```
待模块安装好后执行如下命令启动 `mdc`
```
python Movie_Data_Capture.py
```
你可以移动源码到合适位置使用。

# 测试结果
测试结果来自@lededev：
> i9 12900K GeForce RTX 3080TI硬件环境下处理2468部影片，cnn方式用时2分37秒。  

命令行：`mdc.exe -Nm3 -Cf:l=cnn -p j:/jav -o J:/log -d0`
用cnn人脸检测算法处理4617部影片，用时4分51秒，性能瓶颈可能在机械硬盘的读写。
![c](https://user-images.githubusercontent.com/30518126/163758981-2a414040-6272-4765-95e3-07ce0de9d804.png)