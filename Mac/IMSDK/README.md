English | [简体中文](./README_ZH.md)

# TIM SDK 9.2.7954 (Mac)

## Download IM SDK

[Download ImSDKForMac_Plus.framework Edition](https://im.sdk.qcloud.com/download/plus/9.2.7954/ImSDKForMac_Plus_9.2.7954.framework.zip)

Note: The SDK supports three types of APIs: Objective-C, C, and C++. It is strongly recommended that you choose one type of API and avoid mixing it with other types of APIs.

## Integration with Swift Package Manager (SPM)

In Xcode, select **File > Add Package Dependencies…** and enter the official repository:

```text
https://github.com/Tencent-RTC/Chat_SDK_SwiftPM.git
```

Select **Exact Version** and use the published version TAG **9.2.7954**. Add the required products to your app target:

- macOS: `TXIMSDK_Plus_Mac`

The module import name is unchanged: `ImSDKForMac_Plus`. The SPM manifest declares **macOS 10.13** as the minimum deployment target. The original Framework remains available for direct download above.

If you need more detailed integration guidance, please [refer to the complete integration documentation](https://www.tencentcloud.com/document/product/1047/34308)。
