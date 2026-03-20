# Tutor Skill 安装与同步指南

## 简介

本 skill 用于生成带配音的数学教学视频（Manim + TTS）。

**核心特性**：
- 数学分析 → HTML可视化 → 分镜脚本 → TTS音频 → Manim动画
- **音画同步**：字幕与音频精确对齐，整句显示不逐字迭代
- **强制规则**：音频必须启用，字幕必须与音频同步

---

## 安装方法

### 方法1：直接复制（推荐）

将 `tutor` 文件夹复制到目标电脑的 skill 目录：

```bash
# Windows
%USERPROFILE%\.openclaw\workspace\skills\tutor\

# Linux/Mac
~/.openclaw/workspace/skills/tutor/
```

### 方法2：使用 clawhub（如果已发布）

```bash
# 安装 skill
openclaw skill install tutor

# 更新到最新版本
openclaw skill update tutor
```

---

## 目录结构

```
tutor/
├── SKILL.md                    # 工作流程定义（含音画同步规则）
├── requirements.txt            # Python 依赖
├── references/
│   └── storyboard_sample.md    # 分镜脚本示例
├── templates/
│   └── script_scaffold.py      # Manim 脚手架模板 ⭐关键文件
├── scripts/
│   ├── generate_tts.py         # TTS 生成脚本
│   ├── validate_audio.py       # 音频验证脚本
│   ├── check.py                # 代码结构检查脚本
│   └── render.py               # 渲染流水线脚本
└── INSTALL.md                  # 本文件
```

---

## 关键更新说明（2026-03-20）

### 修复问题
1. **音频被禁用**：`add_scene_audio()` 中 `self.add_sound()` 被注释
2. **字幕不同步**：逐行迭代显示导致与音频脱节
3. **时间控制混乱**：累积 `wait()` 导致动画时长与音频不匹配

### 更新内容

#### 1. templates/script_scaffold.py
- ✅ `add_scene_audio()` 强制启用音频，不再允许注释
- ✅ 新增 `show_subtitle_synced()` 方法，字幕整句显示与音频同步
- ✅ 添加音画同步强制规则说明

#### 2. SKILL.md 步骤7
- ✅ 添加"音画同步强制规则"章节
- ✅ 明确禁止逐行迭代显示字幕
- ✅ 提供正确的代码模板

---

## 快速验证安装

安装后，创建测试项目验证功能：

```bash
# 1. 创建测试目录
mkdir test_math && cd test_math

# 2. 复制脚手架
cp ~/.openclaw/workspace/skills/tutor/templates/script_scaffold.py script.py

# 3. 检查关键方法是否存在
grep -n "show_subtitle_synced" script.py
grep -n "self.add_sound" script.py

# 应该输出：
# 显示 show_subtitle_synced 方法定义
# 显示 self.add_sound(audio_path) 调用（未注释）
```

---

## 依赖安装

```bash
# 使用 uv（推荐）
uv venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
uv pip install manim edge-tts

# 或使用 pip
pip install manim edge-tts
```

---

## 版本检查

确认安装的是最新版本：

```bash
# 检查 SKILL.md 中是否包含"音画同步强制规则"
grep -n "音画同步强制规则" ~/.openclaw/workspace/skills/tutor/SKILL.md

# 检查 script_scaffold.py 中 add_scene_audio 是否启用音频
grep -A5 "def add_scene_audio" ~/.openclaw/workspace/skills/tutor/templates/script_scaffold.py | grep "self.add_sound"
```

---

## 故障排除

### 问题：视频没有声音

**原因**：`add_scene_audio()` 中的 `self.add_sound()` 被注释

**解决**：确保使用的是最新版 `script_scaffold.py`，其中音频调用未被注释

### 问题：字幕与音频不同步

**原因**：使用了逐行迭代显示字幕

**解决**：使用 `show_subtitle_synced(text, duration)` 替代逐行显示

### 问题：动画节奏与配音脱节

**原因**：累积 `wait()` 导致动画时长与音频不匹配

**解决**：
1. 快速连续播放图形动画（少用 `wait()`）
2. 使用 `show_subtitle_synced()` 控制字幕时长
3. 让字幕持续时间自动匹配音频时长

---

## 更新历史

| 日期 | 版本 | 更新内容 |
|------|------|----------|
| 2026-03-20 | 1.1 | 修复音画同步问题，强制启用音频，新增 `show_subtitle_synced()` |
| 2026-03-19 | 1.0 | 初始版本 |

---

## 更多信息

- 完整工作流程：见 `SKILL.md`
- 分镜示例：见 `references/storyboard_sample.md`
- 脚手架模板：见 `templates/script_scaffold.py`
