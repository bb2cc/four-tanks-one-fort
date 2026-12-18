# 四车一堡 · Four Tanks, One Fort

**1.0 · Windows x64 · 简体中文 / English · 1–4 players**

**[下载游戏 · Download for Windows x64](https://github.com/bb2cc/four-tanks-one-fort/releases/tag/v1.0)**  ·  [玩法说明 · Game guide](玩法说明.txt)

守住大本营，撑过三波进攻。你可以独自驾驶重坦封住路口，也可以让队友架起火箭炮，自己开着机甲跃过砖墙，从敌军身后落地。

Defend one fort through three waves. Hold a choke point in a heavy tank, or have a friend rain rockets down the lane while you jump a mech over the wall and land behind the enemy.

![四人协防，火箭覆盖左路，激光贯穿右路。Four players defend the fort with rockets and lasers.](screenshots/coop.png)

## 下载与启动

在本仓库的 **Releases** 页面下载 **`四车一堡-win64.zip`**，完整解压，双击 **`四车一堡.exe`**。无需安装 Godot。仓库首页的源码压缩包只含本页、截图和说明。

主菜单和暂停页右上角可选择中文或 English，也可按 **L** 或手柄 **Y**。语言保存在本机，队友可各自选择。

- **本地游戏**支持 1～4 人同屏。其他玩家在车库按手柄 A 加入。可用四个手柄，或一套键盘和最多三个手柄。
- **局域网合作**支持 2～4 台电脑，每台一人。房主创建房间，队友输入车库显示的 IPv4 地址加入。选好车按回车或 A 准备，房主出击。所有玩家使用同一版本，房主使用 TCP 28761 端口。
- **十张地图，八种载具。** 每人各有一种主动技能。坦克正面护甲更厚，绕到侧后方能打出更多伤害。队友能挡住直射炮弹，火箭和榴弹可以越过队友。
- **只有大本营失守才算失败。** 玩家阵亡后 15 秒复活。普通、困难、地狱之外，还能自定义敌军数量和血量（50%～1000%），并选择 1～3 名首领。

## Download and play

Open **Releases** in this repository, download **`四车一堡-win64.zip`**, extract it and run **`四车一堡.exe`**. No Godot installation is needed. The repository’s source archive contains documentation and screenshots only.

Choose **English** at the top right of the main menu or pause screen. Press **L** or gamepad **Y** to switch languages. Each computer saves its own preference.

- **Local Play** supports 1–4 players. Press A in the garage to join. Use up to four gamepads, or one keyboard and up to three gamepads.
- **LAN Co-op** supports 2–4 computers on the same network, one player per computer. Use the same version. Choose **Host Game**, then share the IPv4 address shown in the garage. Friends choose **Join Game**, pick a vehicle and press Enter or A to ready up. The host uses TCP port 28761.
- **Eight vehicles, ten maps.** Each vehicle has a unique skill. Flank heavy armor for more damage. Allies block direct shots, but rockets and howitzer shells fly over them.
- **You lose only when the fort falls.** Players respawn after 15 seconds. Choose Normal, Hard or Hell, or set enemy count and HP independently from 50% to 1000% and fight 1–3 bosses.

## 操作 · Controls

| 操作 / Action | 键盘 / Keyboard | 手柄 / Gamepad |
| --- | --- | --- |
| 移动与转向 / Move and turn | WASD / ↑ ↓ ← → | Left stick / D-pad |
| 向前射击 / Fire forward | Space / J | A / RT |
| 技能或驻扎 / Skill or deploy | K / Shift | X |
| 确认落点 / Confirm target | Enter / Left click | A |
| 暂停 / Pause | P | Start |
| 车库选关 / Stage select in garage | T | X |
| 切换语言 / Switch language | L | Y |

[玩法说明与英文指南 · Full instructions and English quick start](玩法说明.txt)

## 截图 · Screenshots

| 八种载具 · Garage | 关卡地图 · Stages |
| --- | --- |
| [![选择载具](screenshots/garage.png)](screenshots/garage.png) | [![Stage selection](screenshots/stages-en.png)](screenshots/stages-en.png) |
| **局域网合作 · LAN Co-op** | **首领战 · Boss battle** |
| [![四人房间](screenshots/lobby.png)](screenshots/lobby.png) | [![Storm Cannon](screenshots/boss-en.png)](screenshots/boss-en.png) |

[中文标题](screenshots/title.png) · [English title](screenshots/title-en.png) · [全部截图 / All screenshots](screenshots/)

## 开发与许可 · Credits

本游戏使用 [Godot Engine](https://godotengine.org/license/) 开发。OpenAI Codex 辅助编程、测试、界面设计和翻译。标题背景由 OpenAI 图像生成工具生成。游戏脚本绘制载具、地块和标题字标，音乐与音效由程序合成。

Built with [Godot Engine](https://godotengine.org/license/). OpenAI Codex assisted with programming, testing, UI design and translation. The title background was generated with OpenAI’s image generation tool. Project scripts draw the vehicles, terrain and title lettering. The game synthesizes its music and sound effects.

[第三方许可及署名 · Third-party notices and credits](THIRD_PARTY_NOTICES.txt)
