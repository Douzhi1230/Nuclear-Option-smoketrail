# Smoke Trail / 彩烟尾迹

A lightweight BepInEx plugin that draws coloured smoke trails from an aircraft's wing tips, with an optional multiplayer state sync.

一个轻量的 BepInEx 插件：从战机翼尖拉出彩色烟迹，可选联机状态同步。

=========1000% coded by DeepseekV4.1F=========
=========1000% coded by DeepseekV4.1F=========
=========1000% coded by DeepseekV4.1F=========
---

## Features / 功能

- Two emitters placed at the wing tips of the local aircraft.  
  在本地战机的两个翼尖各放一个发射器。
- Toggle with a key (`K` by default); works in flight, no restart.  
  按键开关（默认 `K`），飞行中可用，无需重启。
- Five colour presets (`Red`, `Blue`, `White`, `Yellow`, `Green`) cycled with `L`, or any custom `#RRGGBB`.  
  五个颜色预设（红/蓝/白/黄/绿）用 `L` 循环，也可自定义 `#RRGGBB`。
- Wing-tip position is measured from the airframe mesh, with `Tip Inset` / `Tip Height` fine-tuning.  
  翼尖位置由机体网格测量，可用 `Tip Inset` / `Tip Height` 微调。
- Optional multiplayer sync: other players running the same version see your trail state.  
  可选联机同步：同版本的其它玩家能看到你的尾迹状态。
- Starts disabled by default; press the toggle key to begin.  
  默认不冒烟，按开关开始。

## Requirements / 依赖

- Nuclear Option 0.34.6  
  Nuclear Option 0.34.6
- BepInEx 5.x (Harmony is bundled with BepInEx)  
  BepInEx 5.x（Harmony 随 BepInEx 提供）

No other mods are required.  
不需要其它模组。

## Installation / 安装

1. Install BepInEx 5.x into the game folder.  
   把 BepInEx 5.x 装进游戏目录。
2. Copy `SmokeTrail.dll` into `BepInEx/plugins/`.  
   把 `SmokeTrail.dll` 复制到 `BepInEx/plugins/`。
3. Start the game, spawn any aircraft, press `K`.  
   启动游戏、出生任意战机，按 `K`。

Remove any older copy of this plugin (same GUID) before upgrading.  
升级前删掉同 GUID 的旧版本。

## Controls / 按键

| Key | Action |
|---|---|
| `K` | Toggle the trail on / off（开关尾迹） |
| `L` | Cycle colour presets（循环颜色预设） |

Both keys are configurable.  
两个键都可在配置里改。

## Configuration / 配置

Config file: `BepInEx/config/com.dsh.smoketrail.cfg`. Most values apply live in F1.  
配置文件：`BepInEx/config/com.dsh.smoketrail.cfg`，多数项可在 F1 面板实时修改。

### General

| Key | Default | Meaning |
|---|---|---|
| `Enabled` | `true` | Master switch (needs a restart) / 总开关（需重启） |
| `Start Enabled` | `false` | Start emitting immediately on spawn / 出生即冒烟 |
| `Toggle Key` | `K` | Trail on/off key / 开关按键 |
| `Cycle Preset Key` | `L` | Preset cycle key / 循环预设按键 |
| `Preset` | `White` | Active preset: `Red`, `Blue`, `White`, `Yellow`, `Green`, `Custom` / 当前预设 |
| `Colour` | `#E9F3FF` | Custom colour when `Preset = Custom` / 自定义颜色 |
| `Emission Rate` | `70` | Particles per second per wing tip / 每翼尖每秒粒子数 |
| `Particle Size` | `3.0` | Base particle size in metres / 基础粒子大小（米） |
| `Particle Lifetime` | `4.5` | Seconds a puff lives / 粒子存活秒数 |
| `Wing Tip Fraction` | `0.92` | 0..1, how far out toward the tips / 翼尖位置比例 |
| `Tip Inset (m)` | `0` | Pull the emitters inboard / 向内收多少米 |
| `Tip Height (m)` | `0` | Raise/lower the emitters / 上下微调 |
| `Verbose` | `true` | Log attach events / 详细日志 |

### Network

| Key | Default | Meaning |
|---|---|---|
| `Sync Trails` | `true` | Broadcast your trail state in multiplayer / 联机广播尾迹状态 |
| `Send Interval (s)` | `2` | Broadcast period / 广播间隔 |

## How it works / 原理

