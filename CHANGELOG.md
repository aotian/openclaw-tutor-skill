# 更新日志

## [1.1.0] - 2026-03-20

### 重要修复（音画同步问题）

#### 问题描述
生成的视频存在三个严重问题：
1. **音频被禁用**：`add_scene_audio()` 中 `self.add_sound()` 被注释，视频完全无声音
2. **字幕不同步**：使用 `for line in lines: FadeIn + wait()` 逐行显示，与音频严重脱节
3. **动画节奏混乱**：累积 `wait()` 导致动画时长与音频时长不匹配

#### 修复内容

##### 1. templates/script_scaffold.py
- **强制启用音频**：`add_scene_audio()` 中的 `self.add_sound()` 不再允许注释
- **新增同步方法**：`show_subtitle_synced(text, duration)` - 字幕整句显示，与音频精确同步
- **添加强制规则**：在使用说明中添加"音画同步强制规则"章节

**关键代码变更**：
```python
# 之前（错误）
def add_scene_audio(self, scene_num):
    # self.add_sound(audio_path)  # 如果卡住，注释这行
    return duration

# 现在（正确）
def add_scene_audio(self, scene_num):
    if os.path.exists(audio_path) and os.path.getsize(audio_path) > 0:
        self.add_sound(audio_path)  # ⚠️ 必须启用，不要注释
    return duration
```

**新增字幕方法**：
```python
def show_subtitle_synced(self, text, duration, position=DOWN * 3.5):
    """字幕与音频同步显示 - 整句显示，持续到音频结束"""
    subtitle = self.create_subtitle(text, position)
    self.play(FadeIn(subtitle), run_time=0.3)
    wait_time = max(0, duration - 0.6)
    self.wait(wait_time)
    self.play(FadeOut(subtitle), run_time=0.3)
```

##### 2. SKILL.md 步骤7
添加"音画同步强制规则"章节：
- 规则1：音频必须启用（禁止注释 `self.add_sound()`）
- 规则2：字幕必须整句同步显示（禁止逐行迭代）
- 规则3：动画节奏控制（快速连续播放，不累积等待）
- 规则4：高亮与讲解同步
- 提供正确的代码模板

### 迁移指南

#### 对于现有项目
如果已生成的视频存在音画不同步问题，需要：

1. **更新 script.py**：
   - 取消 `add_scene_audio()` 中 `self.add_sound()` 的注释
   - 将逐行显示字幕改为 `show_subtitle_synced()`
   - 移除累积的 `wait()`，改为快速连续播放

2. **重新渲染**：
   ```bash
   python scripts/render.py
   ```

#### 对于新项目
直接使用更新后的 skill，生成的代码会自动遵循音画同步规则。

---

## [1.0.0] - 2026-03-19

### 初始版本
- 数学教学视频生成 skill
- 工作流程：数学分析 → HTML可视化 → 分镜脚本 → TTS音频 → Manim动画
- 脚手架模板和脚本工具
