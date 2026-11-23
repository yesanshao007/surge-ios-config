# Surge 模块

## 去开屏：墨鱼配置 fork

仓库内的 [startup-ads-fork.conf](startup-ads-fork.conf) 以墨鱼 2026-08-29 的 `StartUpAds.conf` 为基线。取得原文件时使用 `User-Agent: surge`；原文件 SHA-256 为 `9a3443554fe38d94c1b65d648c89f408c87574c674d4a7f4550c758d5d75639b`。保留原作者署名与规则，仅移除已导致得物无法使用的重写及 `app.dewu.com` MITM 主机。原始规则来源：[墨鱼 StartUpAds.conf](https://ddgksf2013.top/rewrite/StartUpAds.conf)。

在已使用 Script Hub 的 Surge iOS 上，通过下面的 URL 安装 fork；转换参数沿用此前的 `qx-rewrite` → `surge-module` 设置，显示名改为 Fork 以便与原订阅区分：

```text
http://script.hub/file/_start_/https://raw.githubusercontent.com/yesanshao007/surge-ios-config/main/modules/startup-ads-fork.conf/_end_/StartUpAds.sgmodule?type=qx-rewrite&n=%E5%A2%A8%E9%B1%BC%E5%8E%BB%E5%BC%80%E5%B1%8F+Fork+%40yesanshao007&headers=User-Agent:surge&del=true&jqEnabled=true&target=surge-module&category=ddgksf2013
```

启用此 fork 前，请在 Surge iOS 移除旧自制去开屏模块，并停用原墨鱼订阅，避免重复拦截。旧保守版和智行独立版的仓库文件已删除，相关自制开屏脚本也不再维护。此 fork 包含上游的大范围规则及 MITM 主机，可能影响其他 App 的登录、内容或支付；出现异常时先停用 fork 复测，再按具体接口缩小。尚未取得 iPhone 转换结果和实际效果证据。

## 爱奇艺首页去广告

[独立模块](iqiyi-ads.sgmodule)只处理首页有明确广告标记的卡片；开屏处理已移至墨鱼 fork。首页效果仍需设备端验证。

## 微博信息流去广告

[独立模块](weibo-lite.sgmodule)保留信息流与其他非开屏广告处理；自制开屏脚本已移除。

## 其他模块

[夸克轻量模块](quark-lite.sgmodule)未涉及本次开屏迁移。
