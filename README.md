<div align="center">

<img src="https://raw.githubusercontent.com/shitianyaa/NagramXVideoTimerLSP/20e621df7186db6f93264cb4a6732b755bacf4a8/module/res/drawable-nodpi/ic_launcher_artwork.png" width="120" alt="Nagram 定时播放模块图标">

# Nagram 定时播放

**为 Nagram、NagramX 和 Telegram 提供后台听视频与音视频定时关闭。**

[最新版本](https://github.com/Xposed-Modules-Repo/com.shitianyaa.nagramx.videotimer/releases/latest) · [全部版本](https://github.com/Xposed-Modules-Repo/com.shitianyaa.nagramx.videotimer/releases) · [源码与反馈](https://github.com/shitianyaa/NagramXVideoTimerLSP)

</div>

## 安装和升级

需要 **Android 8.0（API 26）或以上**，以及支持 **libxposed API 102** 的 LSPosed。模块包名为 `com.shitianyaa.nagramx.videotimer`。

| 你使用的宿主 | 下载版本 |
| --- | --- |
| Nagram（`xyz.nextalone.nagram`） | [1.3.4（10304）](https://github.com/Xposed-Modules-Repo/com.shitianyaa.nagramx.videotimer/releases/tag/10304-1.3.4) |
| NagramX（`nu.gpu.nagram`） | [1.3.4（10304）](https://github.com/Xposed-Modules-Repo/com.shitianyaa.nagramx.videotimer/releases/tag/10304-1.3.4) |
| Telegram（`org.telegram.messenger`、`org.telegram.messenger.web`，实验性支持 13.4.6 构建 74211 与 13.5.0 构建 74949） | [1.3.4（10304）](https://github.com/Xposed-Modules-Repo/com.shitianyaa.nagramx.videotimer/releases/tag/10304-1.3.4) |
| NiagramX（`top.nkbe.niagram`） | [1.3.1（10301）](https://github.com/Xposed-Modules-Repo/com.shitianyaa.nagramx.videotimer/releases/tag/10301-1.3.1)，这是支持 NiagramX 的版本 |

1. 在对应版本的 **Assets** 中下载并安装 `NagramTimer-v<版本>-release.apk`。
2. 打开 LSPosed，在「模块」中启用「Nagram 定时播放」，勾选你实际使用的宿主应用。
3. 在 Android 应用信息页强制停止宿主，然后重新打开。所有功能都从宿主进入，模块没有独立桌面入口。

官方 **1.3.4** 与官方 **1.3.3** 使用相同的签名证书，可直接覆盖升级。旧版 `1.0.0` 至 `1.1.0` 以及自建 Debug 包使用不同签名，不能直接覆盖。若系统提示签名不一致，先确认 APK 的来源。

从 1.3.2 起，安装或升级模块后都需要重新启动宿主。之前已打开的宿主进程不会自动载入新版。

## 后台听视频

1. 在聊天或「我的收藏」里打开一条普通视频。
2. 打开视频页右上角的菜单，选择 **听视频**。音频从当前播放位置继续，浮动卡片可以暂停、调整倍速、拖动进度或切换上一条和下一条。
3. 点左上角向下箭头、卡片外的暗色区域，或按系统返回键，即可收起页面并继续后台收听。也可以向下拖动卡片顶部收起。
4. 点聊天顶部的播放栏可回到听视频页。想继续看视频时，点封面或 **返回画面**。

### 视频列表和封面

点听视频页右下角的列表按钮，查看当前会话里的视频。列表打开时会定位到当前播放项并高亮。点一条视频即可切换。

- 列表底部出现 **加载更多视频** 时，点击可继续翻页。若显示「加载失败，点此重试」，可直接在底部重试。
- 「我的收藏」等会话的「媒体」页可能把图片和视频一起计数。听视频列表只显示视频，比较数量时请使用宿主的纯视频筛选。
- 宿主提供清晰缩略图时，加载完成后会替换低清预览。遇到只有低清缩略图的视频，列表会保留能取得的预览。
- 「本地完整文件」与「未完整下载」表示视频文件的本地状态。预览图和视频本体分别加载。

系统媒体卡片会按当前队列显示可用的切换方向。如果某个方向没有按钮，可以回到听视频页，查看列表里是否还有视频可加载。

### 视频定时

点听视频页右上角的定时按钮，可设定播放时长，也可选择 **当前视频播放结束后** 停止。按时长定时期间切换视频，会沿用剩余时间。再次打开同一入口，可以调整时长或取消。宿主具备内置视频定时时，听视频页会使用宿主提供的定时功能。

<p align="center"><img src="https://raw.githubusercontent.com/shitianyaa/NagramXVideoTimerLSP/20e621df7186db6f93264cb4a6732b755bacf4a8/assets/screenshots/listen-video-timer.png" width="420" alt="听视频页右上角的定时按钮与剩余时间"></p>

## 音乐和音频文件定时

1. 开始播放音乐或音频文件，点聊天顶部的播放栏，展开完整播放器。
2. 点右下角 **⋮**，选择 **定时关闭**。
3. 可直接选 **15、30、45、60、90 分钟**，或调整小时和分钟后点 **应用**。自定义范围是 **1 分钟至 23 小时 59 分钟**。小时为 0 时，分钟从 1 开始。
4. 菜单会显示剩余时间。重新打开定时面板，可调整或取消。

音频定时按实际播放时间累计。暂停、等待下载或缓冲时暂停计时，同一账号切歌会沿用剩余时间。到期后暂停播放并保留进度。切到聊天语音、视频或另一个账号，或者关闭播放器、重启宿主时，音频定时会清除。

只想听完当前曲目时，可以在宿主播放器左下角的循环／随机菜单里选择 **播放一次**。

<div align="center">
<img src="https://raw.githubusercontent.com/shitianyaa/NagramXVideoTimerLSP/20e621df7186db6f93264cb4a6732b755bacf4a8/assets/screenshots/audio-timer-menu.png" width="190" alt="音乐播放器更多菜单中的定时关闭入口">
<img src="https://raw.githubusercontent.com/shitianyaa/NagramXVideoTimerLSP/20e621df7186db6f93264cb4a6732b755bacf4a8/assets/screenshots/audio-timer-panel.png" width="270" alt="音频定时面板的预设时长、自定义时长和取消按钮">
</div>

截图来自 1.3.1 的历史版本，用于说明菜单入口和按钮位置。

## 兼容范围

| 宿主版本 | 已验证的内容 |
| --- | --- |
| Nagram **13.4.6（1267）** | 听视频列表分页、封面预览。 |
| Nagram **13.4.4（1266）** | 较早的调试构建验证了后台听视频及页内、系统媒体切换。 |
| NagramX **12.9.2-4335a2e（1260）** | 1.3.1 记录了视频切换、跨视频定时、顶部播放栏、系统媒体控制和返回画面。 |

当前适配范围为单 APK 安装的宿主。宿主更新可能改变菜单或播放接口。如果更新后入口消失，请在反馈里附上新的宿主版本和构建号。

## 常见问题

### 安装后找不到「听视频」

检查 LSPosed 模块是否启用、作用域是否勾选了正确的宿主，再强制停止宿主并重新打开。请用普通视频测试菜单入口。

### 列表没显示媒体页的全部条目

视频列表按页加载。先看底部有无「加载更多视频」，再与宿主单独筛选出的纯视频数量对照。若纯视频数量仍不同，请在反馈里提供两边的数量及进入列表的步骤。

### 卸载或重装前怎么确认下载的是正式包

从本仓对应的 Release 下载文件名以 `-release.apk` 结尾的附件。1.3.4 在本仓和源码仓发布的 APK 内容相同。

## 更新记录和问题反馈

- [版本更新日志](https://github.com/shitianyaa/NagramXVideoTimerLSP/blob/main/CHANGELOG.md)
- [源码仓库](https://github.com/shitianyaa/NagramXVideoTimerLSP)
- [提交问题](https://github.com/shitianyaa/NagramXVideoTimerLSP/issues/new)

反馈时请写明 **模块版本、宿主版本及构建号、Android 和 LSPosed 版本、复现步骤**。有条件时附对应时段的 LSPosed 日志，并删去账号、会话名称等个人信息。
