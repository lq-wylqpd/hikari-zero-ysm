# 光 (Zero) / Hikari (Zero) — Yes Steve Model 3.0

<p align="center">
  <img src="./icon.png" alt="Hikari (Zero) YSM 3.0 Model" width="220" />
</p>

> **⚠ 使用前置与强烈推荐联动 / Prerequisites (READ FIRST)**
> 1. **必需前置（Required）**：**Yes Steve Model (YSM) `3.0-snap2`**（Minecraft `1.20.1` Forge / NeoForge 1.20.1）—— **不支持 YSM 2.6**。
> 2. **强烈推荐联动（Strongly Recommended）**：**[`ysm-mesh-deform`](https://github.com/lq-wylqpd/ysm-mesh-deform)** —— 安装时请将 **`hikari_zero/` 解压为文件夹**放入 `ysm/model/` 目录，模组将自动加载内置的 `deform.json`，启用实时动态裙摆网格细分与防穿模垂坠效果！
> 3. **可选联动（Optional）**：**[`圣光与碎片 (Holy Light & Shards)`](https://github.com/lq-wylqpd/holy-light-and-shards)**（`modId: focus`，兼容 Electroblob's Wizardry Redux）—— 启用完整的裸手施法动作与圣光降临睁眼蓄力/释放演出（未安装该模组时零依赖、无报错）。

---

## 中文说明

### 模型简介
以音游 ***Arcaea***（lowiro）角色 **光 (Zero) / Hikari (Zero)** 为原型制作的 **YSM 3.0** 玩家模型。包含花嫁头纱与长发动态物理、专属结晶玻璃剑与轻快连招、立绘坐姿以及精简实用的动作轮盘。

- **作者**：`LQ丶`（`lq.wylqpd`）
- **版权与协议**：免费、非商用 ***Arcaea*** 二次创作作品，采用 **[CC-BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)** 许可协议发布。角色「光 (Zero)」原作版权归 **lowiro** 所有，禁止任何形式的商业用途或倒卖。

### 安装方法
1. 确保已安装 **Minecraft 1.20.1**（Forge 47+ / NeoForge 1.20.1）及 **Yes Steve Model `3.0-snap2`**。
2. **推荐方式（搭配 `ysm-mesh-deform` 动态裙摆，强烈推荐）**：
   - 将 `ysm-mesh-deform-0.1.0.jar` 放入游戏 `mods/` 目录；
   - 将本包内的 **`hikari_zero/` 整个文件夹**（内含 `ysm.json` 与 `deform.json`）放入 `.minecraft/ysm/model/` 目录（路径示例：`.minecraft/ysm/model/hikari_zero/ysm.json`）；
   - 进入游戏按 `Alt + Y` 即可在模型选择页面看到以 **立绘坐姿** 展示的 **光 (Zero)**，且裙摆实时柔顺垂坠。
3. **快速单装方式（仅安装 YSM 3.0）**：
   - 可直接将 **`hikari_zero.zip`** 拖入 `.minecraft/ysm/model/` 目录（压缩包根目录即为 `ysm.json`）。若后续加装 `ysm-mesh-deform`，建议改为解压后的 `hikari_zero/` 文件夹以自动启用 `deform.json`。

### 模型选择页与精简轮盘
- **模型选择界面预览**：默认展示 **`立绘坐姿`**（通过 YSM 3.0 `preview_animation: "gui"` 驱动）。
- **动作轮盘（仅保留 2 项，无测试冗余项）**：
  1. **`立绘坐姿`**（`portrait_pose`）：还原立绘端坐姿态，适合截图与展示。
  2. **`光 · 外观`**（`hikari_wardrobe`）：包含 **3 个外观开关**：
     - `隐藏袜子`：隐藏双腿白袜
     - `隐藏头纱`：隐藏花嫁头纱与花饰
     - `还原剑`：隐藏专属结晶玻璃剑，恢复原版/模组剑模型显示

### 完整特性一览
- **360° 精雕建模与贴图**：89 根主骨骼、1024×1024 高清贴图（全逐面 UV）、内置 `deform.json` 裙摆形变配置、独立第一人称手臂与衣袖模型。
- **动态物理与生活动作**：自然眨眼、长发与花嫁头纱动态物理、完整移动/跳跃/潜行/游泳/鞘翅/攀爬/骑乘/乘船、平和睡眠与受击动作。
- **专属结晶玻璃剑**：纤细优雅的抽剑/待机/行走/疾跑持握姿态，搭配 6 段轻快无中二后摇连招与跳劈，自动屏蔽原版默认挥剑动作。
- **武器与物品动作**：专属三叉戟持握/突刺/蓄力/投掷与激流动作，克制优雅的通用主副手物品及盾牌格挡姿态。
- **可选模组联动**：内置 **`圣光与碎片 (Holy Light & Shards)`** 裸手施法动作（圣光降临蓄力/释放全程保持睁眼），并附带 `TAC`、`ParCool`、`拔刀剑 (SlashBlade)` 头部兼容动画。

---

## English Overview

### Overview & Fan-Work License
A free, non-commercial **Yes Steve Model (YSM) 3.0** player model of **Hikari (Zero)** from ***Arcaea*** (original character © lowiro), created by **LQ丶 (`lq.wylqpd`)** and released under **[CC-BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)**.

### Prerequisites & Installation
1. **Required**: Minecraft `1.20.1` (Forge 47+ / NeoForge 1.20.1) + **Yes Steve Model `3.0-snap2`** (**NOT** compatible with YSM 2.6).
2. **Strongly Recommended Companion — `ysm-mesh-deform`**:
   - Install `ysm-mesh-deform-0.1.0.jar` into `mods/`.
   - Copy the extracted **`hikari_zero/` folder** into `.minecraft/ysm/model/` (so `.minecraft/ysm/model/hikari_zero/deform.json` is automatically discovered and enables real-time dynamic skirt mesh deformation).
3. **Standalone Drop-In (YSM 3.0 only)**:
   - You may drop **`hikari_zero.zip`** directly into `.minecraft/ysm/model/` (`ysm.json` is at the archive root). Extract as a folder whenever pairing with `ysm-mesh-deform`.
4. **Optional Companion — *Holy Light & Shards* (`modId: focus`)**:
   - Enables full bare-hand spellcasting animations (including open-eye Holy Light charging and release). Safely degrades to a no-op with zero errors when not installed.

### Model Selection GUI & Action Wheel
- **Model Selection Screen**: Displays Hikari in her **`立绘坐姿` (Portrait Seated Pose)** via `preview_animation: "gui"`.
- **Clean Action Wheel (2 entries only)**:
  1. **`立绘坐姿` (`portrait_pose`)** — Portrait seated pose.
  2. **`光 · 外观` (`hikari_wardrobe`)** — **3 toggles**:
     - `隐藏袜子` — Hide stockings
     - `隐藏头纱` — Hide bridal veil
     - `还原剑` — Hide custom Memory Crystal Glass Sword and show vanilla/modded sword

### Highlights
- Bridal dress with flowing veil & long-hair physics (`1024×1024` texture, per-face UV, `deform.json` skirt support).
- Custom Memory Crystal Glass Sword with slender idle/walk/sprint carry poses and crisp 6-hit + jump-strike fencing combos (no theatrical post-swing lock).
- Custom Trident + Riptide, peaceful sleep, restrained item & shield holds, optional bare-hand spellcasting (`focus`), plus `TAC` / `ParCool` / `SlashBlade` compatibility animations.

---

## 免责声明与维护说明 / Disclaimer & Maintenance

- **免责声明**：本作品按「现状（AS IS）」免费开源提供，安装或更新前请务必备份游戏存档；作者不对因版本冲突、模组组合或使用本作品造成的任何存档损坏或其他损失承担责任。
- **维护说明**：本项目为个人兴趣作品，**随缘维护**，不保证回复或修复所有 Issue，也不承诺跟进后续 Minecraft / YSM 版本更新；欢迎在遵守 CC-BY-NC-SA 4.0 许可协议的前提下自行修改或二次创作（非商用）。

*Disclaimer & Maintenance: Provided "AS IS" under CC-BY-NC-SA 4.0 — please back up your worlds before installing. This is a casual personal hobby project maintained on a best-effort basis with no guarantee of ongoing updates or future version ports; non-commercial forks and adaptations are welcome under the license.*
