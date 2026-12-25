[English](README.md) | **简体中文**

# CS2 WeaponPaints

WeaponPaints 是一款用于 Counter-Strike 2 的 [CounterStrikeSharp](https://github.com/roflmuffin/CounterStrikeSharp) 插件，允许玩家使用自定义武器皮肤、匕首、手套、特工、音乐盒和胸章。

玩家的选择存储在 MySQL 中，并在玩家连接时自动加载。

本仓库还包含一个基础的 PHP Web 界面，用于选择武器皮肤和匕首。

> [!WARNING]
> 使用更改外观的插件可能与 Valve 的服务器指南冲突。
>
> 本插件要求在 CounterStrikeSharp 中将 `FollowCS2ServerGuidelines` 设置为 `false`。
>
> **使用风险自负。**

## 功能

### 武器皮肤

WeaponPaints 支持：

- 涂装（paint kit）
- 种子（seed）
- 磨损（wear）
- 名称标签
- StatTrak
- StatTrak 击杀计数器
- 最多 5 个印花槽位
- 1 个钥匙链槽位

插件从 `wp_player_skins` 数据库表中读取这些属性，并将其应用到武器上。

游戏内的 `!skins` 菜单只能选择涂装。通过游戏内菜单选择的皮肤按以下值存储：

```text
wear = 0.01
seed = 0
```

磨损和种子可以通过自带的 Web 界面修改，也可以通过兼容的数据库/Web 集成直接修改。

目前没有内置的游戏内菜单可用于编辑名称标签、印花或钥匙链。

### 其他外观物品

插件还支持：

- 匕首选择
- 手套选择
- 特工选择
- 音乐盒选择
- 胸章 / 硬币选择
- 在支持的情况下分别选择 T / CT
- 可配置的物品/菜单图片
- 可配置的菜单实现
- 可配置的命令别名
- 本地化
- 可配置的物品数据语言
- 可选的随机武器皮肤
- MySQL 持久化
- 连接时自动加载玩家数据

### StatTrak

可以使用以下命令为当前手持的自定义武器切换 StatTrak：

```text
!stattrak
```

或：

```text
!st
```

启用 StatTrak 后，使用该武器完成的击杀会增加其 StatTrak 计数。

玩家断开连接时，当前 StatTrak 状态和计数会同步回数据库。

---

# 环境要求

安装 WeaponPaints 之前，请先安装以下内容：

- [CounterStrikeSharp](https://github.com/roflmuffin/CounterStrikeSharp) **及运行时（runtime）**
- [MenuManagerCS2](https://github.com/NickFox007/MenuManagerCS2)
- [PlayerSettingsCS2](https://github.com/NickFox007/PlayerSettingsCS2)
- [AnyBaseLibCS2](https://github.com/NickFox007/AnyBaseLibCS2)
- 兼容 MySQL / MariaDB 的数据库

WeaponPaints 当前声明：

```text
Minimum CounterStrikeSharp API: 338
```

当前项目引用：

```text
CounterStrikeSharp.API 1.0.376
```

---

# 安装

## 1. 安装依赖

安装 CounterStrikeSharp 及其运行时，以及上面列出的 MenuManager 依赖项。

在安装 WeaponPaints 之前，请确保 CounterStrikeSharp 已正常工作。

## 2. 下载 WeaponPaints

下载最新发布版本：

[最新 WeaponPaints 发布版本](https://github.com/Nereziel/cs2-WeaponPaints/releases/latest)

使用：

```text
WeaponPaints.zip
```

将其直接解压到：

```text
game/csgo/
```

发布压缩包按以下目录结构生成：

```text
game/csgo/
└── addons/
    └── counterstrikesharp/
        ├── plugins/
        │   └── WeaponPaints/
        │       ├── WeaponPaints.dll
        │       ├── data/
        │       ├── lang/
        │       └── ...
        │
        └── gamedata/
            └── weaponpaints.json
```

不要只复制 `WeaponPaints.dll`。

gamedata 文件是必需的。

## 3. 启动服务器

启动一次服务器，以便 CounterStrikeSharp 创建插件配置。

配置文件位于：

```text
addons/counterstrikesharp/configs/plugins/WeaponPaints/WeaponPaints.json
```

WeaponPaints 需要有效的数据库设置。如果 `DatabaseHost`、`DatabaseName` 或 `DatabaseUser` 为空，插件会抛出配置错误。

## 4. 配置 MySQL

在以下文件中设置数据库凭据：

```text
addons/counterstrikesharp/configs/plugins/WeaponPaints/WeaponPaints.json
```

示例：

```json
{
  "ConfigVersion": 10,
  "SkinsLanguage": "en",
  "DatabaseHost": "127.0.0.1",
  "DatabasePort": 3306,
  "DatabaseUser": "weaponpaints",
  "DatabasePassword": "your-password",
  "DatabaseName": "weaponpaints",
  "CmdRefreshCooldownSeconds": 3,
  "Website": "example.com/skins",
  "Additional": {
    "KnifeEnabled": true,
    "GloveEnabled": true,
    "MusicEnabled": true,
    "AgentEnabled": true,
    "SkinEnabled": true,
    "PinsEnabled": true,
    "CommandWpEnabled": true,
    "CommandKillEnabled": true,
    "CommandKnife": [
      "knife"
    ],
    "CommandMusic": [
      "music"
    ],
    "CommandPin": [
      "pin",
      "pins",
      "coin",
      "coins"
    ],
    "CommandGlove": [
      "gloves"
    ],
    "CommandAgent": [
      "agents"
    ],
    "CommandStattrak": [
      "stattrak",
      "st"
    ],
    "CommandSkin": [
      "ws"
    ],
    "CommandSkinSelection": [
      "skins"
    ],
    "CommandRefresh": [
      "wp"
    ],
    "CommandKill": [
      "kill"
    ],
    "GiveRandomKnife": false,
    "GiveRandomSkin": false,
    "ShowSkinImage": true
  },
  "MenuType": "selectable"
}
```

> [!NOTE]
> `GiveRandomKnife` 仍存在于当前配置模型中，但当前的 `main` 实现并未使用该选项。

## 5. 禁用 CounterStrikeSharp 服务器指南保护

编辑：

```text
addons/counterstrikesharp/configs/core.json
```

设置：

```json
"FollowCS2ServerGuidelines": false
```

更改此选项后，重启服务器。

---

# 配置

## 通用

| 设置 | 默认值 | 说明 |
|---|---:|---|
| `ConfigVersion` | `10` | 当前 WeaponPaints 配置版本。 |
| `SkinsLanguage` | `"en"` | 加载物品 JSON 文件时使用的语言后缀。 |
| `DatabaseHost` | `""` | MySQL 主机地址。 |
| `DatabasePort` | `3306` | MySQL 端口。 |
| `DatabaseUser` | `""` | MySQL 用户名。 |
| `DatabasePassword` | `""` | MySQL 密码。 |
| `DatabaseName` | `""` | MySQL 数据库名称。 |
| `CmdRefreshCooldownSeconds` | `3` | 刷新命令和外观菜单命令共用的冷却时间。 |
| `Website` | `"example.com/skins"` | `!ws` 命令显示的网站。 |
| `MenuType` | `"selectable"` | 要使用的 MenuManager 菜单实现。 |

## 功能设置

| 设置 | 默认值 | 说明 |
|---|---:|---|
| `KnifeEnabled` | `true` | 启用匕首支持及匕首菜单。 |
| `GloveEnabled` | `true` | 启用手套支持及手套菜单。 |
| `MusicEnabled` | `true` | 启用音乐盒及音乐盒菜单。 |
| `AgentEnabled` | `true` | 启用自定义特工及特工菜单。 |
| `SkinEnabled` | `true` | 启用武器皮肤处理及皮肤菜单。 |
| `PinsEnabled` | `true` | 启用胸章 / 硬币及胸章菜单。 |
| `CommandWpEnabled` | `true` | 启用玩家刷新命令及服务器端 `wp_refresh` 处理。 |
| `CommandKillEnabled` | `true` | 注册已配置的自杀命令。 |
| `GiveRandomSkin` | `false` | 当武器没有已选的自定义涂装时，应用随机涂装。 |
| `GiveRandomKnife` | `false` | 存在于当前配置模型中，但当前实现未使用。 |
| `ShowSkinImage` | `true` | 使用居中 HTML 显示所选物品的图片约 2 秒。 |

## 命令别名

命令设置是数组。

这意味着可以为同一功能分配多个别名。

示例：

```json
"CommandKnife": [
  "knife",
  "knives",
  "nuz"
]
```

CounterStrikeSharp 将它们注册为：

```text
css_knife
css_knives
css_nuz
```

玩家通常可以在聊天中以如下方式使用：

```text
!knife
!knives
!nuz
```

---

# 菜单类型

当前实现支持：

| 取值 | MenuManager 类型 |
|---|---|
| `selectable` | 默认可选菜单 |
| `dynamic` | 按钮菜单 |
| `center` | 居中菜单 |
| `chat` | 聊天菜单 |
| `console` | 控制台菜单 |

示例：

```json
"MenuType": "center"
```

如果指定了未知值，WeaponPaints 会回退到常规的 MenuManager 菜单。

---

# 玩家命令

默认命令别名：

| 命令 | 功能 |
|---|---|
| `!skins` | 打开武器皮肤选择菜单。 |
| `!knife` | 打开匕首选择菜单。 |
| `!gloves` | 打开手套选择菜单。 |
| `!agents` | 打开特工选择菜单。 |
| `!music` | 打开音乐盒选择菜单。 |
| `!pin` | 打开胸章 / 硬币选择菜单。 |
| `!pins` | 胸章菜单的别名。 |
| `!coin` | 胸章菜单的别名。 |
| `!coins` | 胸章菜单的别名。 |
| `!stattrak` | 切换当前手持自定义武器的 StatTrak。 |
| `!st` | `!stattrak` 的别名。 |
| `!wp` | 从数据库重新加载玩家数据并刷新外观物品。 |
| `!ws` | 输出已配置的 WeaponPaints 信息，包括已配置的网站。 |
| `!kill` | 杀死玩家当前角色。 |

可在 `WeaponPaints.json` 中更改这些别名。

## 命令冷却

`CmdRefreshCooldownSeconds` 适用于：

- `!wp`
- 匕首菜单
- 皮肤菜单
- 手套菜单
- 特工菜单
- 音乐盒菜单
- 胸章菜单

默认值为：

```json
"CmdRefreshCooldownSeconds": 3
```

`!ws`、`!stattrak` 和 `!kill` 不使用此菜单/刷新冷却。

在适用的回合结束到下一回合开始期间，当 `_gBCommandsAllowed` 被禁用时，修改或刷新外观的命令也会被阻止。

---

# 服务器控制台命令

WeaponPaints 注册：

```text
wp_refresh <steamid64|all>
```

此命令仅限服务器控制台使用。

从玩家上下文调用会被忽略。

刷新所有已连接的非机器人玩家：

```text
wp_refresh all
```

刷新指定的已连接玩家：

```text
wp_refresh 76561198012345678
```

该命令重新加载玩家的数据库数据并重新应用：

- 武器皮肤
- 手套
- 特工
- 音乐盒
- 胸章

---

# 数据库

WeaponPaints 会自动创建其数据库表。

运行插件前无需手动导入数据库架构。

将创建以下表：

```text
wp_player_skins
wp_player_knife
wp_player_gloves
wp_player_agents
wp_player_music
wp_player_pins
```

## `wp_player_skins`

存储武器外观信息。

当前包含的列：

```text
steamid
weapon_team
weapon_defindex
weapon_paint_id
weapon_wear
weapon_seed
weapon_nametag
weapon_stattrak
weapon_stattrak_count
weapon_sticker_0
weapon_sticker_1
weapon_sticker_2
weapon_sticker_3
weapon_sticker_4
weapon_keychain
```

唯一键为：

```text
steamid + weapon_team + weapon_defindex
```

### 印花格式

每个印花的存储格式为：

```text
id;schema;x;y;wear;scale;rotation
```

WeaponPaints 当前支持五个印花列：

```text
weapon_sticker_0
weapon_sticker_1
weapon_sticker_2
weapon_sticker_3
weapon_sticker_4
```

### 钥匙链格式

钥匙链的存储格式为：

```text
id;x;y;z;seed
```

## `wp_player_knife`

存储：

```text
steamid
weapon_team
knife
```

唯一键：

```text
steamid + weapon_team
```

## `wp_player_gloves`

存储：

```text
steamid
weapon_team
weapon_defindex
```

唯一键：

```text
steamid + weapon_team
```

手套涂装信息通过加载到 WeaponPaints 中的武器涂装数据处理。

## `wp_player_agents`

存储：

```text
steamid
agent_ct
agent_t
```

唯一键：

```text
steamid
```

## `wp_player_music`

存储：

```text
steamid
weapon_team
music_id
```

唯一键：

```text
steamid + weapon_team
```

## `wp_player_pins`

存储：

```text
steamid
weapon_team
id
```

唯一键：

```text
steamid + weapon_team
```

---

# 玩家数据加载

当玩家完成连接时，WeaponPaints 会从 MySQL 加载已启用的外观数据。

取决于配置，其中包括：

```text
Knife
Gloves
Agents
Music
Weapon paints
Pins
```

玩家连接期间，这些数据会保留在内存中。

重生时，WeaponPaints 会重新应用玩家的：

```text
Music kit
Agent
Gloves
Pin
```

当相关武器实体被创建/给予时，应用武器皮肤。

---

# 皮肤数据

WeaponPaints 从插件 `data` 目录下的 JSON 文件中加载外观定义。

文件通过以下配置选择：

```json
"SkinsLanguage": "en"
```

对于英语，这对应：

```text
data/skins_en.json
data/gloves_en.json
data/agents_en.json
data/music_en.json
data/collectibles_en.json
```

更改 `SkinsLanguage` 会改变 WeaponPaints 尝试加载的后缀。

例如：

```json
"SkinsLanguage": "de"
```

会使 WeaponPaints 查找：

```text
skins_de.json
gloves_de.json
agents_de.json
music_de.json
collectibles_de.json
```

对应的文件必须存在。

---

# 本地化

插件消息使用 CounterStrikeSharp 本地化。

语言文件存放在：

```text
lang/
```

可通过 Pull Request 贡献翻译。

---

# 物品图片

当：

```json
"ShowSkinImage": true
```

选择后，WeaponPaints 会获取物品 JSON 条目中存储的图片 URL，并使用 CounterStrikeSharp 居中 HTML 临时显示该图片。

当前用于以下选择：

```text
Skins
Gloves
Agents
Music kits
Pins
```

临时图片会在大约 2 秒后移除。

---

# 随机皮肤

当：

```json
"GiveRandomSkin": true
```

且玩家没有为该武器选择自定义涂装时，WeaponPaints 会为该武器定义选择一个可用的随机涂装。

随机皮肤按以下方式应用：

```text
seed = 0
wear = 0.01
```

`GiveRandomKnife` 存在于当前配置类中，但目前未被插件实现引用。

---

# StatTrak

默认别名为：

```text
!stattrak
!st
```

该命令作用于当前手持的武器。

仅当 WeaponPaints 已为该武器保存自定义涂装条目时才会生效。

启用后：

- 物品会获得 StatTrak 物品品质
- 应用当前的 StatTrak 计数
- 使用该武器击杀会递增计数

StatTrak 信息存储在：

```text
weapon_stattrak
weapon_stattrak_count
```

玩家断开连接时，WeaponPaints 会将当前 StatTrak 值同步到 MySQL。

---

# Web 界面

仓库在以下目录中包含一个基础的 PHP Web 界面：

```text
website/
```

发布工作流会将其单独发布为：

```text
WeaponPaints-Website.zip
```

## 环境要求

现有自带的 Web 界面需要一个支持 PHP 的 Web 服务器，并具备：

```text
PHP >= 7.4
curl
pdo_mysql
```

原项目文档指出已在 PHP `8.2.3` 和 nginx 环境下测试。

## 安装

下载：

```text
WeaponPaints-Website.zip
```

从发布页面下载并解压到你的网站根目录。

配置：

```text
class/config.php
```

当前的配置变量为：

```php
define('SKIN_LANGUAGE', 'skins_en');

define('DB_HOST', 'localhost');
define('DB_PORT', '3306');
define('DB_NAME', '');
define('DB_USER', '');
define('DB_PASS', '');

define('WEB_STYLE_DARK', true);

define('STEAM_API_KEY', '');
define('STEAM_DOMAIN_NAME', '');
define('STEAM_LOGOUT_PAGE', '');
define('STEAM_LOGIN_PAGE', '');
```

从以下地址获取 Steam Web API 密钥：

https://steamcommunity.com/dev/apikey

网站必须使用与 CS2 插件相同的数据库。

> [!IMPORTANT]
> Web 界面不会创建 WeaponPaints 的表。
>
> 请先运行并配置 CS2 插件，使数据库架构存在。

## 当前 Web 功能

自带的网站当前实现了：

- Steam 登录/登出
- 匕首选择
- 武器皮肤选择
- 武器皮肤预览图片
- 磨损配置
- 种子配置
- 可选暗色主题

匕首选择会同时写入 T 和 CT。

通过网站选择新的武器皮肤时，也会同时写入 T 和 CT。

自带的网站目前不提供用于手套、特工、音乐盒、胸章、印花、钥匙链或名称标签的相同选择界面。

---

# 从源码构建

当前项目目标框架为：

```text
net10.0
```

安装 .NET 10 SDK 并克隆仓库：

```bash
git clone https://github.com/Nereziel/cs2-WeaponPaints.git
cd cs2-WeaponPaints
```

还原包：

```bash
dotnet restore
```

构建：

```bash
dotnet build WeaponPaints.csproj -c Release
```

当前 NuGet 依赖为：

```text
CounterStrikeSharp.API 1.0.376
Dapper 2.1.72
MySqlConnector 2.5.0
Newtonsoft.Json 13.0.5-beta1
```

项目还引用：

```text
3rd_party/MenuManagerApi.dll
```

> [!NOTE]
> 当前的 `.csproj` 目标为 `.NET 10`，而仓库当前的 GitHub Actions 工作流仍显式请求 `.NET 8.0.x`。
>
> 进行手动构建时，请遵循 `WeaponPaints.csproj` 声明的目标框架。

---

# 更新

下载最新的：

```text
WeaponPaints.zip
```

来源：

https://github.com/Nereziel/cs2-WeaponPaints/releases/latest

再次将其解压到：

```text
game/csgo/
```

发布包同时包含：

```text
addons/counterstrikesharp/plugins/WeaponPaints/
```

以及：

```text
addons/counterstrikesharp/gamedata/weaponpaints.json
```

请同时更新插件和 gamedata。

玩家持久化的外观数据存储在 MySQL 中。

仍建议在更新前备份：

```text
WeaponPaints.json
```

以及你的数据库。

---

# 故障排查

## 插件在配置期间失败

WeaponPaints 需要以下字段：

```json
"DatabaseHost": "...",
"DatabaseUser": "...",
"DatabaseName": "..."
```

如果其中任一字段为空，初始化会因数据库配置错误而失败。

同时请核对 MySQL 服务器的 `DatabasePassword` 和 `DatabasePort`。

## 缺少 gamedata

WeaponPaints 需要：

```text
addons/counterstrikesharp/gamedata/weaponpaints.json
```

如果该文件不存在，插件将拒绝初始化。

将完整的发布 ZIP 解压到：

```text
game/csgo/
```

而不是只复制 DLL。

## 数据库表不存在

WeaponPaints 会自动创建这些表。

如果它们缺失，请检查：

```text
WeaponPaints loaded successfully
Database credentials are correct
The database user can create tables
```

## 皮肤没有变化

检查：

```text
addons/counterstrikesharp/configs/core.json
```

包含：

```json
"FollowCS2ServerGuidelines": false
```

然后重启服务器。

## 菜单无法工作

确认所有菜单依赖均已安装：

```text
MenuManagerCS2
PlayerSettingsCS2
AnyBaseLibCS2
```

WeaponPaints 在 `OnAllPluginsLoaded` 期间获取 MenuManager API。如果无法加载所需的菜单插件，WeaponPaints 会记录：

```text
Error while loading required plugins
```

并且插件初始化失败。

## 菜单类型不生效

尝试默认值：

```json
"MenuType": "selectable"
```

支持的取值有：

```text
selectable
dynamic
center
chat
console
```

## `!wp` 没有反应

刷新命令需要：

```json
"CommandWpEnabled": true
```

以及：

```json
"SkinEnabled": true
```

在回合结束时外观命令被禁用期间，该命令也不可用。

## 命令处于冷却中

默认冷却时间为：

```json
"CmdRefreshCooldownSeconds": 3
```

如有需要，请在 `WeaponPaints.json` 中修改。

---

# 版本

当前源码版本：

```text
3.5.1
```

WeaponPaints 在运行时检查仓库中的 `VERSION` 文件，并记录已安装插件是最新、已过时，还是可能是开发版本。

## 本地用户体验改动（3.5.x）

- `!wp status` 显示当前的匕首、手套、特工、音乐盒、胸章和皮肤数量。
- 菜单后端缺失 → 命令会回复明确的提示信息，而不是毫无反应。
- 皮肤子菜单可返回武器列表。
- 菜单冷却和 `!wp` 冷却相互独立；刷新时会显示剩余秒数。
- 中文文案：特工（agents）、胸章（pins）、已刷新（refresh done）。
- 由于 CSS 目前会回退到 `en`，中文文案放在 `lang/en.json` 中。

## 本地稳定性改动（3.4.x）

- 刷新皮肤不再杀死并重新给予武器。枪支和匕首会原地重新应用皮肤。这消除了 CS2 1.41.9.x 上“匕首变成无法拾取的世界道具”和“执行 `!wp` 后枪支消失”的故障模式。
- 缺失或格式错误的 `data/*.json` 文件会被记录到日志，并回退为空列表，而不是卸载整个插件。
- 数据库加载在写入缓存条目之前，会校验该槽位仍属于同一个 SteamID。
- `!wp` 现在会等待数据库加载完成，然后在下一个世界更新时应用结果。
- 机器人和 HLTV 会在唯一的武器皮肤汇聚点被拒绝，而不仅仅是在部分调用点。
- 版本检查设有 5 秒超时，且不再将网络失败记录为错误。

---

# 社区

Discord：

https://discord.gg/d9CvaYPSFe

GitHub Issues：

https://github.com/Nereziel/cs2-WeaponPaints/issues

GitHub Discussions：

https://github.com/Nereziel/cs2-WeaponPaints/discussions

---

# 支持开发

请考虑支持本项目，而不是从不明来源购买非官方副本。

Ko-fi：

https://ko-fi.com/E1E2G0P2O

Steam 交易报价：

https://steamcommunity.com/tradeoffer/new/?partner=41515647&token=gW2W-nXE

---

# 预览

![WeaponPaints 预览](https://github.com/Nereziel/cs2-WeaponPaints/blob/main/website/preview.png?raw=true)

---

# 免责声明

WeaponPaints 与 Valve Corporation 无关联，也未获其认可。

使用服务器端外观修改插件可能违反 Valve 服务器政策，并可能带来账号、令牌或服务器相关风险。

Valve 服务器指南：

https://blog.counter-strike.net/index.php/server_guidelines/

**使用 WeaponPaints 的风险由你自己承担。**

---

# 许可证

WeaponPaints 采用 [GNU General Public License v3.0](LICENSE) 许可。
