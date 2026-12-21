# LINGLING ARCADE · 街机厅 许可证与出处

本站 `/arcade/` 页面使用现成开源模拟器 **EmulatorJS**，并内置 4 款采用 GPL-3.0 / MIT 许可的开源 homebrew ROM。所有许可证原文保存在 [`licenses/`](./licenses/) 目录。

## 模拟器

- **EmulatorJS 4.2.3**（RetroArch WASM 前端，GPL-3.0）
  - 项目：https://github.com/EmulatorJS/EmulatorJS
  - 站内文件：`emulatorjs/`，来自官方稳定版 CDN `https://cdn.emulatorjs.org/stable/data/`（`loader.js`、`emulator.min.js`、`emulator.min.css`、`src/`、`compression/`、`localization/`、`cores/` 中选定的 7 套核心）
  - 许可证原文：`licenses/EmulatorJS-LICENSE.txt`
  - 内置核心：`fbneo`（街机）、`mame2003_plus`（街机）、`fceumm`（FC/NES）、`mgba`（GBA）、`gambatte`（GB/GBC）、`snes9x`（SFC）、`genesis_plus_gx`（世嘉 MD）

## 站内自带的开源 ROM

### 1. Coco Battle Royale II（NES）
- 文件：`roms/coco-battle-royale.nes`
- 作者：Rodrigo Doneilles（psywave-games）
- 来源：https://github.com/psywave-games/coco-battle-royale-2
- 发布版本：`0.4.0`，资源 `cocobattleroyale221106.nes`
- 许可证：GPL-3.0（原文：`licenses/coco.txt`）

### 2. RoboRun NES（NES）
- 文件：`roms/roborun.nes`
- 作者：Haseeb Heaven（heaven-hm）
- 来源：https://github.com/heaven-hm/roborun-nes
- 发布版本：`1.1`，资源 `RoboRun-NES_1.1.nes`
- 许可证：GPL-3.0（原文：`licenses/roborun.txt`）
- 说明：该 ROM 仅支持 PAL / Dendy 视频制式，站点在启动时自动设置 `fceumm_region=PAL`。

### 3. Google Dino Advance（GBA）
- 文件：`roms/google-dino.gba`
- 作者：Ethan Fritz（fritzem）
- 来源：https://github.com/fritzem/Google-Dino-GBA
- 发布版本：`1.0.1`，资源 `Google-Dino-Advance.gba`
- 许可证：MIT（原文：`licenses/google-dino.txt`）

### 4. Battle 4Tris / Free Retro Games（Sega Genesis / Mega Drive）
- 文件：`roms/battle-4tris.bin`
- 作者：Luis Montes（monteslu）
- 来源：https://github.com/monteslu/retro-homebrew-games
- 发布版本：`build-9`，资源 `free-retro-games.zip` 内的 `battle-4tris.bin`
- 许可证：MIT（原文：`licenses/retro-homebrew-games.txt`）

## 没有打包商业街机 ROM

拳皇、恐龙快打、三国战纪等商业街机游戏的 ROM 版权归原厂所有，本站**没有打包、也没有提供下载**。

- `/arcade/` 页面提供 **FBNeo** 与 **MAME 2003-Plus** 街机内核；
- 「载入 ROM」功能只通过浏览器 File API 读取你本机上的文件，不会上传到任何服务器，也不会保存到网站；
- 请只载入你合法拥有的 ROM，或作者明确允许再分发的 homebrew ROM。

## 页面截图

`thumbs/` 下的四张缩略图均为本地运行 EmulatorJS 后截取的实际游戏画面（Coco Battle Royale II、RoboRun NES、Google Dino Advance、Battle 4Tris）。