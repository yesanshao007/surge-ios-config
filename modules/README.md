# Surge 模块

## 去开屏：墨鱼配置 fork

仓库内的 [startup-ads-fork.conf](startup-ads-fork.conf) 以墨鱼 2026-08-29 的 `StartUpAds.conf` 为基线。取得原文件时使用 `User-Agent: surge`；原文件 SHA-256 为 `9a3443554fe38d94c1b65d648c89f408c87574c674d4a7f4550c758d5d75639b`。保留原作者署名与规则，仅移除已导致得物无法使用的重写及 `app.dewu.com` MITM 主机。原始规则来源：[墨鱼 StartUpAds.conf](https://ddgksf2013.top/rewrite/StartUpAds.conf)。

**Surge iOS 安装地址**（直接使用，无需 Script Hub）：

```text
https://raw.githubusercontent.com/yesanshao007/surge-ios-config/main/modules/startup-ads-fork.sgmodule
```

`startup-ads-fork.conf` 是 Quantumult X 原始格式，只作版本基线；**不要把这个 `.conf` 地址添加为 Surge 模块**。可安装的 `.sgmodule` 由本地构建脚本转换并经 Surge 配置解析器验证。此前给出的 Script Hub 转换地址未在 iPhone 上验证，现已撤下。

启用此 fork 前，请在 Surge iOS 移除旧自制去开屏模块，并停用原墨鱼订阅，避免重复拦截。旧保守版和智行独立版的仓库文件已删除，相关自制开屏脚本也不再维护。夸克轻量版与 fork 匹配同一个 `open-cms` 接口；微博轻量版与 fork 共用部分 MITM 主机，但其信息流脚本未由 fork 覆盖。依照使用者的精简决定，这两份轻量模块及专用脚本也已移除；微博信息流清理功能因此不再提供。若 iPhone 已安装它们，仍需在 Surge 中手动卸载。此 fork 包含上游的大范围规则及 MITM 主机，可能影响其他 App 的登录、内容或支付；出现异常时先停用 fork 复测，再按具体接口缩小。尚未取得 iPhone 安装和实际去广告效果证据。

## 爱奇艺首页去广告

[独立模块](iqiyi-ads.sgmodule)只处理首页有明确广告标记的卡片；开屏处理已移至墨鱼 fork。首页效果仍需设备端验证。
