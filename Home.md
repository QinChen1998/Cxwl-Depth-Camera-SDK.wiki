## CXWL RGBD 深度相机

相机通过一根 USB 数据线向主机输出彩色视频和 ToF 深度。应用可以读取每个测距位置的距离，也可以直接取得相机为同一帧算好的三维坐标。Windows Viewer 可预览和录制，C 与 C++ 应用可通过 SDK 接收数据。

本文档对应 **SDK 3.1.0、C ABI v3**。Windows x64 使用 ZIP，Linux x86-64 和 ARM64 使用各自的 tar.gz。下载时选择发布页的 SDK 压缩包及同名 `.sha256` 校验文件。[Windows x64 下载](https://github.com/QinChen1998/Cxwl-Depth-Camera-SDK/releases/tag/v3.1.0) · [Linux x86-64 / ARM64 下载](https://github.com/QinChen1998/Cxwl-Depth-Camera-SDK/releases/tag/v3.1.0-linux)

已有相机时，从平台接入说明开始，先运行离线自检，再通过 USB 登记相机并等待深度和视频两路就绪。[Windows 接入说明](https://github.com/QinChen1998/Cxwl-Depth-Camera-SDK/blob/v3.1.0/docs/DEPTH_SDK_WINDOWS.md) · [Linux 接入说明](https://github.com/QinChen1998/Cxwl-Depth-Camera-SDK/blob/v3.1.0/docs/DEPTH_SDK_LINUX.md)

接口的参数、返回码和结构体布局可在对应版本的参考手册和头文件中查到。[完整 API 参考](https://github.com/QinChen1998/Cxwl-Depth-Camera-SDK/blob/v3.1.0/docs/DEPTH_SDK_API_REFERENCE.md) · [C 头文件](https://github.com/QinChen1998/Cxwl-Depth-Camera-SDK/blob/v3.1.0/sdk/DepthSdk.h) · [C++17 封装](https://github.com/QinChen1998/Cxwl-Depth-Camera-SDK/blob/v3.1.0/sdk/DepthSdk.hpp)