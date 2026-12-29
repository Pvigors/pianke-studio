# 片刻导演工作室

在电脑上把一段中文文案做成竖屏动效短片。暂停、画圈、写下改法，生成下一版时保留原片，逐条对照确认。

**[免费体验 1.1.0](https://github.com/Pvigors/pianke-studio/releases/tag/v1.1.0)**　·　[Mac 安装包](https://github.com/Pvigors/pianke-studio/releases/download/v1.1.0/PianKe-1.1.0-macOS-arm64.dmg)　·　[Windows 安装包](https://github.com/Pvigors/pianke-studio/releases/download/v1.1.0/PianKe-1.1.0-Windows-x64.zip)

[文件校验值](https://github.com/Pvigors/pianke-studio/releases/download/v1.1.0/SHA256SUMS.txt)　·　[Skill 库教程](SKILLS.md)　·　[保留的 1.0 版](https://github.com/Pvigors/pianke-studio/releases/tag/v1.0.0)　·　[安装与第一次出片](GUIDE.md)　·　[反馈问题](https://github.com/Pvigors/pianke-studio/issues)

本仓库提供安装包、帮助文档和安装包验证流程。请在 Releases 的 Assets 中选择 DMG 或 ZIP。GitHub 自动生成的 Source code 压缩包只包含仓库资料。

> **签名提醒**　Mac 版采用临时签名，未使用 Apple Developer ID 发行签名，未经 Apple 公证。Windows 版没有发行方数字签名。系统可能拦截，请先核对来源和 SHA-256，保留系统安全保护。设备策略不允许时请勿安装。

## 从一句话到一段能复用的做法

1.1 新增创作 Skill 库。打开「折扣里的数学」，选「数字关系」应用到全片，给第一镜单独加「重点跳字」。数学关系由原始数值驱动画面，换画风时保留原文和单位。

![五个折扣镜头，展示先打折、再提价、回原价所需的百分比](images/discount.jpg)

[5 份可导入的示例](samples) · 9 个内置 Skill · 最多组合 5 项。可按类型整理，添加标签、收藏、预览、导出、回退一版。重复导入同一内容不会制造副本。

![创作 Skill 库与参数预览](images/skills.jpg)

带 pianke 预设的 Skill 可直接在本机改变画面。纯文本 Skill 用于指导模型写作或修改。确认后才会送出模型任务，软件不会执行包内的程序。

## 先完成一条片

1. 打开「老许的交易」模板，点播放看节奏。也可以新建短片，一行写一个镜头。
2. 为某一镜换画风、导入图片，或点「智能混搭」。添加自备旁白和音乐，在「听全片」中检查声音。
3. 导出后暂停，圈出要改的位置，试写「上移 20」。在「智能改片」中核对提案，导出新版，拖动分隔线复核。

![分镜与画面编辑](images/studio.jpg)\n\n支持 15 种动效，输出 1080 × 1920 竖屏影片、封面、SRT 和口播文案。普通导入的视频可批注、对比，应用生成的分镜工程还可继续编辑。

| 版本 | 可用功能 |
| --- | --- |
| 免费体验 | 无需登录，单条导出带体验标记，支持分镜、声音、审片和便携工程 |
| 个人版 | 另含无体验标记导出 |
| 专业版 | 另含批量导出和自定义品牌署名 |

付费版使用离线年授权码。应用内没有收款、自动扣费或代售模型额度。请勿在公开问题区发布激活码、支付凭证、私人联系方式或密钥。

本地编辑、导出与审片可以离线使用。可选的 Claude 桌面扩展、模型 API 和豆包语音依赖用户自己的服务账号，可能另行计费。内置模板没有配音，系统试音只供个人试听。

[隐私说明](PRIVACY.md)　·　[使用与授权](TERMS.md)　·　[第三方组件和 FFmpeg 源码](THIRD_PARTY.md)
