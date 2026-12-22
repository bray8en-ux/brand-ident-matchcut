<div align="center">

# brand-ident-matchcut

**An Agent Skill for Mercedes-style Graphic Match-Cut Brand Ident films & 4.5s Logo Stingers**  
**用于制作奔驰风视觉同构品牌标识片（Brand Ident）与 4.5 秒极简片头的 Agent Skill**

[English](#english) · [简体中文](#简体中文)

</div>

---

### Live Demos / 作品演示

| **3D Photoreal Hero Ident**<br/>实拍同构 + 写实 3D 主标 | **Zero-Shift Vector Morph**<br/>实拍同构 + 官方渐变零位移落版 | **4.5s Minimalist Stinger**<br/>4.5 秒 60fps 极简官方片头 |
| :---: | :---: | :---: |
| ![3D Hero Demo](./assets/demo-3d-hero.gif) | ![Vector Morph Demo](./assets/demo-vector-morph.gif) | ![Minimal Stinger Demo](./assets/demo-minimal-stinger.gif) |
| Centered aerial match-cuts → 0.8s breath → 3D snow & ocean `B` reveal | 4-way symmetric white outline → seamless official Gemini `✦` fill morph | No 3D modeling needed · full-scale 60fps vector bloom & light sheen |

---

<a id="english"></a>

## English

### What It Does
Turns a single letter, monogram, or brand emblem into two production-ready video assets using centered silhouette guides, Google Flow (`gflow-cli`) / Blender, and Python + FFmpeg:
- **Full Brand Ident (~25s, 1080p)**: 8 real-world scenes naturally forming your centered emblem, guided by a continuous pure-white line into either a **3D Hero Reveal** (Blender metallic or Flow photoreal 3D) or an **Official Vector/Gradient Lockup**.
- **Standalone Logo Stinger (~4.5s, 60fps)**: Clean, lightweight intro for short videos and keynotes — no heavy 3D modeling required.

### Core Problems Solved

| Common AI Video Failure | How This Skill Solves It |
| :--- | :--- |
| **"Two-layer" fake overlay** (wireframe floating over unrelated clips) | Uses one `1920×1080` white-on-black centered silhouette guide for every scene and the hero, enforcing consistent aerial/medium scale (rejecting oversized macro shots). |
| **Dizzy cuts & strobing** | Bans cut zoom-punches and exposure flashes; keeps camera framing rock-steady across hard cuts and transitions. |
| **"Frozen player" dead pause before climax** | Detects exact musical boom timestamps programmatically from PCM audio and caps the pre-boom black breath at **~0.8s** (never 3–4s). |
| **Misaligned outline-to-logo jump** | Locks ONE coordinate anchor `(cx, cy, target_h)` across all 8 clips, outline, and hero — verified with a mandatory **9-panel overlay QA sheet** before rendering. Official vector endings reuse the exact Bezier curves for **zero-pixel-shift** morphing. |
| **Detached stroke order & blue tint drift** | Pure white `(255, 255, 255)` from frame 1; anchored stroke order (spine-then-twin-loops for letters like `B`, 4-way mirror symmetry for emblems like `✦`). |
| **Forced / artificial-looking AI logos** | **T0/T1/T2 Logo Tiering**: direct silhouette for natural geometry (T0), underlying natural symmetry like 6-fold nature for complex marks (T1), and dual-ring layered reveal for intricate crests (T2). |
| **Cracked rings & invisible white strokes** | Replaces `PIL.ImageDraw.line` rings with **sub-pixel NumPy SDF arcs** + `2048px` supersampled masks, paired with cinema vignette dimming and soft drop shadows. |
| **24→30fps pulldown stutter & frozen tails** | Resamples 24fps Flow clips with `minterpolate=fps=60:mi_mode=blend`, caps every shot at `<= 3.1s`, and renders true **60fps** masters. |
| **Google Flow CLI failures & credit waste** | Built-in rules for Windows proxy env vars, single-profile sequential execution, **0-credit stills QA before video spend**, multi-account resume (`--profile`), project reuse, and `upscale --out`. |

### Quick Install
Copy this folder into your agent's skills directory:
```bash
# Global (Antigravity)
git clone https://github.com/bray8en-ux/brand-ident-matchcut.git ~/.gemini/config/skills/brand-ident-matchcut

# Or project-level
git clone https://github.com/bray8en-ux/brand-ident-matchcut.git .agents/skills/brand-ident-matchcut
```
Then simply ask your agent to make a **Brand Ident**, **visual match-cut promo**, or **4.5s Logo Stinger** around any letter or logo.

---

<a id="简体中文"></a>

## 简体中文

### 这是什么
一套让 AI Agent 端到端产出**奔驰风视觉同构品牌标识片**的工作流 Skill（结合黑底白字引导图、Google Flow / Blender 与 Python + FFmpeg），一次可交付两类成品：
- **25 秒完整品牌标识片（1080p）**：8 个同尺度现实场景在画幅正中自然同构出品牌字母/图标，纯白线条贯穿收束，结尾**既支持 3D 写实建模/雕塑落版**，也支持**官方极简矢量渐变零位移落版**。
- **4.5 秒独立短视频片头（60fps）**：不必硬做 3D 建模，直接生成与主片等尺寸的官方极简动态片头，轻巧耐看、随挂随用。

### 核心解决的问题

| 常见翻车痛点 | 本 Skill 的解法 |
| :--- | :--- |
| **“两层皮”生硬贴线**（实拍画面与图形毫无关系） | 全片共用一张 `1920×1080` 黑底居中白剪影引导图生成全部 8 镜与主标，统一航拍/中景尺度，主动剔除尺幅失衡的特写镜头。 |
| **切镜缩放头晕、闪白晃眼** | 禁用切镜缩放弹跳与曝光闪白，全片保持克制、稳重的电影级硬切与平滑过渡。 |
| **爆点前黑屏太久，像卡住了** | 用脚本直接解析音频波形锁定毫秒级重音爆点（`T_BOOM`），把爆点前的黑屏呼吸严格压缩到 **0.8 秒左右**。 |
| **线条与结尾主标错位、重影** | 全片锁定唯一中轴坐标，渲染前强制输出 **9 宫格叠加质检图**；官方矢量落版直接复用同源贝塞尔曲线，实现**零像素位移**原地填色点亮。 |
| **画线笔顺怪异、起笔悬空、线条发蓝** | 第 1 帧起全程纯白画线，按字形走自然锚定笔顺（如 `B` 先立竖脊再双弧同步，星标四向镜像同步）。 |
| **AI 硬凹复杂 Logo，一眼假** | **T0/T1/T2 选标分级**：极简几何直接同构（T0），复杂对称标改拍自然对称规律如六重对称（T1），复杂校徽走“慢外圆→慢内圆→快显内标”双环分层（T2）。 |
| **PIL 圆环出现裂缝、亮底白线隐身** | 改用 **亚像素 NumPy SDF 数学圆环** + `2048px` 超采样连续遮罩，叠加电影压暗晕影与柔和暗投影。 |
| **24→30fps 抽帧顿挫、尾帧卡死** | 强制 `minterpolate=fps=60:mi_mode=blend` 补帧，单镜严格 `≤ 3.1s`，全程真 **60fps** 输出。 |
| **Google Flow CLI 报错与白烧积分** | 内置 Windows 三代理变量、单 profile 串行防锁、**0 积分审完静帧再烧视频积分**、多账号断点续跑与 `upscale --out` 规范。 |

### 快速安装
将本仓库克隆到你的 Agent 技能目录即可生效：
```bash
# 全局安装（Antigravity）
git clone https://github.com/bray8en-ux/brand-ident-matchcut.git ~/.gemini/config/skills/brand-ident-matchcut

# 或项目级安装
git clone https://github.com/bray8en-ux/brand-ident-matchcut.git .agents/skills/brand-ident-matchcut
```
安装后直接对 Agent 说「帮我做一个 XX 字母/Logo 的品牌标识片」或「做一个 4.5 秒极简片头」即可触发。
