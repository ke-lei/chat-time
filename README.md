# AFC

**大肥鱼海蓝版 · Windows x64 · 仅限非商业使用**

AFC 把互动桌宠、悬浮时钟、Codex 对话时间线和 ClipNest 剪贴记录放在同一个桌面面板中。用关键词找回 Codex 对话，查看所属项目和消息时间线，也可以为选中的对话开启回复标时。

[下载 AFC](https://github.com/ke-lei/chat-time/raw/refs/heads/main/AFC-Windows-x64.zip) · [完整源码与测试](https://github.com/ke-lei/chat-time/raw/refs/heads/main/AFC-source.zip) · [SHA-256 校验](SHA256SUMS.txt) · [版权与许可](COPYRIGHT.md)

## 开始使用

1. 解压 `AFC-Windows-x64.zip`，保留 AFC 文件夹中的两个 DLL 和许可文件。
2. 从 [PC2005-cloud/dsh-pet 的动画目录](https://github.com/PC2005-cloud/dsh-pet/tree/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/assets/webm) 获取原作者的透明 WebM。将视频放在 `AFC.exe` 旁的 `PetMedia` 文件夹内。已有素材时，也可用同目录的 `pet-media.txt` 指定本机素材目录，文件中只写一行绝对路径。请保留原始文件名，至少包含 `待机呼吸休闲.webm`。若 `PetMedia` 目录存在，程序优先读取该目录。
3. 先退出旧版，再双击 `AFC.exe` 日常使用。想先用示例数据试用，请运行 `AFC-pet-lab.exe`。缺少可用待机素材时会显示悬浮钟。两个 ZIP 均不附带上游动画。
4. 右键选择桌宠大小、脚下时间和贴边方式。单击互动，双击开关面板。把角色拖到边缘可贴边站立，继续把鼠标拖到屏幕最外侧松开可侧身探头。

## 界面预览

下图使用独立体验版的虚构会话。

| 浅色 | 深色 |
| --- | --- |
| ![AFC 浅色界面](AFC-day.png) | ![AFC 深色界面](AFC-night.png) |

## 本次修复

- 在隐藏桌宠后调整大小，再显示时保留原有位置和贴边方向。
- 打开外观设置时从托盘暂停或恢复散步，设置页同步更新。点击应用不会回退到旧状态。
- 海蓝版仅提示完整更新包，不再尝试单独替换可执行文件。
- 修复便携版诊断报告中登录启动状态可能显示错误的问题。
- 纠正体验版和日常版测试的默认路径，增加标题栏、托盘和菜单名称检查。

## 版权与致谢

本项目仅供非商业使用。大肥鱼是社区同人形象，与 DeepSeek 官方无隶属关系。

角色原型「溟月」由 [@上善无形](https://space.bilibili.com/4456176) 创作。DeepSeek 版女仆鲸鱼娘由 [@ZipZipPipe](https://space.bilibili.com/4168597) 设计。头像参考图与动画来源为 [PC2005-cloud/dsh-pet](https://github.com/PC2005-cloud/dsh-pet)。本版对头像进行了无字透明底改绘，角色形象与改绘头像遵循 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans) 的署名、非商业性使用和相同方式共享要求。

上游代码、动画及第三方运行库的许可范围分别列于 [版权与非商业使用声明](COPYRIGHT.md) 和包内的「许可与署名」目录。请保留原作者署名及链接。
