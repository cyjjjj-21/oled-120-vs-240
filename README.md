# OLED 动态画质对比

在同一块 240 Hz OLED 上比较两种显示方式。每段 5 秒，1000 × 1000 像素，SDR。**9 组场景包含 9 对 A/B 视频，另附 4 个动画同屏版。**

| 版本 | 每段帧数 | 屏幕上显示的内容 |
| --- | ---: | --- |
| A · 120 fps | 600 | 每帧显示完整画面，保持两次刷新。 |
| B · 240 fps | 1200 | 同一帧拆成两张，先显示第 1、3、5…行，再显示第 2、4、6…行。其他行填黑，保留的行提高亮度。 |
| AB · 动画附加版 | 1200 | 同一场景左半用 A，右半用 B。可追踪同一个球穿过中线，比较亮度和轮廓。 |

A 和 B 每秒都有 120 个不同的运动位置。B 把每行连续点亮的理想时长从约 8.33 毫秒缩短到 4.17 毫秒，奇偶行的点亮时间也错开了 4.17 毫秒。观察时请把清晰度、流畅度和闪烁分开判断。

[屏保单片](#屏保单片下载)　[实拍单片](#实拍单片下载)　[分包下载与播放](#分包下载与播放)

## 屏保单片下载

点击表格中的文件大小即可下载单个 MP4。每段 5 秒。也可[下载四组合集，约 88 MB](../../releases/download/v003/Screensavers-v003.zip)。

| 场景 | A 完整帧 · 120 fps | B 亮度补偿拆行 · 240 fps | AB 左右同屏 · 240 fps |
| --- | ---: | ---: | ---: |
| 方框弹球 Bounce | [6.5 MB](../../releases/download/v003/Bounce_A_120_v003.mp4) | [9.8 MB](../../releases/download/v003/Bounce_B_240_v003.mp4) | [12.1 MB](../../releases/download/v003/Bounce_AB_240_v003.mp4) |
| 三球横移 Cruise | [10.6 MB](../../releases/download/v003/Cruise_A_120_v003.mp4) | [17.2 MB](../../releases/download/v003/Cruise_B_240_v003.mp4) | [16.9 MB](../../releases/download/v003/Cruise_AB_240_v003.mp4) |
| 环形公转 Orbit | [10.6 MB](../../releases/download/v003/Orbit_A_120_v003.mp4) | [14.2 MB](../../releases/download/v003/Orbit_B_240_v003.mp4) | [15.6 MB](../../releases/download/v003/Orbit_AB_240_v003.mp4) |
| 重力弹跳 Gravity | [9.1 MB](../../releases/download/v003/Gravity_A_120_v003.mp4) | [11.8 MB](../../releases/download/v003/Gravity_B_240_v003.mp4) | [13.4 MB](../../releases/download/v003/Gravity_AB_240_v003.mp4) |

[查看屏保单片 SHA-256 校验值](./Screensavers-v003.sha256)

## 实拍单片下载

每行是同一镜头的两个版本。点击文件大小可直接下载原画质 MP4，双片 ZIP 另含播放列表、说明和 Excel 记录表。

| 场景 | A 完整帧 · 120 fps | B 亮度补偿拆行 · 240 fps | 双片 ZIP |
| --- | ---: | ---: | ---: |
| 赛马近景 Jockey | [289.5 MB](../../releases/download/v003/Jockey_A_120_v003.mp4) | [453.0 MB](../../releases/download/v003/Jockey_B_240_v003.mp4) | [725.7 MB](../../releases/download/v003/Jockey-v003.zip) |
| 赛马出闸 ReadySetGo | [342.5 MB](../../releases/download/v003/ReadySetGo_A_120_v003.mp4) | [572.1 MB](../../releases/download/v003/ReadySetGo_B_240_v003.mp4) | [889.9 MB](../../releases/download/v003/ReadySetGo-v003.zip) |
| 快艇近景 YachtRide | [282.1 MB](../../releases/download/v003/YachtRide_A_120_v003.mp4) | [422.7 MB](../../releases/download/v003/YachtRide_B_240_v003.mp4) | [693.8 MB](../../releases/download/v003/YachtRide-v003.zip) |
| 海峡远景 Bosphorus | [276.5 MB](../../releases/download/v003/Bosphorus_A_120_v003.mp4) | [413.0 MB](../../releases/download/v003/Bosphorus_B_240_v003.mp4) | [677.6 MB](../../releases/download/v003/Bosphorus-v003.zip) |
| 花间蜜蜂 HoneyBee | [280.5 MB](../../releases/download/v003/HoneyBee_A_120_v003.mp4) | [443.9 MB](../../releases/download/v003/HoneyBee_B_240_v003.mp4) | [706.6 MB](../../releases/download/v003/HoneyBee-v003.zip) |

[查看实拍单片 SHA-256 校验值](./Footage-v003.sha256)

实拍素材 © Digiturk，来自 [UVG 数据集](https://tie-ultravideo.rd.tuni.fi/dataset.html)，仅限 [CC BY-NC 3.0 非商业用途](https://creativecommons.org/licenses/by-nc/3.0/)。

单片循环播放示例。将命令末尾的文件名替换为下载的 MP4 文件名。

```sh
mpv --no-config --fs --video-unscaled=yes --video-sync=display-resample --interpolation=no --hwdec=no --loop-file=inf Bounce_AB_240_v003.mp4
```

## 分包下载与播放

[下载全套视频分包](../../releases/tag/v003)　[下载 Excel 观察指南和个人记录表](./OLED-observation-v003.xlsx)　[查看 SHA-256 校验值](./SHA256SUMS)

视频放在 GitHub Releases。解压任意一个分包即可独立播放，包内有播放列表、说明和同一份空白 Excel。仓库的源代码压缩包仅含文档、表格和校验值。

1. 将显示器设为原生分辨率、固定 240 Hz、SDR。关闭插帧、额外插黑和缩放。保持一个视频像素对应一个物理像素，四周留黑正常。
2. 用本地播放器打开文件。建议使用 [mpv](https://mpv.io/manual/stable/) 软件解码 H.264 4:4:4。在线预览、转码和缩放可能改变奇偶行内容。按 `i` 检查刷新率与掉帧，若持续掉帧，先排查播放问题。
3. 在解压后的播放列表所在目录执行以下命令，按 `>` 或 `<` 切换，按 `q` 退出。屏保包可把 `Pairs-v003.m3u8` 换成 `Crossing-v003.m3u8` 观看同屏版。

```sh
mpv --no-config --fs --video-unscaled=yes --video-sync=display-resample --interpolation=no --hwdec=no --loop-playlist=inf --playlist=Pairs-v003.m3u8
```

## 九组观察表

### 屏保动画

| 场景 | 第一遍看哪里 | 重播时怎么比较 | 关注的细节 |
| --- | --- | --- | --- |
| 01 方框弹球 Bounce | 跟住白球中心，看斜向移动。 | 球通过中线时看前后两侧的圆弧。 | 轮廓有多宽？球后面是否多出一条淡边？亮度有没有突然变化？ |
| 02 三球横移 Cruise | 先追下方紫球，再追上方绿球。 | 每遍只看一个球。上、中、下速度约为每秒 330、659、989 像素。 | 比较同一球在 A、B 中的拖尾长度。差别从哪档速度开始容易辨认？ |
| 03 环形公转 Orbit | 先凝视中心金球，再追外圈红球。 | 红球经过顶部、底部时横移，经过左右两侧时竖移。 | 比较同一球不同方向上的毛边和闪动。固定视线后，余光中的差异是否还在？ |
| 04 重力弹跳 Gravity | 跟随红球完成一次起落。 | 比较最高点和落地前的球体下缘，避开触地阴影。 | 快速下落时有没有分叉、增厚或抖动？到最高点时差别是否减小？ |

### 实拍场景

每组的场景名称链接到包含 A 和 B 的独立下载包。

| 场景 | 第一遍看哪里 | 重播时怎么比较 | 关注的细节 |
| --- | --- | --- | --- |
| [05 赛马近景 Jockey](../../releases/download/v003/Jockey-v003.zip) | 前半跟住马眼，后半看马腿。 | 先看贴着马脸的缰绳，再看马蹄掠过草地。 | 缰绳是否连续？马腿交错时，前后两条腿能否分开？ |
| [06 赛马出闸 ReadySetGo](../../releases/download/v003/ReadySetGo-v003.zip) | 选一名骑手，跟住头盔。 | 再看后方栏杆和楼窗。 | 头盔是否稳定？细线快速掠过时，是否出现断续或重影？ |
| [07 快艇近景 YachtRide](../../releases/download/v003/YachtRide-v003.zip) | 看船尾红旗和白浪。 | 船驶出时，比较同一段水面反光。 | 旗杆边缘是否平直？浪花的亮点是否格外闪烁？ |
| [08 海峡远景 Bosphorus](../../releases/download/v003/Bosphorus-v003.zip) | 注视远桥，再跟住船头。 | 看浅色天空、桥面细线和船头白浪。 | 天空有无明暗起伏？远桥是否稳定？分开记录亮度和模糊。 |
| [09 花间蜜蜂 HoneyBee](../../releases/download/v003/HoneyBee-v003.zip) | 先看中间花瓣，再找左侧的蜜蜂。 | 蜜蜂从花后飞出时，对照腹部条纹和旁边的花瓣。 | 静止花瓣是否也闪动？蜜蜂移动时还能否看清条纹？ |

### 个人记录表

每人每轮填写一份 [Excel](./OLED-observation-v003.xlsx)。各项可选 A、B、无明显差别、无法判断。若重复测试，交换 A 与 B 的播放顺序，保持观看距离、屏幕亮度与视线目标一致。不要提前暗示哪个版本应该更好。

| 项目 | 记录方法 |
| --- | --- |
| 动态清晰度 | 比较轮廓和物体内部细节，选更容易辨认的一版。 |
| 拖影 | 比较运动方向后方的淡边或模糊尾迹，选拖影较少的一版。 |
| 流畅度 | 比较运动是否连续，选顿挫较少的一版。 |
| 闪烁 | 分别观察亮色区域和余光中的目标，选较稳定的一版。 |
| 亮度 | 选择看起来更亮的一版。亮度单独记录。 |
| 综合偏好 | 记录更愿意持续观看的一版。 |
| 其他现象 | 写下差异出现的时间、位置和对象，例如球过中线时有双边。 |

## 亮度与素材

按 SDR 伽马 2.2 估算，B 的有效行相对黑位的信号幅度约为 A 的 1.37 倍，目标是将瞬时发光亮度提高到两倍，抵消一半的点亮时间。实拍 A、B 共用高光压缩曲线，给 B 留出提亮空间。实际亮度取决于面板响应与限亮策略，未做仪器校准。

四组动画为原创。五组实拍原片 Jockey、ReadySetGo、YachtRide、Bosphorus、HoneyBee 版权所有 © Digiturk，来自坦佩雷大学 Ultra Video Group 的 [UVG 数据集](https://tie-ultravideo.rd.tuni.fi/dataset.html)，采用 [CC BY-NC 3.0](https://creativecommons.org/licenses/by-nc/3.0/) 许可，仅限非商业使用。实拍片段经过缩放、裁切、高光调整和编码，B 另加亮度补偿及交替行掩膜。原素材按原样提供，使用条件与免责声明见数据集页面。

参考文献：A. Mercat、M. Viitanen、J. Vanne，[UVG dataset: 50/120fps 4K sequences for video codec analysis and development](https://doi.org/10.1145/3339825.3394937)，ACM MMSys 2020。
