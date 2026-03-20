# Tutor Skill - 音画同步快速参考

## ⚠️ 关键规则（必看）

### 1. 音频必须启用
```python
def play_scene_X(self, elements, geometry):
    duration = self.add_scene_audio(X)  # ⚠️ 必须调用，不要注释
```

### 2. 字幕必须整句同步
```python
# ✅ 正确：整句显示，与音频同步
self.show_subtitle_synced("同学们好，今天我们来学习", duration)

# ❌ 错误：逐行显示导致不同步
for line in lines:
    self.play(FadeIn(line))
    self.wait(0.3)  # 禁止累积等待
```

### 3. 动画快速连续播放
```python
# ✅ 正确：快速连续，不等待
self.play(FadeIn(title), run_time=0.3)
self.play(FadeIn(conditions), run_time=0.3)
self.play(Create(line), run_time=0.5)

# 字幕与音频同步（持续到音频结束）
self.show_subtitle_synced("完整字幕", duration)

# ❌ 错误：累积等待导致脱节
self.play(FadeIn(title))
self.wait(0.5)
for line in lines:
    self.play(FadeIn(line))
    self.wait(0.3)  # 累积误差
```

---

## 标准幕代码模板

```python
def play_scene_1(self, elements, geometry):
    """第1幕：开场"""
    # 1. 添加音频，获取时长
    duration = self.add_scene_audio(1)
    
    # 2. 准备图形元素
    title = Text("题目名称", font_size=48)
    title.to_edge(UP, buff=1)
    
    conditions = VGroup(
        Text("已知条件1", font_size=28),
        Text("已知条件2", font_size=28),
    ).arrange(DOWN, buff=0.5)
    
    # 3. 快速显示图形（连续播放，不等待）
    self.play(FadeIn(title), run_time=0.5)
    self.play(FadeIn(conditions), run_time=0.5)
    
    # 4. 字幕与音频同步（关键！）
    self.show_subtitle_synced("同学们好，今天我们来解决一道几何题", duration)
    
    # 5. 退场
    self.play(FadeOut(title), FadeOut(conditions), run_time=0.3)
```

---

## 常见错误对照表

| 错误 | 问题 | 正确做法 |
|------|------|----------|
| 注释 `self.add_sound()` | 视频无声音 | 必须启用音频 |
| `for line in lines: wait()` | 字幕与音频脱节 | 使用 `show_subtitle_synced()` |
| 累积 `wait(0.3)` | 动画节奏混乱 | 快速连续播放 |
| 字幕不显示 | 忘记调用字幕方法 | 使用 `show_subtitle_synced()` |
| 文字残留到下一幕 | 没有退场 | `show_subtitle_synced()` 自动处理 |

---

## 方法速查

| 方法 | 用途 | 参数 |
|------|------|------|
| `add_scene_audio(n)` | 添加第n幕音频 | 幕号，返回时长 |
| `show_subtitle_synced(text, duration)` | 字幕与音频同步 | 文本，音频时长 |
| `show_subtitle_timed(text, duration)` | 定时显示字幕 | 文本，显示时长 |
| `create_subtitle(text)` | 创建字幕对象 | 文本 |

---

## 验证检查清单

渲染前检查：
- [ ] `add_scene_audio()` 中 `self.add_sound()` 未被注释
- [ ] 使用 `show_subtitle_synced()` 而非逐行迭代
- [ ] 没有累积 `wait()` 调用
- [ ] 每幕都有字幕显示

渲染后检查：
- [ ] 视频有声音（每幕都有音频）
- [ ] 字幕与配音同步（不超前不滞后）
- [ ] 动画节奏流畅