1. On spawn, the plugin finds the local aircraft and measures its wing tips from the renderer bounds (rotation-invariant, excluding stores and other units).  
   出生时找到本地战机，用渲染器包围盒（旋转无关、排除挂载与其它单位）算出翼尖。
2. Two `ParticleSystem` emitters are parented under the aircraft with `simulationSpace = World`, so the trail stays where it was emitted.  
   在机体下挂两个 `ParticleSystem`，模拟空间为 `World`，烟留在原地。
3. Toggling only enables/disables emission; existing puffs fade naturally instead of being cleared.  
   开关只改发射开关，已有粒子自然淡出，不会瞬间清空。
4. Colour is baked into the particle's `startColor` when it spawns, so changing colour does not repaint old smoke.  
   颜色在粒子出生时写入 `startColor`，换色不会把旧烟一起染色。
5. Multiplayer: the plugin broadcasts a small `NetId + flags + RGB` message every 2 s through Mirage; receivers build a local trail for that aircraft.  
   联机：每 2 秒通过 Mirage 广播 `NetId + 开关 + 颜色`，接收端为对应飞机本地建尾迹。

## Multiplayer notes / 联机说明

- Every player must install the same plugin version; mixed versions are silently ignored (no error).  
  所有玩家需装同版本；版本不一致时静默不生效（不报错）。
- The sync carries only on/off and colour. Wing-tip geometry is measured locally on each client.  
  同步只带开关和颜色，翼尖几何由各客户端本地测量。
- If the network layer fails to initialise, the plugin falls back to local-only trails.  
  网络层初始化失败时自动退回纯本地尾迹。

## Performance / 性能

Particles per second ≈ `Emission Rate × 2`. Keep `Emission Rate × Particle Lifetime × 2` under about `4000` for smooth frames on large formations.  
每秒粒子数约为 `Emission Rate × 2`；编队大时建议让 `Emission Rate × Particle Lifetime × 2` 保持在 `4000` 以内。

## Build / 编译

```bat
set CSC=C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe
set MANAGED=E:\SteamLibrary\steamapps\common\Nuclear Option\NuclearOption_Data\Managed
set CORE=E:\SteamLibrary\steamapps\common\Nuclear Option\BepInEx\core

%CSC% -nologo -target:library -platform:anycpu -out:SmokeTrail.dll src\SmokeTrail.cs src\SmokeNet.cs ^
  -r:"%MANAGED%\netstandard.dll" -r:"%CORE%\BepInEx.dll" -r:"%CORE%\0Harmony.dll" ^
  -r:"%MANAGED%\Assembly-CSharp.dll" -r:"%MANAGED%\Mirage.dll" -r:"%MANAGED%\Mirage.SocketLayer.dll" ^
  -r:"%MANAGED%\UnityEngine.dll" -r:"%MANAGED%\UnityEngine.CoreModule.dll" ^
  -r:"%MANAGED%\UnityEngine.ParticleSystemModule.dll" ^
  -r:"%MANAGED%\UnityEngine.InputLegacyModule.dll"
```

`Mirage.SocketLayer.dll` is required, otherwise the build fails with `CS0012 INotifyCallBack`.  
必须引用 `Mirage.SocketLayer.dll`，否则会报 `CS0012 INotifyCallBack`。

## Known limitations / 已知限制

- Trails are purely visual and client-side; they are not part of the game's network simulation.  
  尾迹只是视觉表现、跑在客户端，不参与游戏网络模拟。
- Other players only see your trail if they run the same version with `Sync Trails` enabled.  
  别的玩家只有装了同版本且开启 `Sync Trails` 才看得到。
- Wing-tip measurement assumes a roughly symmetric airframe with the wings near the middle; heavily asymmetric or very unusual shapes may need `Tip Inset` / `Tip Height`.  
  翼尖测量假设机体大致对称、机翼在机身中部；极端不对称的机型需要手动调 `Tip Inset` / `Tip Height`。

## Credits / 致谢

- Particle look inspired by real wing-tip vortex smoke used in display teams.  
  粒子观感参考真实表演队的翼尖涡流拉烟。
- No third-party mod files, models, textures or audio are bundled.  
  不打包任何第三方模组文件、模型、贴图或音频。

## Disclosure / 声明

The code in this repository was written entirely by an AI agent, with only minimal human intervention and testing.  
本仓库代码全程由 AI 编写，人工仅做最低限度的干预与测试。

## License / 许可证

MIT — see `LICENSE`. The license covers this plugin's source code only.  
MIT，见 `LICENSE`。许可证只覆盖本插件源码。
