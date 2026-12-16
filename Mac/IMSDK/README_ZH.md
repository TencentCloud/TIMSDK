[English](./README.md) | 简体中文

# TIM SDK 9.2.7954（Mac）

## 下载 IM SDK

[下载 ImSDKForMac_Plus.framework 版本](https://im.sdk.qcloud.com/download/plus/9.2.7954/ImSDKForMac_Plus_9.2.7954.framework.zip)

说明：SDK 同时支持 Objective-C、C 和 C++ 三种类型的 API；强烈建议您选定一种类型的 API 之后，不要与其它类型的 API 混合使用。

## 使用 Swift Package Manager (SPM) 集成

在 Xcode 中选择 **File > Add Package Dependencies…**，输入官方仓库地址：

```text
https://github.com/Tencent-RTC/Chat_SDK_SwiftPM.git
```

依赖规则选择 **Exact Version**，使用已发布版本 TAG **9.2.7954**。将所需 Product 添加到应用 Target：

- macOS：`TXIMSDK_Plus_Mac`

底层模块的 import 名称仍为 `ImSDKForMac_Plus`。SPM 清单声明的最低部署版本为 **macOS 10.13**。原 Framework 仍可通过上方链接直接下载。

如果您需要更详细的集成指引，请 [查看完整的集成文档](https://cloud.tencent.com/document/product/269/75288)。
