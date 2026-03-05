# prototype-skills

根据需求自动生成后台列表原型的 AI 技能，支持多种输出模式，适用于 Cursor、OpenClaw、Claude Code。

## 特性

- **通用化**：适配各类项目结构，不依赖特定框架
- **多模式**：
  - **框架模式**：项目有 kfk-mock-ui 等列表框架时，生成 menu、view、假数据分支
  - **独立模式**：无框架依赖时，生成自包含的单页 HTML（内联样式+脚本）
- **自动检测**：根据项目上下文选择输出模式

## 安装

### Cursor

```bash
git clone https://github.com/limingfa/prototype-skills.git
cp -r prototype-skills/prototype-generator 你的项目/.cursor/skills/
# 或个人技能（全局可用）：
cp -r prototype-skills/prototype-generator ~/.cursor/skills/
```

### OpenClaw

```bash
# 方式 1：复制到工作区 skills
git clone https://github.com/limingfa/prototype-skills.git
cp -r prototype-skills/prototype-generator 你的项目/skills/

# 方式 2：复制到全局技能目录
cp -r prototype-skills/prototype-generator ~/.openclaw/skills/

# 方式 3：通过 ClawHub（若已发布到 registry）
clawhub install prototype-generator
```

### Claude Code

```bash
# 项目技能（仅当前项目）
git clone https://github.com/limingfa/prototype-skills.git
mkdir -p 你的项目/.claude/skills
cp -r prototype-skills/prototype-generator 你的项目/.claude/skills/

# 个人技能（所有项目）
mkdir -p ~/.claude/skills
cp -r prototype-skills/prototype-generator ~/.claude/skills/
```

## 可选：规则文件

将 `rules/prototype-menu.mdc` 复制到项目的规则目录，用于菜单结构约定：

- **Cursor**：`.cursor/rules/`
- **Claude Code**：可放入技能目录的 `references/` 或项目根

```bash
mkdir -p 你的项目/.cursor/rules
cp prototype-skills/rules/prototype-menu.mdc 你的项目/.cursor/rules/
```

## 使用

在对话中描述需求，例如：

- 「做一个供应商管理原型，有名称、主体、备注」
- 「生成独立 HTML 的订单列表，不要依赖任何框架」
- 「在现有项目中新增一个列表页面」

技能会根据描述自动识别项目结构并生成对应文件。也可直接调用：

- Cursor / Claude Code：输入 `/prototype-generator` 后描述需求
- OpenClaw：输入 `/prototype-generator` 后描述需求

## 前置条件

- **框架模式**：项目中有 kfk-mock-ui 或可引用其资源
- **独立模式**：无前置条件，生成单页即可用浏览器打开

## 目录结构

```
prototype-skills/
├── README.md
├── prototype-generator/
│   ├── SKILL.md
│   └── references/
│       └── standalone-template.md
└── rules/
    └── prototype-menu.mdc
```

## 兼容性

本技能遵循 [Agent Skills](https://agentskills.io/) 规范，SKILL.md 格式兼容 Cursor、OpenClaw、Claude Code。

## 许可证

MIT
