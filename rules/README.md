# 规则集格式（ruleset-v1）

本目录的 `.list` 文件一文件一目的，不写策略名。主配置负责把文件绑定到策略组。目录内共 38 份规则集，当前主配置引用其中 36 份，另两份用于历史兼容。DMM 核心域位于 iOS 核心配置的内联 `Rule-JP`，不再有独立公共规则集。

```text
# NAME: Service Name
# PURPOSE: service-specific routing
# FORMAT: ruleset-v1
# UPDATED: 2026-11-01
# SOURCE: https://service.example.com/network-requirements

DOMAIN,api.service.example
DOMAIN-SUFFIX,service.example
IP-CIDR,192.0.2.0/24,no-resolve
```

- 五个头字段必填，顺序如上；`UPDATED` 是文件修改日，不等于服务实际流量通过验收。`SOURCE` 标明官方要求或候选来源。聚合规则只能提供候选，不能单独证明域名归属。
- 每条规则先确认与本文件服务的关系。母公司、共用 CDN、云厂商、通用验证或统计服务不自动归属该服务。第三方依赖只收官方明确要求或真实请求证明的精确主机，不扩展为整个第三方域。
- 优先服务专属域名。`DOMAIN-SUFFIX` 已覆盖的精确项不重复写；不使用 `DOMAIN-KEYWORD`。IP/ASN 只在直接连接 IP 且有当前服务方清单时收录，使用 `no-resolve`，并在清单变更或异常时复查。
- 按 `PROCESS-NAME`、`DOMAIN`、`DOMAIN-SUFFIX`、`DOMAIN-WILDCARD`、`IP-ASN`、`IP-CIDR`、`IP-CIDR6` 排列，同类按值排序。域名小写、无末尾句点，不留重复项。
- 修改前检查主配置优先级；具体服务要先于通用服务，直连保护要先于广告拦截。平台独有的进程规则写明适用平台。
- 验证至少检查本地规则格式与 `ruby tools/proxy_config_sync.rb check`；推送后确认 GitHub Raw 与本地一致，再部署。静态验证不代表 iPhone 已重载或服务真实流量命中。
- 维护 GitHub 公共文件时，先核对并更新仓库内全部 README；删除远程规则文件前，确认所有实际客户端已停止引用其 Raw URL。

## 广告与正常业务边界

[adblock-safe.list](adblock-safe.list) 目前有 105 条规则，含 73 个精确主机和 32 个域名后缀。先匹配 [allow-direct.list](allow-direct.list)，再匹配广告，最后交给各服务。2026-12-25 增加 28 个精确主机，覆盖字节、小红书、百度、小米、OPPO、Apple 的广告请求或素材，以及 Amazon 广告竞价、转化和 X Pixel。普通图文、播放、支付和账号域名继续由原规则处理。域名拦截可能影响看广告领奖和赞助链接跳转，也无法区分同一主机返回的广告与正文。

