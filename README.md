# WPS DocPane（文档列表侧边栏）— Windows 版 WPS 本地竖排文档切换加载项指南

[![官网主页](https://img.shields.io/badge/官网主页-docpane.tabwright.dev-e83e7c)](https://docpane.tabwright.dev/)
[![免费下载](https://img.shields.io/badge/免费安装包-约113KB-16a34a)](https://docpane.tabwright.dev/download)
[![适用平台](https://img.shields.io/badge/平台-Windows_WPS_12.1_/_12.8-2563eb)](https://docpane.tabwright.dev/local-sidebar-install-guide/)
[![当前版本](https://img.shields.io/badge/版本-v0.3-6366f1)](https://docpane.tabwright.dev/)

> **WPS 里开再多文档，也能一秒找到。**  
> **WPS DocPane（别名：文档列表侧边栏 / WPS文档列表加载项）** 是一款直接运行在 **Windows 版 WPS Office** 内部的本地原生竖排侧边栏加载项：把已打开的 **文字（Writer）、表格（ET）、演示（WPP）** 三类文档统一列在同一个侧边栏中，输两个字回车直达、跨类型一键切换，并支持侧边栏靠左/靠右一键停靠；完整版提供类似 **Edge 垂直标签组 / 工作区** 的分组与一键整组切换（自动保留未保存修改）、按前缀/关键词/目录智能分组、工作表展开导航、按标签组限定范围的跨文档查找替换以及勾选批量导出 PDF。

![WPS DocPane v0.3 垂直标签组与工作区界面](./assets/v03-groups.png)

> **重要产品边界说明（避免混淆）**
> - **本地原生 WPS 加载项**：直接装在 Windows 版 WPS 内部（v0.3 安装包约 113 KB），**不是**网页端工具、**不是**浏览器扩展/PWA，也**不需要**登录 WPS 账号或在加载项商店在线加载。
> - **平台与类型边界**：仅支持 **Windows 版 WPS Office**（已在 12.1 与 12.8 上实测可用）；**不支持** macOS、Linux、Microsoft Office，也**管不到 PDF 文档**（WPS 的 PDF 组件不向加载项开放）。
> - **独立开发者作品**：个人开发者制作，与金山办公无关联。

---

## 快速入口

- **产品官网（v0.3 33 秒配音演示视频、功能、FAQ）**：https://docpane.tabwright.dev/
- **免费版安装包直链（v0.3 约 113 KB，免注册、不走网盘）**：https://docpane.tabwright.dev/download
- **完整版授权码（¥19.9 一次买断，最多 3 台电脑）**：https://mbd.pub/o/bread/YZaVmZhtZg==
- **官网在线指南**：
  - [WPS 同时打开几十个文档标签页太窄看不清标题怎么办（竖排侧边栏指南）](https://docpane.tabwright.dev/wps-too-many-tabs-guide/)
  - [Office Tab 替代品推荐：WPS DocPane vs Office Tab 深度对比](https://docpane.tabwright.dev/vs-office-tab/)
  - [如何给 WPS Office 加装本地侧边栏文档切换列表加载项（安装、版本与离线安全指南）](https://docpane.tabwright.dev/local-sidebar-install-guide/)

---

## 为什么做 WPS DocPane？

平时写材料、核对报表、改合同时，WPS 一开就是二三十个文件：

1. 顶部横向标签栏被压窄到只剩图标和一两个字，找文件只能一个个点；
2. 文字、表格、演示混在不同窗口或标签区里，跨类型对照非常费神；
3. 电脑重启或 WPS 意外崩溃后，手头这一整组项目文档要重新去文件夹里一个个翻出来；
4. 遇到多份合同要统一改一个甲方名/日期，或者把勾选的 5 个文档（含超宽表格）统一转成 PDF 发给客户，重复手动操作非常耗时。

**WPS DocPane** 把这些高频多文档痛点收口在 WPS 右侧/左侧的一个轻量竖排面板里，**基础功能 ¥0 永久免费且 100% 不联网**。

---

## 免费版 vs 完整版（¥19.9 一次买断，非订阅）

| 功能项 | 免费版（¥0，不限时间） | 完整版（¥19.9 一次买断，最多 3 台电脑） |
| :--- | :--- | :--- |
| 文字 / 表格 / 演示三类已打开文档同栏竖排显示 | 支持 | 支持 |
| 侧边栏搜索框输字过滤、回车直达（支持跨类型跳转） | 支持 | 支持 |
| 单个关闭、多选、批量关闭、按文件夹分组 | 支持 | 支持 |
| 侧边栏靠左 / 靠右一键切换停靠位置 | 支持（v0.3 新增） | 支持（v0.3 新增） |
| 类似 Edge 垂直标签组 / 工作区：颜色分组、展开查看和单开、一键切换整组（保留未保存修改）、智能分组与失联文件重定位 | — | 支持（v0.3 升级） |
| WPS 重启或崩溃后恢复上次打开的文档 +「最近关闭」记录 | — | 支持 |
| 常用文档固定置顶 + 挑出很久没看的文档一键关闭 | — | 支持 |
| 表格展开查看所有工作表（Sheet），点击直达目标表 | — | 支持 |
| WPS 另开独立窗口时的重复文档去重与合并 | — | 支持 |
| 多份文字文档一起查找替换（支持按标签组限定范围，逐处预览上下文，保存前可一键撤销） | — | 支持（v0.3 升级） |
| 勾选多份文档一次导出 PDF（超宽表格自动横向并将所有列缩到一页宽） | — | 支持（v0.2 新增） |
| 联网与数据隐私 | **100% 不联网** | 仅激活与约每 7 天复查授权时联网，不传文件名与内容；支持纯内网离线激活码 |

*建议先免费下载安装确认侧边栏能正常显示后再购买完整版；确实装不上或用不了，发邮件至 `yinjunxkd@163.com` 附订单号即可全额退款。*

---

## WPS DocPane vs Office Tab vs WPS 原生多标签 / 独立窗口

很多用户搜索「Office Tab 替代品」或「WPS 竖排标签插件」时，容易混淆 Microsoft Office 插件与 WPS 原生加载项的适用范围：

| 对比维度 | WPS DocPane（文档列表侧边栏） | Office Tab（ExtendOffice） | WPS 自带顶部标签栏 | WPS 独立窗口模式 |
| :--- | :--- | :--- | :--- | :--- |
| **适用软件** | **Windows 版 WPS Office**（12.1 / 12.8 实测） | Windows 版 Microsoft Office（Word/Excel/PPT） | WPS Office 原生内置 | WPS Office 原生内置 |
| **展示形态** | 竖排侧边栏，完整显示文件名与所在文件夹 | 顶部或底部横向多标签页 | 顶部横向标签（开多后挤压截断） | 拆分多个独立系统窗口（任务栏堆叠） |
| **跨类型统一切换** | **支持**：文字、表格、演示同列表搜索直达 | 各 Office 程序独立管理 | 混排或按窗口分散，需肉眼找 | 需在任务栏或 Alt+Tab 间切换 |
| **会话恢复与批处理** | 完整版支持文档组一键恢复、工作表导航、跨文档替换、批量导 PDF | 标签颜色、分组、快捷键、保存布局 | 基础右键关闭 | 无统一文档组管理 |
| **安装体积与机制** | 约 113 KB（v0.3），官方 `publish` 本地加载项机制 | 桌面安装程序（COM Add-in） | 无需安装 | 无需安装 |
| **价格模式** | 基础功能 ¥0 永久免费；完整版 ¥19.9 一次买断 | 商业付费授权 / 功能受限免费版 | 免费 | 免费 |

> 选型一句话建议：如果你用的是 **Microsoft Office**，优先看 Office Tab；如果你用的是 **Windows 版 WPS Office** 且经常同时开 10–50 个文档，**WPS DocPane** 是更直接的本地竖排侧边栏方案。

---

## 5 步快速安装（不走商店、免账号）

1. 从官网直链下载约 113 KB 压缩包：https://docpane.tabwright.dev/download，**将整个压缩包完整解压到一个固定文件夹**（切勿在压缩包预览窗口里直接运行）。
2. **彻底关闭所有 WPS 进程**（包含系统托盘中的 WPS 后台进程）。
3. 双击解压目录中的 `安装.cmd`（如遇 Windows SmartScreen 提示，点「更多信息 → 仍要运行」）。
4. 重新打开 WPS；文字、表格、演示首次启动时各会弹一次「是否信任该加载项」，均选择**信任**。
5. 点击顶部菜单栏新增的 **「文档列表」** 按钮，即可打开侧边栏。

*纯内网/无网环境使用完整版？激活连不上服务器时界面会显示「本机编号」，把授权码和本机编号发邮件至 `yinjunxkd@163.com` 即可换取纯离线激活码。*

---

## 本仓库专题文档目录

- **[WPS 同时打开几十个文档标签页太窄看不清标题怎么办（竖排侧边栏指南）](./docs/wps-vertical-sidebar-and-too-many-tabs.md)** — 对比 4 种常见多文档管理方式，附高密度文档日常切换工作流
- **[Office Tab 替代品深度对比：WPS DocPane vs Office Tab](./docs/vs-office-tab.md)** — 厘清 Microsoft Office COM 插件与 Windows WPS 本地侧边栏加载项的差异
- **[Windows 版 WPS 本地不联网侧边栏加载项安装、兼容与隐私说明](./docs/local-install-and-privacy.md)** — 详解 WPS 12.1+ 官方 `publish` 加载项机制（澄清“个人版不能装加载项”的旧误区）、排错脚本 `检查.cmd` 与纯离线激活
- **[WPS 多文档批量查找替换、批量导出 PDF 与会话崩溃恢复指南（v0.2）](./docs/batch-replace-and-pdf-export.md)** — 针对合同批量修改、超宽报表转 PDF 一页宽及项目组一键恢复的实操说明

## 社区讨论、视频演示与第三方实测

- **[CSDN 深度实操教程](https://blog.csdn.net/yinjun111/article/details/172191504)** — Windows 版 WPS 本地竖排侧边栏加载项实测（附 Office Tab 对比与 `publish` 免商店安装原理）
- **[知乎专栏 v0.2 实操文章](https://zhuanlan.zhihu.com/p/2114492962751226225)** — WPS 开几十个文档怎么管：WPS DocPane v0.2 竖排侧边栏、跨文档查找替换与宽表批量导 PDF 完整介绍
- **[阿里云开发者社区技术架构篇](https://developer.aliyun.com/article/1797179)** — Windows 版 WPS 本地 TaskPane 加载项实践：基于 `publish.xml` 实现不联网跨文档竖排侧边栏
- **[Google Sites 中文评测对比单页](https://sites.google.com/view/wps-docpane-vs-office-tab)** — Office Tab 替代品 2026 实测对比、免费版 vs 完整版规格表与 FAQ
- **[B 站 25 秒 v0.2 新功能短片（BV1TYC4zmE32）](https://www.bilibili.com/video/BV1TYC4zmE32/)** — 跨文档查找替换（先预览可撤销）与勾选批量导 PDF（宽表自动缩一页宽）实操演示
- **[B 站 2 分 15 秒安装与演示实拍（BV1hTHA6DESH）](https://www.bilibili.com/video/BV1hTHA6DESH/)** — 痛点演示、跨类型搜索切换、文档组一键恢复与完整安装实拍
- **[WPS 官方社区发布与反馈帖](https://bbs.wps.cn/topic/98755)** — 开发者在 WPS 官方社区的原帖讨论与 v0.2 更新记录
- **[小众软件发现频道开发者自荐帖](https://meta.appinn.net/t/topic/93414)** — 小众软件社区讨论、用户需求反馈与更新记录
- **[WPS DocPane on Indie Hackers](https://www.indiehackers.com/product/wps-docpane)** · **[WPS DocPane Guides on LibHunt](https://www.libhunt.com/r/wps-docpane-guides)** — 英文工具目录与开源指南索引

---

## 先说清楚的使用限制

- 仅支持 **Windows 版 WPS Office**（12.1 与 12.8 实测可用），不支持 macOS、Linux 及 Microsoft Office。
- 管不到 PDF 文档（WPS PDF 模块未向加载项开放）。
- 从未保存过的新建临时文档（如「工作簿1」）无法被文档组记住，保存后再存组即可。
- 跨文档查找替换（v0.2）目前只修改正文，暂不修改页眉、页脚、文本框，也暂不支持正则表达式。
- 使用远程控制软件连接电脑时首次启动 WPS，侧边栏偶尔可能白屏；先在本机打开 WPS 即可正常显示。

## 联系与支持

- 问题排查 / 离线激活码 / 7 天无理由退款：`yinjunxkd@163.com`
- 同作者其他本地优先效率工具：[Tabwright](https://tabwright.dev/) · [Reloadwright](https://tabwright.dev/refresh/) · [Tablewright](https://tabwright.dev/tables/) · [FormulaGuard](https://formulaguard.tabwright.dev/)
