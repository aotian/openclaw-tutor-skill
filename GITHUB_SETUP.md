# GitHub 仓库设置指南

## 概述

本文档说明如何将 Tutor Skill 推送到 GitHub，并在其他电脑上安装和更新。

---

## 第一部分：创建 GitHub 仓库（仅需一次）

### 步骤 1：在 GitHub 上创建仓库

1. 访问 https://github.com/new
2. 填写仓库信息：
   - **Repository name**: `openclaw-tutor-skill`（或其他名称）
   - **Description**: OpenClaw Tutor Skill - 数学教学视频生成工具
   - **Visibility**: Public（推荐，方便分享）或 Private
3. 不要勾选 "Initialize this repository with a README"（本地已有）
4. 点击 **Create repository**

### 步骤 2：推送本地代码

在 PowerShell 中执行以下命令（替换 YOUR_USERNAME）：

```powershell
cd "$env:USERPROFILE\.openclaw\workspace\skills\tutor"

# 添加远程仓库（替换 YOUR_USERNAME 为你的 GitHub 用户名）
git remote add origin https://github.com/YOUR_USERNAME/openclaw-tutor-skill.git

# 重命名分支为 main（GitHub 标准）
git branch -M main

# 推送到 GitHub
git push -u origin main
```

### 步骤 3：验证

访问 `https://github.com/YOUR_USERNAME/openclaw-tutor-skill`，应该能看到所有文件。

---

## 第二部分：在其他电脑上安装

### 方法 1：Git 克隆（推荐）

```powershell
# 进入 skills 目录
cd "$env:USERPROFILE\.openclaw\workspace\skills"

# 克隆仓库（替换 YOUR_USERNAME）
git clone https://github.com/YOUR_USERNAME/openclaw-tutor-skill.git tutor

# 安装依赖
cd tutor
pip install -r requirements.txt
```

### 方法 2：下载 ZIP

1. 访问 `https://github.com/YOUR_USERNAME/openclaw-tutor-skill`
2. 点击 **Code** → **Download ZIP**
3. 解压到 `%USERPROFILE%\.openclaw\workspace\skills\tutor\`

---

## 第三部分：更新 Skill

### 在有 Git 的电脑上更新

```powershell
cd "$env:USERPROFILE\.openclaw\workspace\skills\tutor"
git pull
```

### 验证更新成功

```powershell
# 检查版本
cat CHANGELOG.md | Select-String "v1.1.0"

# 检查关键方法
cat templates/script_scaffold.py | Select-String "show_subtitle_synced"
```

---

## 第四部分：发布新版本（维护者）

### 更新版本号

1. 修改 `.clawhub.yml` 中的版本号
2. 更新 `CHANGELOG.md`
3. 提交并推送：

```powershell
git add -A
git commit -m "Release v1.2.0 - 更新描述"
git push
```

### 创建 Release（可选）

1. 访问 GitHub 仓库页面
2. 点击 **Releases** → **Create a new release**
3. 填写版本信息：
   - **Tag**: v1.2.0
   - **Title**: v1.2.0 - 更新标题
   - **Description**: 更新内容
4. 点击 **Publish release**

---

## 故障排除

### 问题：推送时提示权限不足

**解决**：使用 Personal Access Token 或 SSH

```powershell
# 方法1：使用 Token（推荐）
# 在 GitHub Settings → Developer settings → Personal access tokens 创建 Token
# 推送时使用：
git push https://YOUR_USERNAME:TOKEN@github.com/YOUR_USERNAME/openclaw-tutor-skill.git main

# 方法2：配置 Git 记住凭证
git config --global credential.helper cache
```

### 问题：克隆后文件乱码

**解决**：确保使用 UTF-8 编码

```powershell
# PowerShell 设置 UTF-8
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
```

### 问题：更新时冲突

**解决**：保留本地更改或强制更新

```powershell
# 保留本地更改并更新
git stash
git pull
git stash pop

# 或强制更新（丢弃本地更改）
git fetch origin
git reset --hard origin/main
```

---

## 快速命令参考

| 操作 | 命令 |
|------|------|
| 克隆仓库 | `git clone https://github.com/USER/openclaw-tutor-skill.git tutor` |
| 更新 skill | `cd tutor && git pull` |
| 查看状态 | `git status` |
| 查看日志 | `git log --oneline -5` |
| 推送更新 | `git push origin main` |

---

## 相关链接

- GitHub 仓库：`https://github.com/YOUR_USERNAME/openclaw-tutor-skill`
- 问题反馈：在 GitHub 仓库创建 Issue
- 文档：仓库中的 SKILL.md, INSTALL.md, QUICKREF.md
