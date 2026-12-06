<p align="center">
  <img width="120" src="doc/images/icon.png" alt="寻音">
</p>

<h1 align="center">寻音</h1>

<p align="center">基于 LX Music 移动版的界面重构版</p>

<p align="center">
  <a href="https://github.com/aniface-satar/xunyin/releases/latest"><img alt="release" src="https://img.shields.io/github/v/release/aniface-satar/xunyin?label=release&color=4C8DF6"></a>
  <img alt="platform" src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white">
  <img alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack%20Compose-4285F4?logo=jetpackcompose&logoColor=white">
  <img alt="license" src="https://img.shields.io/github/license/aniface-satar/xunyin">
</p>

<p align="center">
  <img src="doc/images/screenshots/player.jpg" alt="竖屏播控页" height="360">
  <img src="doc/images/screenshots/discover.jpg" alt="发现页" height="360">
  <img src="doc/images/screenshots/liked.jpg" alt="我喜欢" height="360">
</p>

<p align="center">
  <img src="doc/images/screenshots/player-wide.jpg" alt="平板横屏播控页" width="430">
  <img src="doc/images/screenshots/player-wide-lyrics.jpg" alt="平板横屏歌词页" width="430">
</p>

<p align="center"><sub>竖屏播控 · 发现页 · 我喜欢 ｜ 平板横屏播控 · 横屏歌词</sub></p>

## 功能特性

- **多源音源**：酷我、酷狗、咪咕、QQ、网易、B 站等来源统一搜索与播放，支持自定义源与内置源切换。
- **本地音乐**：扫描手机本地曲库，与在线歌曲放进同一套播放队列。
- **个性电台**：按听歌记录推荐，另有新歌速递、推荐歌单。
- **逐字歌词**：在线歌词按字高亮，可长按选句复制或生成歌词海报。
- **MV**：B 站 MV 板块，能直接播视频画面。
- **自定义背景**：任意图片做背景，可调柔光与模糊，每张图独立记忆设置。
- **下载与分享**：按音质下载、可暂停继续；播放页可生成歌曲卡片分享。
- **两套布局**：手机竖屏与平板横屏各自优化，播控页为毛玻璃样式。

## 下载