- 候选来自 [AdGuard 移动广告](https://github.com/AdguardTeam/AdguardFilters/blob/master/MobileFilter/sections/adservers.txt)、[移动跟踪](https://github.com/AdguardTeam/AdguardFilters/blob/master/SpywareFilter/sections/mobile.txt)、[AWAvenue](https://github.com/AdguardTeam/HostlistsRegistry/blob/main/assets/filter_53.txt)、[anti-AD](https://github.com/privacy-protection-tools/anti-AD/blob/master/anti-ad-domains.txt) 和 [字节广告域名](https://github.com/MetaCubeX/meta-rules-dat/blob/meta/geo/geosite/classical/bytedance%40ads.list)。不同清单可能引用相同上游，按主机核实用途，禁止整包合并。
- [Amazon 广告标签](https://advertising.amazon.com/API/docs/en-us/guides/ads-data-manager/data-sources/amazon-ad-tag/validate-and-share)、[广告竞价请求](https://www.uniconsent.com/docs/knowledge-base/consent-for-amazon-ads) 和 [X Pixel](https://business.x.com/en/help/troubleshooting/faqs-about-pixels) 只拦选定的精确主机。保留 Amazon 购物、其他广告系统子域及 X 普通 API 的原有分流。
- 移出 [Microsoft Advertising](https://ads.microsoft.com/)、[腾讯广告](https://hiflow.tencent.com/document/applications/qq-ads/)、[京东推广中心](https://jzt.jd.com/jingmai/) 和 [百度联盟](https://union.baidu.com/docs/appverify/) 入口，恢复常规分流。移除没有查到域名委派和有效投放依据的旧后缀 `umengjmacs.com`。单次解析失败不足以判定其余规则失效。
- 复查时同时验证广告正例和业务反例，例如 `p3-ad-sign.byteimg.com` 与 `p3-sign.byteimg.com`、`iadsdk.apple.com` 与 `apps.apple.com`。发现误拦时，先核对实际命中的规则或模块，再缩小对应条目。切换 AdBlock 只影响绑定到它的规则，无法停用独立模块。

## 服务归属与回归

[Google AI Studio](https://aistudio.google.com/docs/api-key) 跟随 Gemini，通用登录保留 Google。[Claude MCP 小组件](https://code.claude.com/docs/en/network-config) 的动态子域跟随 Claude。按 [Apple 网络要求](https://support.apple.com/en-us/101555) 补齐通用链接、运营商更新、Safari 安全浏览、实况照片和中国区 iCloud，证书校验的三个补充主机优先直连。[Steam Status](https://steamstat.us/) 与 [TwitterOAuth](https://twitteroauth.com/) 均自述为独立第三方，已从 Steam 和 X 移除。

复查全部在用规则集的绑定、顺序和跨文件遮挡。保留 AppleAI、Grok 和 MetaAI 在通用文件中的兼容项。新增或修改服务时，为每个改动补充应命中和不应命中的样例，分别核验本地顺序与刷新后设备的首条命中。不要用一次 DNS 失败、单次拒绝或流量计数直接决定增删。

## 规则集说明

本轮的重要依据：[Apple](https://support.apple.com/101555)、[Google FCM](https://firebase.google.com/docs/cloud-messaging/network-configuration)、[Netflix](https://openconnect.netflix.com/mobiledeliverydomains.txt)、[Telegram](https://core.telegram.org/resources/cidr.txt)、[OpenAI](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps)、[GitHub](https://docs.github.com/en/copilot/reference/copilot-allowlist-reference)、[Steam](https://help.steampowered.com/en/faqs/view/2EA8-4D75-DA21-31EB)、[OneDrive](https://learn.microsoft.com/en-us/sharepoint/required-urls-and-ports)。其余 `SOURCE` 若指向第三方规则仓库，代表待持续核对的候选，不是官方确认。

`IPQualityTest.list` 与 `custom-direct.list` 是历史公共文件；当前 iOS/Mac 主配置使用对应内联规则集。这两份文件已整理格式，但不能把它们计入当前设备的规则覆盖。

`Meta.list` 统一承接 Facebook、Instagram、Threads、WhatsApp、Messenger、Quest/Oculus 和 Meta 自身的已核对域名。旧 `Facebook.list` 已删除；使用旧 Raw URL 的配置需要更新到 `Meta.list`。

`MetaAI.list` 承接 [Muse](https://about.fb.com/ja/news/2026/10/muse-personal-ai-agent-launches-in-japan/) 的 `muse.ai` 和 `metaaivm.com`，以及 `meta.ai`、`ai.meta.com` 和 `llama.com`，均含子域，绑定独立的 `MetaAI` 组，并在通用 `Meta.list` 之前匹配。旧 `Meta.list` 暂留 `meta.ai` 供尚未迁移的客户端兜底，新配置依靠规则优先级拆分；`ai.meta.com` 通过更具体的规则优先于 `meta.com`。`metaaivm.com` 用于 Muse 的云端会话，依据客户端请求、权威 DNS 和 [MetaCubeX 规则集](https://github.com/MetaCubeX/meta-rules-dat/blob/meta/geo/geosite/classical/meta-ai.list)交叉核对。其余范围依据 [Meta AI 官方介绍](https://about.fb.com/news/2025/04/introducing-meta-ai-app-new-way-access-ai-assistant/)、[AI at Meta](https://ai.meta.com/meta-ai/) 和 [Llama 官方入口](https://www.llama.com/)。Facebook、Instagram、WhatsApp 等共用的登录、Graph API 与 CDN 仍归 `Meta`；不能据此保证这些 App 内的 AI 对话全部走 `MetaAI`。

`Perplexity.list` 将原美国地区规则中的 `perplexity.ai` 和 `pplx.ai` 及其子域交给「人工智能」分类下的独立 `Perplexity` 策略组，覆盖官网、API 和官方短链接。域名依据见 [Perplexity 官方页面](https://www.perplexity.ai/contact-sales)。短链接跳转到其他网站后，目标域名仍按各自规则分流。

`Grok.list` 在 `X.list` 之前匹配 `grok.com`、`x.ai` 及其子域，交给「人工智能」分类下的 `Grok` 组。旧配置仍可通过 `X.list` 匹配这两个域名。共用的 `x.com`、`twitter.com` 和 `twimg.com` 仍归 `X`，因此 X 应用内使用共用接口的 Grok 请求可能仍走 `X`。参见 [Grok 官方介绍](https://x.ai/grok) 和 [X 帮助中心](https://help.x.com/en/using-x/about-grok)。

`AppleAI.list` 在 `Apple.list` 之前匹配[苹果官方网络要求](https://support.apple.com/101555)列出的 3 个私有云计算主机和 1 个 Apple Intelligence 扩展主机，绑定「人工智能」分类下的 `AppleAI` 组。旧配置可继续通过 `Apple.list` 匹配这 4 个主机。Siri、听写、搜索与 iCloud 仍归 `Apple`，`humb.apple.com` 保留在 [OpenAI 网络清单](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps)对应的 `OpenAI.list` 中。设备本地推理不产生可分流的云端请求。

`Proton.list` 把原香港地区规则中的 `proton.me`、`protonmail.ch` 和其他已核对的服务域名统一交给「平台工具」下的 `Proton` 组，覆盖账户、Mail、Calendar、Drive、Docs、Pass、Wallet、Meet、Lumo、VPN 网站与 API，以及 [SimpleLogin 别名服务](https://proton.me/pass/aliases)。参见 [Proton 账户入口](https://proton.me/support/open-account-settings)、[客户端域名清单](https://github.com/ProtonMail/WebClients/blob/644da7ea392dc3df851b1777c9a7cba40737a643/packages/shared/lib/constants.ts#L1042) 和 [Pass 网络要求](https://proton.me/support/pass-deploy-behind-firewall)。不按服务商 IP 段或域名关键词匹配，直接连接服务器 IP 的 VPN 隧道不在此规则集覆盖范围内。

`Cloudflare.list` 绑定「平台工具」中的 `Cloudflare` 组，覆盖官网、控制台、Zero Trust 管理入口、API、开发文档、域名注册、社区、博客、支持、测速和状态页。范围参考 [Cloudflare One 官方主机清单](https://developers.cloudflare.com/cloudflare-one/traffic-controls/global-policies/) 和 [开发者网站](https://developers.cloudflare.com/)。保留 `cp.cloudflare.com` 的直连、Radar 的 IP 质量检测、OpenAI 的验证服务及 AppleAI 的中继策略。只匹配指定服务域名，不按整个 `cloudflare.com`、CDN 地址段或 ASN 分流。客户站点、Workers 和 Pages 托管域、DNS 解析及 WARP 隧道沿用原规则。

`AWS.list` 在 `Amazon.list` 之前匹配「平台工具」中的 `AWS` 组。官网、控制台、登录、静态资源、账单和 Lightsail 管理入口可独立选路，亚马逊购物仍归 `Amazon`。依据 [AWS 登录域名清单](https://docs.aws.amazon.com/signin/latest/userguide/allowlist-domains.html)、[Lightsail 区域端点](https://docs.aws.amazon.com/lightsail/latest/userguide/access-lightsail.html)、[账单与成本管理](https://docs.aws.amazon.com/general/latest/gr/billing.html) 和 [STS 端点](https://docs.aws.amazon.com/general/latest/gr/sts.html) 核对。Lightsail 按官方区域表逐项列出常规和双栈 API，端点新增时需复核。身份服务重点覆盖全球入口、东京和弗吉尼亚北部。不整域匹配 `amazonaws.com`、`api.aws`、`cloudfront.net`，也不按 AWS 地址段匹配。S3 存储桶、CloudFront 分发和实例自身的连接继续按原规则处理，仅对登录所需的特定 S3 主机单独匹配。
