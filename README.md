# 事序 SHIXU

[打开事序介绍网站](https://zstdjan.github.io/shixu/) · [下载与环境](#下载与环境) · [使用手册](https://zstdjan.github.io/shixu/manual.html)

**事序是一款免费的 Windows 桌面待办软件。** 平时可以贴便签、列待办、排日程、写图文日记。遇到需要反复跟进的事，把每次进展、原始文件和下一步放在同一个事项里。几周后再打开，也能看清上次谈到了哪一步。

记录和附件保存在本地，断网也能用。需要汇报或交接时，可以按模板导出 Word 或 PDF，再把原始附件一起打包。

<details>
<summary>English overview · SHIXU for Windows (Chinese interface)</summary>

**SHIXU is a free, local-first task manager for Windows.** Plan your day, keep a journal and track work that takes more than one step. Each case keeps the original files, decisions and next steps together. The desktop interface is in Chinese.

[Download the stable release](https://github.com/ZSTDJan/shixu/releases/latest) · [Release notes](https://github.com/ZSTDJan/shixu/releases) · [Product tour in Chinese](https://zstdjan.github.io/shixu/) · [Manual in Chinese](https://zstdjan.github.io/shixu/manual.html)

### When a completed task needs follow-up

You check the sign-up sheet for your weekend book club. All 18 seats are full and two readers are on the waiting list. You check off “Confirm attendance.” The next day, two readers cancel. Who took their seats? Did the host get the revised seating plan?

Create a **case** for the book club to keep a running record.

- **Capture the original message.** Save the chat text, seating plan and sign-up sheet on a collection card. Select “Confirm attendance by Friday” to create a task. You can return to the original card from the task details.
- **Log each change.** Record when the seats filled up, who canceled and when you contacted the waiting list. Add a follow-up task to send the host the new seating plan.
- **Hand it over.** Review the timeline and export a Word or PDF report from a template. Select the original files to include in the handover package.

The same approach works for client follow-ups, site coordination, troubleshooting and document submissions. Weeks later, you can still find the original message, the file it referred to and the next person to contact.

### Everyday tools

- Drag text, images or files into a floating task window. Keep frequently used cards on the desktop.
- Arrange dashboard widgets, prioritize tasks in an Eisenhower matrix and plan your week on the calendar.
- Set your own shifts and days off. New tasks scheduled for workdays only can follow your roster.
- Write a journal with photos, browse entries by date and export to PDF for printing.
- Optionally connect an AI service to summarize your progress or draft a weekly report. You can also grant a compatible external AI client access to a specific library through MCP.

### Storage and getting started

Your records and attachments stay in a local library folder you choose. You can work offline without setting up AI, keep separate work and personal libraries, and copy a whole library for backup or transfer to another computer.

Download the stable release for everyday use. Create a library or open an existing library folder. On the dashboard, open the illustrated quick start and use the left and right arrow keys to turn the pages. You can import practice cards from the manual.

Version 0.3.21 brings date and reminder recognition in task titles, task-to-case conversion, inline attachments and a personal quote collection to the stable release.

</details>

<p><a href="https://www.bilibili.com/video/BV1Hr2pziEK3/"><img src="assets/shixu-video-cover.webp" width="24%" align="middle" alt="事序演示视频封面「顺手记，跟到底」"></a>&nbsp; <strong><a href="https://www.bilibili.com/video/BV1Hr2pziEK3/">▶ 在 B 站观看完整演示</a></strong> <sub>10:24</sub></p>

[![你以为的 vs 实际的 · 打了勾，事就办完了吗？](assets/periwinkle/cover-03.webp)](assets/periwinkle/cover-03.png)

[![水墨路线总览 · 顺手记，跟到底](assets/periwinkle/cover-01.webp)](assets/periwinkle/cover-01.png)

[![事序 SHIXU 功能总览](assets/periwinkle/01.webp)](assets/periwinkle/01.png)

[下载与环境](#下载与环境) · [功能](#功能) · [功能配图](#功能配图) · [首次使用](#首次使用) · [反馈与支持](#反馈与支持)

## 下载与环境

个人开发，免费使用。支持 **Windows 11 x64** 和下述已验证的 Win10 环境。

**Win10 支持范围：** Windows 10 专业版 22H2 x64（19045.6456）。其它 Win10 版本、LTSC、ARM 和跨屏尚未验证。

<!-- SHIXU_DOWNLOADS_START -->
- [下载稳定版（推荐）](https://github.com/ZSTDJan/shixu/releases/download/v0.3.23/SHIXU-0.3.23-win-x64-setup.exe) · 0.3.23 · [更新说明](https://github.com/ZSTDJan/shixu/releases/tag/v0.3.23) — 适合日常持续使用。
- [下载尝鲜版](https://github.com/ZSTDJan/shixu/releases/download/v0.3.20/SHIXU-0.3.20-preview-win-x64-setup.exe) · 0.3.20 · [更新说明](https://github.com/ZSTDJan/shixu/releases/tag/v0.3.20) — 提前体验新功能，参与测试反馈。
当前稳定版已包含这批尝鲜改动，日常使用建议选择稳定版。
<!-- SHIXU_DOWNLOADS_END -->

**升级提醒**　旧版应用密码不会自动转成资料库密码。需要保护的库，请逐个打开，在「设置 → 资料库 → 设置密码」中重新设置。

## 功能

### 勾掉了「确认人数」，第二天又有人请假

读书会的 18 个座位已满，还有两个人候补。第二天，两位读者临时请假。谁来补位？改过的座位图发给主持人了吗？

把「周末读书会」建成一个**事项**，名单怎么变、后面还要做什么，都能接着记。

- **收到消息，先收好。** 把群里的文字、座位图和报名表存进收集卡，选中「周五前确认人数」创建待办。想核对消息，点待办详情里的「来自收集卡」就能回到原卡。
- **事情有变化，接着记。** 先记下「18 人已满，2 人候补」。第二天，追加「两位读者请假，已通知候补」，再给自己留一条「把新版座位图发给主持人」。
- **临时换人，交接时带上原件。** 沿时间轴看清哪天改了什么，按模板导出 Word 或 PDF，需要时把报名表、座位图等原始附件一起打包。

工程协调、客户跟进、问题排查和材料申报，也可以按这个办法记录。

### 日常使用

| 想做什么 | 在事序里怎么做 |
| --- | --- |
| 手上正忙，先把事情记下来 | 把文字、图片或文件拖进桌面待办小窗，常看的收集卡可以悬浮在桌面上 |
| 看今天先做什么 | 在总览自由搭配小组件，用四象限调整优先级，在周历里安排时间 |
| 写下安排，顺便设提醒 | 输入「明天下午三点交图，提前十分钟提醒」，核对识别的时间和提醒。要长期跟进，可以把待办转为事项 |
| 轮班、补班怎么排 | 到「设置 → 排班与调休」设好班表，开启「待办排期」。新建待办选「仅工作日」就能按班表安排 |
| 记下今天的见闻 | 在随记里写图文日记，按日期回看，导出 PDF 或打印 |
| 保存喜欢的句子 | 在快速收集里加入摘录，或批量导入已有的句子 |
| 快速找到工具 | 按 Ctrl+Alt+K，输入名称切换页面、打开程序或文件夹 |
| 整理周报 | 在「设置 → AI 连接」选用本机 CLI 或 API，按需整理记录。外部 AI 客户端通过 MCP 连接，读写权限单独设置 |

### 资料保存与迁移

工作和生活可以分开建库。切换主题、调整配色后，照常在本地记录和查阅，无需配置 AI。备份或换电脑时，先退出事序，再复制整个资料库文件夹。

## 功能配图

点击图片查看高清原图。时间识别、个人摘录、待办转事项和正文附件均已包含在 0.3.21 稳定版中。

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

1. 打开事序，点「新建库…」。已有资料库时，选择整个库文件夹。
2. 在总览点「快速上手」，用左右方向键翻看图文教程。想查具体操作，点「详细手册」搜索。
3. 想跟着练习，在齿轮菜单打开「使用手册」，点右上角「导入上手示例…」。打开「入门练习」，试着选中收集卡里的一句话，右键创建待办，再从待办详情回到原卡。

[查看首次使用教程](https://zstdjan.github.io/shixu/manual.html#首次使用)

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
