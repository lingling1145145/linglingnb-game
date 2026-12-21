# /roms/ 目录说明（站点部署者）

本站不内置任何 ROM。这个目录用于放置**你方有权分发**的街机 ROM 压缩包，并通过 `manifest.json` 登记；登记后首页会自动出现“站内游戏库”卡片，点击即可直接用 FBNeo / MAME 2003-Plus 启动。

## 添加步骤

1. 把 `.zip` 街机 ROM 放进本目录，保持原文件名，例如 `kof98.zip`；不要放 `.7z`。
2. 如游戏需要 BIOS（例如 Neo Geo 的 `neogeo.zip`），也把 BIOS 的 `.zip` 放进本目录。
3. 编辑同目录的 `manifest.json`，每款游戏写一条记录：

```json
{
  "games": [
    {
      "id": "kof98",
      "title": "拳皇98",
      "file": "kof98.zip",
      "core": "arcade",
      "bios": "neogeo.zip",
      "category": "格斗",
      "players": "1-2 人",
      "desc": "对应 FBNeo ROM 集"
    }
  ]
}
```

字段说明：

- `title`：首页卡片显示的名称（必填）
- `file`：本目录里的 `.zip` 文件名（必填，只写文件名，不要写路径）
- `core`：`arcade`（FBNeo，默认）或 `mame`（MAME 2003-Plus）
- `bios`：可选，本目录里对应的 BIOS `.zip` 文件名
- `category` / `players` / `desc`：可选，只用于卡片展示
- `id`：可选，英文/数字/短横线，卡片选中状态用

## 注意

- 页面只接受本目录内的 `.zip` 文件名；不要写 `..`、斜杠或外部链接。
- 请只上架你方拥有版权或已获正式授权的 ROM。第三方打包合集可能包含侵权内容，请自行确认来源。
- 本目录不放 ROM 时，`manifest.json` 保持 `{ "games": [] }`，首页会自动隐藏“站内游戏库”，仅保留本地 ROM 选择与拖拽入口。