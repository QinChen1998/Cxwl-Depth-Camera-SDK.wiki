## CXWL RGBD 深度相机

相机通过一根 USB 数据线向主机输出彩色视频和 ToF 深度。应用可以读取每个测距位置的距离，也可以直接取得相机为同一帧算好的三维坐标。Windows Viewer 可预览和录制，C 与 C++ 应用可通过 SDK 接收数据。

本文档对应 **SDK 3.1.0、C ABI v3**。Windows x64 使用 ZIP，Linux x86-64 和 ARM64 使用各自的 tar.gz。下载时选择发布页的 SDK 压缩包及同名 `.sha256` 校验文件。[Windows x64 下载](https://github.com/QinChen1998/Cxwl-Depth-Camera-SDK/releases/tag/v3.1.0) · [Linux x86-64 / ARM64 下载](https://github.com/QinChen1998/Cxwl-Depth-Camera-SDK/releases/tag/v3.1.0-linux)

## 按任务阅读

| 我想做什么 | 从这里开始 |
| --- | --- |
| 选深度分辨率，了解普通档与高精度档的测距范围 | [产品与采集档位](https://github.com/QinChen1998/Cxwl-Depth-Camera-SDK/wiki/产品与采集档位) |
| 第一次接入相机，在 Windows 或 Linux 看到首帧 | [首次接入与采集](https://github.com/QinChen1998/Cxwl-Depth-Camera-SDK/wiki/首次接入与采集) |
| 在 C 或 C++ 程序中选机、启动、派发回调和停止 | [SDK API 指南](https://github.com/QinChen1998/Cxwl-Depth-Camera-SDK/wiki/SDK-API-指南) |
| 读取米制距离、SNR 和 XYZ，或解析 Viewer 录制的 PLY | [深度帧与点云](https://github.com/QinChen1998/Cxwl-Depth-Camera-SDK/wiki/深度帧与点云) |
| 定位连接、切档、回调线程或关闭异常 | [常见问题](https://github.com/QinChen1998/Cxwl-Depth-Camera-SDK/wiki/常见问题) |

接口的参数、返回码和结构体布局可在对应版本的参考手册和头文件中查到。[完整 API 参考](https://github.com/QinChen1998/Cxwl-Depth-Camera-SDK/blob/v3.1.0/docs/DEPTH_SDK_API_REFERENCE.md) · [C 头文件](https://github.com/QinChen1998/Cxwl-Depth-Camera-SDK/blob/v3.1.0/sdk/DepthSdk.h) · [C++17 封装](https://github.com/QinChen1998/Cxwl-Depth-Camera-SDK/blob/v3.1.0/sdk/DepthSdk.hpp)
