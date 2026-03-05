# 统一 Skills 管理方案

## 目标

让 claudecode、gemini、codex 和 antigravity 四个 CLI 工具共享同一套 skills 目录。

## 当前状态

### Skills 分布
- `~/.claude/skills/` - 87个目录，231个 .md 文件（最全）
- `~/.codex/skills/` - 23个目录，28个 .md 文件
- `~/.gemini/` - 无 skills 目录
- `~/.agents/skills/` - 有部分 skills
- `~/.claude_skills/` - 只有2个（history-reader, video-downloader）

### 工具位置
- claudecode: WSL 中的 CLI
- codex: WSL 中的 CLI (`~/.codex/`)
- gemini: WSL 中的 CLI (`~/.gemini/`)
- antigravity: Windows 侧 (`C:\Users\yangyy\AppData\Local\Programs\Antigravity\`)
  - 通过 WSL 互操作执行任务
  - 配置文件: `C:\Users\yangyy\AppData\Roaming\Antigravity\User\settings.json`

## 架构设计

```
~/.ai-skills/              # 中心仓库（真实目录）
    ├── skill-1/
    ├── skill-2/
    └── ...

符号链接：
~/.claude/skills    -> ~/.ai-skills
~/.codex/skills     -> ~/.ai-skills
~/.gemini/skills    -> ~/.ai-skills (新建)
~/.agents/skills    -> ~/.ai-skills
```

## Antigravity 集成方式

Antigravity 基于 VS Code，内置 Claude Code 功能：
- 当在 WSL 项目中工作时，使用 WSL 中的 Claude Code CLI
- 自动读取 `~/.claude/skills`（符号链接指向 `~/.ai-skills`）
- **无需额外配置**，符号链接对它透明

## 实施步骤

### 1. 创建中心仓库
```bash
mkdir -p ~/.ai-skills
```

### 2. 合并现有 skills
```bash
# 从 Claude 复制（最全的）
cp -r ~/.claude/skills/* ~/.ai-skills/

# 从 Codex 补充（不覆盖已存在的）
cp -rn ~/.codex/skills/* ~/.ai-skills/

# 从 agents 补充
cp -rn ~/.agents/skills/* ~/.ai-skills/
```

### 3. 备份原目录
```bash
mv ~/.claude/skills ~/.claude/skills.backup
mv ~/.codex/skills ~/.codex/skills.backup
mv ~/.agents/skills ~/.agents/skills.backup
```

### 4. 创建符号链接
```bash
ln -s ~/.ai-skills ~/.claude/skills
ln -s ~/.ai-skills ~/.codex/skills
ln -s ~/.ai-skills ~/.gemini/skills
ln -s ~/.ai-skills ~/.agents/skills
```

### 5. 验证
```bash
# 检查符号链接
ls -la ~/.claude/skills
ls -la ~/.codex/skills
ls -la ~/.gemini/skills
ls -la ~/.agents/skills

# 统计 skills 数量
ls -1 ~/.ai-skills/ | wc -l

# 测试各工具能否访问
claudecode --help  # 查看是否能加载 skills
codex --help
gemini --help
```

## 新 Skill 创建的自动同步

**符号链接的双向同步特性：**

当你在任何工具中创建新 skill 时，会自动同步到所有工具：

```
工具A创建 → ~/.claude/skills/new-skill/
              ↓ (符号链接指向)
           ~/.ai-skills/new-skill/
              ↑ (符号链接指向)
工具B可见 ← ~/.codex/skills/new-skill/
工具C可见 ← ~/.gemini/skills/new-skill/
```

**各工具的 skill 创建方式：**

1. **Claude Code**
   - 使用 `/skill-creator` skill 在对话中创建
   - 或手动在 `~/.claude/skills/` 创建目录和文件

2. **Codex**
   - 使用 `/skill-creator` skill 在对话中创建
   - 或手动在 `~/.codex/skills/` 创建目录和文件

3. **Gemini**
   - 命令行：`gemini skills install <source>`
   - 命令行：`gemini skills link <path>`
   - 或使用对话中的 skill 创建功能

4. **手动创建**
   - 直接在 `~/.ai-skills/` 中创建新目录
   - 所有工具立即可见

**验证自动同步：**

```bash
# 在 Claude 中创建一个测试 skill
mkdir -p ~/.claude/skills/test-sync-skill
echo "# Test Skill" > ~/.claude/skills/test-sync-skill/skill.md

# 验证其他工具能看到
ls ~/.codex/skills/test-sync-skill
ls ~/.gemini/skills/test-sync-skill
ls ~/.ai-skills/test-sync-skill

# 清理测试
rm -rf ~/.ai-skills/test-sync-skill
```

## 优势

1. **单一来源**：所有 skills 在一个地方管理
2. **自动同步**：修改和新建立即对所有工具生效
3. **双向同步**：任何工具创建的 skill 都会自动同步
4. **易于备份**：只需备份 `~/.ai-skills`
5. **Antigravity 透明**：通过 WSL 互操作自动工作
6. **可回滚**：保留了 `.backup` 目录

## 注意事项

- 如果有重名 skill，后复制的会覆盖先复制的
- 建议先检查是否有冲突的 skill 名称
- 符号链接对所有工具透明，无需修改配置
- 备份目录可在确认无问题后删除

## 冲突检查（可选）

在合并前检查是否有重名冲突：

```bash
# 列出 Claude 和 Codex 中的重名 skills
comm -12 <(ls ~/.claude/skills/ | sort) <(ls ~/.codex/skills/ | sort)
```

## 回滚方案

如果出现问题，可以快速回滚：

```bash
# 删除符号链接
rm ~/.claude/skills ~/.codex/skills ~/.gemini/skills ~/.agents/skills

# 恢复备份
mv ~/.claude/skills.backup ~/.claude/skills
mv ~/.codex/skills.backup ~/.codex/skills
mv ~/.agents/skills.backup ~/.agents/skills
```

## 维护建议

- 新增 skill 直接添加到 `~/.ai-skills/`
- 定期备份 `~/.ai-skills/` 到 Git 仓库
- 可以考虑将 `~/.ai-skills/` 做成 Git 仓库进行版本管理