- 最新版本：[Releases](https://github.com/aniface-satar/xunyin/releases/latest)
- 安装包型号：`xunyin-native-<版本>-release.apk`，要求 Android 8.0 及以上。
- **覆盖安装即可**，歌单、收藏和设置都会保留，不要卸载旧版再装。
- 应用内会自动检查更新；更新失败时用浏览器重新下载安装包。

## 项目定位

寻音是基于 [LX Music 移动版](https://github.com/lyswhut/lx-music-mobile) 的界面重构版。原项目的核心内核保持未修改，播放、歌单数据、自定义源和备份恢复等基础能力继续沿用上游实现；重构集中在界面结构、视觉组织和操作流程，目标是让常用功能更容易被找到、更容易理解、也更容易上手。

LX Music 中导出的歌单可以直接导入到寻音。换句话说，从 LX Music 迁移到寻音时，歌单不需要逐首重建，备份中的列表数据可以在应用内完成导入。

## 与原版的主要不同

- **界面重构**：重新组织导航、列表和播放相关的界面，让高频操作更直观。
- **更低上手门槛**：原版 README 明确说明不以新手友好为目标；寻音则优先关注更清楚的入口、更易理解的层级和更顺手的常用路径。
- **歌单迁移友好**：支持导入 LX Music 导出的歌单备份，降低从原应用迁移的成本。

## 导入 LX Music 歌单

按照备份类型选择导入路径：

1. **完整列表备份**：进入「设置 → 备份与恢复 → 列表数据」，点击「导入列表」并选择 LX Music 导出的歌单备份文件。
2. **单个列表备份**：进入「我的列表」，点击任意列表名右侧的菜单按钮，在菜单中选择「导入」。
3. 若系统或应用直接打开了 `.lxmc` 等列表文件，寻音也会弹出确认提示，确认后即可导入。

导入前建议先在原应用或本应用中完成一次备份，避免同 ID 列表被覆盖时造成误操作。

## 平台

- Android 8.0（API 26）及以上
- 手机竖屏、平板横屏两套界面布局

自 1.4.0 起，界面与播放链路为 Kotlin + Jetpack Compose 原生实现；歌单数据、自定义源和备份格式继续沿用上游。

## 来源与致谢

- 上游项目：[lyswhut/lx-music-mobile](https://github.com/lyswhut/lx-music-mobile)
- 上游许可：[Apache License 2.0](LICENSE)

感谢 LX Music 原作者及所有上游贡献者。本项目在许可允许范围内重构界面，并继续遵循上游的补充协议。

## 项目协议

本项目基于 [Apache License 2.0](LICENSE) 许可证发行。以下协议是原项目对 Apache License 2.0 的补充；其中“本项目”包含寻音及其基于的 LX Music 移动版代码。如有冲突，以以下协议为准。

---

*词语约定：本协议中的“本项目”指 LX Music（洛雪音乐）移动版项目；“使用者”指签署本协议的使用者；“官方音乐平台”指对本项目内置的包括酷我、酷狗、咪咕等音乐源的官方平台统称；“版权数据”指包括但不限于图像、音频、名字等在内的他人拥有所属版权的数据。*

### 一、数据来源

1.1 本项目的各官方平台在线数据来源原理是从其公开服务器中拉取数据（与未登录状态在官方平台 APP 获取的数据相同），经过对数据简单地筛选与合并后进行展示，因此本项目不对数据的合法性、准确性负责。

1.2 本项目本身没有获取某个音频数据的能力，本项目使用的在线音频数据来源来自软件设置内“自定义源”设置所选择的“源”返回的在线链接。例如播放某首歌，本项目所做的只是将希望播放的歌曲名、艺术家等信息传递给“源”，若“源”返回了一个链接，则本项目将认为这就是该歌曲的音频数据而进行使用，至于这是不是正确的音频数据本项目无法校验其准确性，所以使用本项目的过程中可能会出现希望播放的音频与实际播放的音频不对应或者无法播放的问题。

1.3 本项目的非官方平台数据（例如“我的列表”内列表）来自使用者本地系统或者使用者连接的同步服务，本项目不对这些数据的合法性、准确性负责。

### 二、版权数据

2.1 使用本项目的过程中可能会产生版权数据。对于这些版权数据，本项目不拥有它们的所有权。为了避免侵权，使用者务必在 **24 小时内** 清除使用本项目的过程中所产生的版权数据。

### 三、音乐平台别名

3.1 本项目内的官方音乐平台别名为本项目内对官方音乐平台的一个称呼，不包含恶意。如果官方音乐平台觉得不妥，可联系本项目更改或移除。

### 四、资源使用

4.1 本项目内使用的部分包括但不限于字体、图片等资源来源于互联网。如果出现侵权可联系本项目移除。

### 五、免责声明

5.1 由于使用本项目产生的包括由于本协议或由于使用或无法使用本项目而引起的任何性质的任何直接、间接、特殊、偶然或结果性损害（包括但不限于因商誉损失、停工、计算机故障或故障引起的损害赔偿，或任何及所有其他商业损害或损失）由使用者负责。

### 六、使用限制

6.1 本项目完全免费，且开源发布于 GitHub 面向全世界人用作对技术的学习交流。本项目不对项目内的技术可能存在违反当地法律法规的行为作保证。

6.2 **禁止在违反当地法律法规的情况下使用本项目。** 对于使用者在明知或不知当地法律法规不允许的情况下使用本项目所造成的任何违法违规行为由使用者承担，本项目不承担由此造成的任何直接、间接、特殊、偶然或结果性责任。

### 七、版权保护

7.1 音乐平台不易，请尊重版权，支持正版。

### 八、非商业性质

8.1 本项目仅用于对技术可行性的探索及研究，不接受任何商业（包括但不限于广告等）合作及捐赠。

### 九、接受协议

9.1 若你使用了本项目，即代表你接受本协议。

---

若对上游协议有疑问，请参考 [LX Music 移动版项目](https://github.com/lyswhut/lx-music-mobile#readme)。
