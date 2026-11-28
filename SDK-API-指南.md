SDK 3.1.0 的 C 接口面向 Windows x64、Linux x86-64 和 Linux ARM64。C 程序包含 `DepthSdk.h`。C++17 程序也可包含 `DepthSdk.hpp`，使用会话和图像副本的封装。两种语言链接同一个 SDK 库。[C 接口与参数](https://github.com/QinChen1998/Cxwl-Depth-Camera-SDK/blob/v3.1.0/sdk/DepthSdk.h) · [C++17 封装](https://github.com/QinChen1998/Cxwl-Depth-Camera-SDK/blob/v3.1.0/sdk/DepthSdk.hpp)

## 用第一个 C 程序查询运行库

把下面的文件保存为 `caps.c`。它先核对头文件与运行库的 ABI，再读取 SDK 版本和档位数，无需相机。

```c
#include "DepthSdk.h"
#include <stdio.h>

int main(void)
{
    CxwlDepthVersionInfo version = {0};
    CxwlDepthCapabilities caps = {0};
    version.size = sizeof(version);
    caps.size = sizeof(caps);

    if (CxwlDepth_AbiVersion() != CXWL_DEPTH_ABI_VERSION ||
        CxwlDepth_GetVersionInfo(&version) != CXWL_DEPTH_OK ||
        CxwlDepth_GetCapabilities(&caps) != CXWL_DEPTH_OK) {
        fputs("SDK version or capabilities unavailable\n", stderr);
        return 1;
    }

    printf("SDK %s | ABI %u | modes %u\n",
           version.version_utf8, version.abi_version, caps.mode_count);
    return 0;
}
```

同目录放置以下 `CMakeLists.txt`。Windows 配置 CMake 时将 `CxwlDepthSdk_DIR` 指向解压包的 `SDK/cmake` 绝对路径，Linux 则将 `CMAKE_PREFIX_PATH` 指向包内的 `SDK` 绝对路径。构建并运行 `read_caps`，本版输出 `SDK 3.1.0 | ABI 3 | modes 6`。后续在 Windows 加入视频和深度采集时，把运行库档位改为 `STANDARD`。 手动配置 MSVC 工程时启用 `/utf-8`，CMake 导入目标会传入此选项。

```cmake
cmake_minimum_required(VERSION 3.21)
project(read_caps LANGUAGES C)
find_package(CxwlDepthSdk 3 CONFIG REQUIRED)
add_executable(read_caps caps.c)
target_link_libraries(read_caps PRIVATE CXWL::DepthSdk)
if(WIN32)
    cxwl_deploy_runtime(read_caps PROFILE MINIMAL)
endif()
```

## 选择采集入口

| 应用需求 | 入口 | 下一步 |
| --- | --- | --- |
| 接入一台相机，立即取视频和深度 | `CxwlDepth_Connect` | 传入档位、帧回调和上下文，由 SDK 按默认策略选机并启动 |
| 只连接指定的已登记相机 | `CxwlDepth_ConnectWithOptions` | 先清零 `CxwlDepthConnectOptions` 并填 `size`、`abi_version` 和 `mode`。使用 `CXWL_DEPTH_TARGET_SAVED`、`CXWL_DEPTH_CONNECT_SAVED_ONLY`，在 `device_id_utf8` 填入列表返回的 ID |
| 先选机、订阅，等操作者点击开始 | `CxwlDepth_Open` | 在空闲会话中选设备和档位，调用 `CxwlDepth_Subscribe` 或 `CxwlDepth_SubscribeEx`，再调用 `CxwlDepth_Start` |

## 一次采集的生命周期

1. **启动。** `Connect`、`ConnectWithOptions` 或 `Start` 返回 `CXWL_DEPTH_OK` 表示请求已受理。每个进程最多持有一个采集会话。
2. **派发与判定就绪。** 独立程序在创建会话的线程调用 `CxwlDepth_WaitForEvent` 或 `CxwlDepth_Poll`。Qt 应用可使用主线程事件循环。用 `CxwlDepth_GetSessionStatus` 读状态，`CXWL_DEPTH_STATE_STREAMING` 表示视频和深度都已就绪。
3. **读取或切档。** 用 `frame->stream` 区分深度和视频。如果数据要交给后台线程，在回调中复制像素和需要的元数据。回调返回后再发起 `CxwlDepth_SetMode`。收到清帧事件或发现 `session_epoch` 变化时，丢弃旧缓存，并按新帧的实际尺寸读取。
4. **暂停或退出。** 需要保留会话时，调用 `CxwlDepth_Stop` 并等到 `CXWL_DEPTH_STATE_STOPPED`，设备就绪后可再次 `Start`。彻底退出时，在所有者线程调用 `CxwlDepth_Disconnect` 或 `CxwlDepth_Close`。若返回 `CXWL_DEPTH_BUSY`，保留句柄和回调上下文，继续派发并在回调外重试。收到 `CXWL_DEPTH_OK` 后清空句柄。

C QuickStart 演示双流采集，DeviceManagement 演示按设备 ID 选机，ThreadedCapture 演示跨线程消费帧副本。函数签名、返回码和 JSON 约定收录在完整手册中。[C QuickStart](https://github.com/QinChen1998/Cxwl-Depth-Camera-SDK/blob/v3.1.0/sdk/DepthSdkExample.c) · [DeviceManagement](https://github.com/QinChen1998/Cxwl-Depth-Camera-SDK/blob/v3.1.0/sdk/examples/DeviceManagement.c) · [ThreadedCapture](https://github.com/QinChen1998/Cxwl-Depth-Camera-SDK/blob/v3.1.0/sdk/examples/ThreadedCapture.cpp) · [API 参考](https://github.com/QinChen1998/Cxwl-Depth-Camera-SDK/blob/v3.1.0/docs/DEPTH_SDK_API_REFERENCE.md)
