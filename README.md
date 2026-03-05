# prototype-skills

Cursor 技能：根据需求自动生成基于科菲康原型（kfk-mock-ui）的后台原型。

## 使用方法

### 1. 安装技能

将 `prototype-generator` 目录复制到你的 Cursor 技能目录之一：

- **项目技能**：`你的项目/.cursor/skills/prototype-generator/`
- **个人技能**：`~/.cursor/skills/prototype-generator/`

```bash
# 克隆本仓库后，复制技能到项目
cp -r prototype-generator 你的项目/.cursor/skills/
```

### 2. 可选：添加规则文件

将 `rules/prototype-menu.mdc` 复制到项目的 `.cursor/rules/`，可获得更完整的菜单生成约定：

```bash
mkdir -p 你的项目/.cursor/rules
cp rules/prototype-menu.mdc 你的项目/.cursor/rules/
```

### 3. 使用

在 Cursor 中描述你的需求，例如：

- 「根据需求生成原型：做一个供应商管理，包含名称、主体、备注」
- 「自动生成一套发票池原型，支持按销方、购方、是否推送查询」
- 「创建 OA 审批发票列表，要有报废、重置推送按钮」

技能会在你描述业务需求时自动触发，生成完整的 menu.js、view_*.html、kfk-mock-ui 假数据分支及可选 SQL。

## 前置条件

- 项目中需有科菲康原型（kfk-mock-ui）作为基础，或可引用其 css/js 的资源
- 原型采用纯静态 HTML + 假数据，无需后端接口

## 目录结构

```
prototype-skills/
├── README.md
├── prototype-generator/    # 原型自动生成技能
│   └── SKILL.md
└── rules/                  # 可选的规则文件
    └── prototype-menu.mdc
```

## 许可证

MIT
