# prototype-skills

Cursor 技能：根据需求自动生成后台列表原型，支持多种输出模式。

## 特性

- **通用化**：不限于科菲康/KFK，适配各类项目结构
- **多模式**：
  - **KFK 模式**：项目有 kfk-mock-ui 时，生成 menu、view、假数据分支
  - **独立模式**：无框架依赖时，生成自包含的单页 HTML（内联样式+脚本）
- **自动检测**：根据项目上下文选择输出模式

## 使用方法

### 1. 安装技能

将 `prototype-generator` 目录复制到 Cursor 技能目录：

- **项目技能**：`你的项目/.cursor/skills/prototype-generator/`
- **个人技能**：`~/.cursor/skills/prototype-generator/`

```bash
git clone https://github.com/limingfa/prototype-skills.git
cp -r prototype-skills/prototype-generator 你的项目/.cursor/skills/
```

### 2. 可选：规则文件

将 `rules/prototype-menu.mdc` 复制到 `.cursor/rules/`，用于菜单结构约定：

```bash
mkdir -p 你的项目/.cursor/rules
cp prototype-skills/rules/prototype-menu.mdc 你的项目/.cursor/rules/
```

### 3. 使用

在 Cursor 中描述需求，例如：

- 「做一个供应商管理原型，有名称、主体、备注」
- 「生成独立 HTML 的订单列表，不要依赖任何框架」
- 「在现有项目中新增一个发票池页面」

技能会自动识别项目结构并生成对应文件。

## 前置条件

- **KFK 模式**：项目中有 kfk-mock-ui 或可引用其资源
- **独立模式**：无前置条件，生成单页即可用浏览器打开

## 目录结构

```
prototype-skills/
├── README.md
├── prototype-generator/       # 原型自动生成技能
│   ├── SKILL.md
│   └── references/
│       └── standalone-template.md   # 独立模式模板说明
└── rules/
    └── prototype-menu.mdc    # 可选的菜单规则
```

## 许可证

MIT
