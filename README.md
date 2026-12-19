# brand-ident-matchcut

An Agent Skill for producing Mercedes-style **Graphic Match-Cut Brand Ident** films (~25s full ident + ~4.5s standalone Logo Stinger/Intro) using centered white-on-black silhouette guides, Google Flow (`gflow-cli`) or Blender 3D hero reveals, beat-synced music, and Python/FFmpeg assembly.

一套用于制作奔驰风格 **视觉同构品牌标识片（Brand Ident）** 与 **4.5 秒短视频片头（Logo Stinger）** 的 Agent Skill，覆盖创意锁定、黑底白剪影引导图、Google Flow / Blender 3D 主标生成、音乐爆点毫秒检测、防头晕稳重剪辑以及逐帧 QA 复核。

---

## What It Solves / 核心解决的问题

- **True Graphic Match-Cut (真同构，不贴“两层皮”)**：用统一的 `1920×1080` 黑底居中白字引导图生成 8 镜同尺度航拍/建筑实景素材与 3D 主标雕塑，杜绝硬叠线框。
- **Anti-Dizzy Cinema Pacing (防头晕、防卡顿)**：禁用切镜缩放弹跳与闪白；用代码精准检测配乐毫秒级重音爆点；将爆点前黑屏呼吸严格控制在 `0.8s` 左右，消除“像卡住了”的停顿感。
- **Unified Coordinate Anchor (全片同轴零跳位)**：从第 1 帧开始用纯白线按自然笔顺绘制（非对称字母先立竖脊再双弧同步，对称星标四向镜像同步），并在渲染前执行 9 宫格静态叠加核对，确保 8 镜实拍、白线轮廓与终镜主标像素级对齐、底部字标留白干净。
- **Official Vector/Gradient Lockup Option (官方极简矢量落版，不必硬建模)**：支持直接复用同一套贝塞尔曲线生成官方渐变主标与 60fps 独立片头，在爆点处从白线轮廓正内部零像素位移直接点亮，兼顾电影级实拍与极简发布厅质感。
- **Google Flow (`gflow-cli`) Playbook**：内置 Windows 代理环境变量、单 profile 串行防锁、`nano2` + `omni-1.2-flash` + Pro `1080p` 放大等实操避坑清单。

---

## Structure / 目录结构

```text
brand-ident-matchcut/
├── SKILL.md                          # Core production workflow & visual hygiene rules
└── references/
    └── gflow-and-assembly.md         # gflow-cli proxy/model rules, audio onset detection & hero framing
```

---

## Installation / 安装使用

Clone or copy this folder into your agent's skills directory:

- **Antigravity (Global)**: `~/.gemini/config/skills/brand-ident-matchcut/`
- **Workspace / Project-level**: `<workspace>/.agents/skills/brand-ident-matchcut/`

Then ask your agent to create a **Brand Ident**, **visual match-cut logo reveal film**, or **4.5s video intro stinger** around your brand letter or logo.
