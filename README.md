# 事序 SHIXU

[打开事序介绍网站](https://zstdjan.github.io/shixu/)

一款叫「事序」的 Windows 待办软件。

平时可以贴便签、列待办、写图文日记，也能在日历里看安排。

遇到工程协调、问题排查、材料申报这类要反复跟进的事，可以单独建一个「事项」，把每次进展、下一步待办、截图和附件都放进去。隔几周再打开，也能看清上次跟到哪一步、当时是怎么定的、还有什么待确认。

需要汇报或交接时，可以按模板把事项和过程记录导出成 PDF 或 Word，也可以连同原始附件一起打包发给接手的人。

事序的资料保存在独立的本地文件夹里，可以整库备份、用网盘同步，也可以复制到另一台电脑接着用。

[![你以为的 vs 实际的 · 打了勾，事就办完了吗？](assets/periwinkle/cover-03.webp)](assets/periwinkle/cover-03.png)

[![水墨路线总览 · 顺手记，跟到底](assets/periwinkle/cover-01.webp)](assets/periwinkle/cover-01.png)

[![事序 SHIXU 功能总览](assets/periwinkle/01.webp)](assets/periwinkle/01.png)

[下载与环境](#下载与环境) · [功能](#功能) · [功能配图](#功能配图) · [首次使用](#首次使用) · [反馈与支持](#反馈与支持)

## 下载与环境

个人开发，免费使用。支持 **Windows 11 x64** 和下述已验证的 Win10 环境。

**Win10 支持范围：** Windows 10 专业版 22H2 x64（19045.6456）。其它 Win10 版本、LTSC、ARM 和跨屏尚未验证。

<!-- SHIXU_DOWNLOADS_START -->
- [下载稳定版（推荐）](https://github.com/ZSTDJan/shixu/releases/download/v0.3.21/SHIXU-0.3.21-win-x64-setup.exe) · 0.3.21 · [更新说明](https://github.com/ZSTDJan/shixu/releases/tag/v0.3.21) — 适合日常持续使用。
- [下载尝鲜版](https://github.com/ZSTDJan/shixu/releases/download/v0.3.20/SHIXU-0.3.20-preview-win-x64-setup.exe) · 0.3.20 · [更新说明](https://github.com/ZSTDJan/shixu/releases/tag/v0.3.20) — 提前体验新功能，参与测试反馈。
当前稳定版已包含这批尝鲜改动，日常使用建议选择稳定版。
<!-- SHIXU_DOWNLOADS_END -->

**升级提醒**　旧版应用密码不会自动转成资料库密码。需要保护的库，请逐个打开，在「设置 → 资料库 → 设置密码」中重新设置。

## 功能

- **AI 工具** — 在「设置 → AI 连接」选好服务后，点总览右上角的 AI，问项目进展或写周报。收集卡也能按需开启自动建待办。
- **快捷工具** — 点主窗口左下角的蜂巢图标，或按 Ctrl+Alt+K，输入名称就能切换页面、打开程序或文件夹、运行 AI 工具。
- **排班与调休** — 在「设置 → 排班与调休」安排轮班、补班和休息日。开启「待办排期」后，选「仅工作日」就会按班表排期。
- **总览工作台** — 把日历、待办、关注事项和常用工具放在一起，按需调整组件。
- **待办与四象限** — 用列表查看详情，用四象限安排优先级。两个视图共用同一份待办。
- **日历** — 按年、月、周查看排期，设置重复待办和提醒。
- **快速收集** — 用快捷键把其他软件里的文字、图片和文件存成收集卡。
- **收集板** — 分区整理卡片，从卡片内容创建待办或事项。
- **随记** — 按日期写图文记录，可以回看、导出和打印。
- **事项与过程** — 在同一个事项里记录进展、经过、待办和相关材料。
- **资料包交接** — 把所选事项、过程记录和原始附件打包交接。
- **导出模板** — 保存常用版式和字段，换一组内容继续生成 PDF 或 Word。
- **主题与配色** — 自选主色、背景和明暗模式。
- **独立事项库** — 备份或换机时，可以把记录、材料和库内布局一起带走。
- **外部 AI 访问** — 通过 MCP 连接兼容的 AI 客户端读取当前事项库。授权写入后，可创建或修改记录。

## 功能配图

点击图片查看高清原图。时间识别和个人摘录为开发版演示，待办转事项等功能从 0.3.19 尝鲜版起提供。

<a href="assets/periwinkle/02.png"><img src="assets/periwinkle/02.webp" alt="功能全景 · 重新定义待办" width="960" loading="lazy"></a>

<table class="gallery">
<tr>
<td width="50%"><a href="assets/periwinkle/03.png"><img src="assets/periwinkle/03.webp" alt="总览工作台 · 常用放眼前，开工更快" width="480" loading="lazy"></a><br>总览工作台</td>
<td width="50%"><a href="assets/periwinkle/04.png"><img src="assets/periwinkle/04.webp" alt="桌面小窗与收集板 · 随手收，随时用" width="480" loading="lazy"></a><br>桌面小窗与收集板</td>
</tr>
<tr>
<td width="50%"><a href="assets/periwinkle/05.png"><img src="assets/periwinkle/05.webp" alt="待办与附件 · 待办记好，附件跟着走" width="480" loading="lazy"></a><br>待办与附件</td>
<td width="50%"><a href="assets/periwinkle/06.png"><img src="assets/periwinkle/06.webp" alt="时间识别与排期 · 先分轻重，再排时间" width="480" loading="lazy"></a><br>时间识别与排期</td>
</tr>
<tr>
<td width="50%"><a href="assets/periwinkle/07.png"><img src="assets/periwinkle/07.webp" alt="待办转事项 · 小事随手记，大事接着办" width="480" loading="lazy"></a><br>待办转事项</td>
<td width="50%"><a href="assets/periwinkle/08.png"><img src="assets/periwinkle/08.webp" alt="事项与过程轴 · 借到扇子，火灭了吗" width="480" loading="lazy"></a><br>事项与过程轴</td>
</tr>
<tr>
<td width="50%"><a href="assets/periwinkle/09.png"><img src="assets/periwinkle/09.webp" alt="随记与打印 · 把一天写成图文日记" width="480" loading="lazy"></a><br>随记与打印</td>
<td width="50%"><a href="assets/periwinkle/10.png"><img src="assets/periwinkle/10.webp" alt="主动 AI 与 MCP · AI 就在手边" width="480" loading="lazy"></a><br>主动 AI 与 MCP</td>
</tr>
<tr>
<td width="50%"><a href="assets/periwinkle/11.png"><img src="assets/periwinkle/11.webp" alt="导出与交接 · 记下经过，交接有据" width="480" loading="lazy"></a><br>导出与交接</td>
<td width="50%"><a href="assets/periwinkle/12.png"><img src="assets/periwinkle/12.webp" alt="外观与本地资料库 · 外观随你，资料归你" width="480" loading="lazy"></a><br>外观与本地资料库</td>
</tr>
</table>

## 首次使用

1. 第一次打开时，新建事项库。如果已有资料，选择「打开已有事项资料库」，选中整个库文件夹。
2. 新建后进入总览，点击「快速上手」，打开第一张示例卡。
3. 跟着卡片做一次操作，例如把一段文字收成卡片，或安排一条待办。

[查看使用手册](https://zstdjan.github.io/shixu/manual.html#首次使用)

## 反馈与支持

### 交流与反馈

- QQ 群「事序-交流」 · **89641678**
- 反馈邮箱 · [w.jan@FOXmail.com](mailto:w.jan@FOXmail.com)

反馈问题时，可以附上事序版本和复现步骤。

<img class="qr" src="assets/feedback-qq.png" alt="事序交流 QQ 群二维码" width="160" height="160" loading="lazy">

### 支持事序

如果事序对你有帮助，欢迎在 GitHub 点亮 Star，也可以扫码赞助。

<table class="support-codes">
<tr>
<td align="center"><img class="qr" src="assets/sponsor-wechat.png" alt="微信赞助二维码" width="160" height="160" loading="lazy"><br>微信</td>
<td align="center"><img class="qr" src="assets/sponsor-alipay.png" alt="支付宝赞助二维码" width="160" height="160" loading="lazy"><br>支付宝</td>
</tr>
</table>
