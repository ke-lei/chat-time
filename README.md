# AFC

**大肥鱼海蓝版 · Windows x64 · 仅供非商业使用**

[下载 AFC 完整版（含 115 个动画）](https://github.com/ke-lei/chat-time/releases/latest/download/AFC-Windows-x64.zip)　·　[版本说明](https://github.com/ke-lei/chat-time/releases/latest)　·　[完整源码与测试](https://github.com/ke-lei/chat-time/releases/latest/download/AFC-source.zip)　·　[校验值](https://github.com/ke-lei/chat-time/releases/latest/download/SHA256SUMS.txt)　·　[版权与许可](COPYRIGHT.md)

AFC 把互动桌宠、悬浮时钟、Codex 对话时间线和 ClipNest 剪贴记录放在同一个桌面面板中。大肥鱼的动画可在离线时播放。

## 3.1.1 面板缩放修复

拖动面板左下角的斜线手柄，可以从原来的 420 × 430 继续缩小到 300 × 310。缩小时内容等比调整，放大后恢复正常布局。拖动时右上角保持不动，松开后记住尺寸。左下角的拖动区已扩大到 27 × 28，放大时会避开任务栏。

## 已经在用旧版

**AFC 3.1.0 用户**请打开「维护 → 软件更新」，点「检查更新」再点「立即更新」。更新到 3.1.1 只需下载清单和约 3.45 MB 的程序包，完好的 115 个动画会继续使用。

**旧程序没有安装按钮时**，请[下载最新的旧版更新助手](https://github.com/ke-lei/chat-time/releases/latest/download/AFC-Upgrade.exe)。保存正在编辑的内容，确认助手识别出的旧程序，点「立即更新」。助手内含下载时的完整包和 115 个动画，无需解压或手动搬文件。此前下载的助手只包含当时的版本。

| 当前版本 | 更新方式 |
| --- | --- |
| AFC 3.1.0 及以后 | 打开「维护 → 软件更新」，点「检查更新」，有新版本时点「立即更新」 |
| 大肥鱼 3.0.2、chat-time 1.2.1 和 1.3.0 | 旧程序没有安装入口，首次运行上方更新助手 |
| chat-time 1.4.4、1.4.8 | 从旧版下载后打开更新程序，也可以直接用上方助手 |
| chat-time 1.5.0 至 2.0.0、ai-for-corian 3.0.x 单文件版 | 在维护页重新检查并点击更新。旧程序自动交接，保留原设置。若原程序已改名或无安装按钮，请用上方助手 |

请优先在旧版运行时打开助手。找不到安装位置或存在多份安装时，可选择原来的主程序。助手只识别已核对的原版文件。AFC 3.0.2 原位切换，更早的单文件版保留旧文件，今后请使用 AFC 桌面入口。已开启的旧版 Codex 跟随启动会转换为 Windows 登录启动，未开启的不会自动打开。更新未通过启动检查时会尝试恢复原版。

## 第一次使用

1. 下载 `AFC-Windows-x64.zip`，将整个 AFC 文件夹解压到自己可写入的位置。保留程序旁的 `PetMedia`、播放组件、更新助手、清单和许可文件。
2. 双击 `AFC.exe` 进入日常版。想用示例数据试用，请打开 `AFC-pet-lab.exe`。
3. 单击互动，双击开关面板。右键喂白饭、点播动作、调整大小或隐藏时间。拖到边缘可贴边站立，继续把鼠标拖到最外侧松开可侧身探头。

## 一键更新与修复

进入「维护 → 软件更新」，发现新版后点「立即更新」。AFC 会复查下载量，下载并校验需要的文件，随后在原位置重启。自动检查只查询更新。程序和动画分别比对，未变化的动画不会重新下载。

- 如果缺少动画或播放组件，点「检查更新」，再点「修复动画」或「修复并重启」。体验版占用文件时先关闭体验版。更新需要连接 GitHub。
- 如切换中断，先重新运行 `AFC.exe`。也可运行 `AFC-Update.exe` 恢复。保留备份目录，直到恢复成功。无法启动时可重新下载完整包。单独的 `AFC-App-x64.zip` 供更新器使用。
- `chat-time.exe` 和 `ai-for-corian.exe` 是供历史版本识别的更新附件，文件名沿用旧协议。助手的[源码和测试](https://github.com/ke-lei/chat-time/releases/latest/download/AFC-Upgrade-source.zip)及[校验表](https://github.com/ke-lei/chat-time/releases/latest/download/AFC-Upgrade-SHA256.txt)单独提供。
- 使用自定义动作时，将它们单独存放，在 `AFC.exe` 旁的 `pet-media.txt` 中写入该目录的一行本地绝对路径。迁移时保留此配置。自定义文件缺失或无法打开时，使用内置动画。更新只维护自带的 `PetMedia`，请保留原文件名。

## 界面预览

下图使用独立体验版的示例数据。

| 浅色 | 深色 |
| --- | --- |
| ![AFC 浅色界面](AFC-day.png) | ![AFC 深色界面](AFC-night.png) |

## 版权与致谢

仅限非商业使用。大肥鱼是社区同人形象，与 DeepSeek 官方无隶属关系。角色原型「溟月」由 [@上善无形](https://space.bilibili.com/4456176) 创作，女仆鲸鱼娘由 [@ZipZipPipe](https://space.bilibili.com/4168597) 设计。

全部 115 段原始透明动画及头像参考图来自 [PC2005-cloud/dsh-pet](https://github.com/PC2005-cloud/dsh-pet)。动画内容未修改，头像经过改绘。按 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans) 保留署名、非商业使用及相同方式共享。详情见[素材授权说明](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/README.md#许可)及[版权与许可](COPYRIGHT.md)。第三方组件按各自许可使用。
