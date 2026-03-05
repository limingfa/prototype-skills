---
name: prototype-generator
description: Generates complete KFK-style admin prototypes from requirements. Use when the user wants to create a prototype, generate prototype from requirements, add prototype pages, or says "根据需求生成原型" / "自动生成一套原型" / "创建原型菜单".
---

# 原型自动生成

根据用户输入的需求，自动生成基于科菲康原型（kfk-mock-ui）的完整后台原型，包括菜单、列表页、假数据和可选 SQL。

## 触发条件

- 用户要求「根据需求生成原型」「自动生成一套原型」「创建原型」
- 用户描述业务场景并希望得到可运行的原型页面
- 用户要求新增原型项目或新增原型页面

## 生成流程

### 第一步：解析需求

从用户描述中提取或推断：

| 项 | 说明 | 缺失时默认 |
|----|------|-----------|
| 项目名称/品牌 | 如「发票智能标识数字化」 | 询问或取首句关键词 |
| 目标目录 | 新建子目录或现有目录 | 项目同名子目录 |
| 菜单分组 | group 数组 | 按业务语义推断，如「核心业务」「基础数据」 |
| 页面列表 | 每页：标题、表格字段、查询条件 | 从需求逐条对应 |

**字段推断规则：**
- 名称/标题类 → `mode: 'like'`
- 是/否、状态类 → `type: 'select'`, `options: [{value:'',label:'全部'},{value:'是',label:'是'},{value:'否',label:'否'}]`
- 公司/主体等枚举 → `type: 'select'`，options 从需求或示例数据抽取
- 年月/日期 → `type: 'month'` 或 placeholder `如 2025-10`

### 第二步：确定项目结构

- **新建子项目**（如发票智能标识数字化）：需 `index.html`、`js/menu.js`、`view_*.html`，引用 `../科菲康原型/` 的 css、js；假数据写入**科菲康原型**的 `kfk-mock-ui.js`。
- **在科菲康原型内新增**：仅需在现有 `menu.js`、`kfk-mock-ui.js` 中增加项，并新建 `view_*.html`。

### 第三步：生成文件

对每个页面执行：

1. **menu.js**：在对应 group 下增加 `{ id, title, href }`，id 用 kebab-case（如 `invoice-pool`）。
2. **view_xxx.html**：
   - 引用 `../科菲康原型/css/kfk-admin.css`、`../科菲康原型/js/kfk-mock-ui.js`
   - `KFK.mountListPage(app, { pageId, title, queryFields, columns, hideAddButton?, rowActions?, onRowAction?, ... })`
3. **kfk-mock-ui.js**：
   - 新增 `generateXxxRow(rand, i)`，返回对象 key 与 columns 一致
   - 在 `generateRows` 中增加 `else if (pageId === 'xxx') rows.push(generateXxxRow(rand, i));`
4. **sql/scm_xxx.sql**（可选）：与业务字段对应的建表语句。

### 第四步：校验清单

- [ ] 每个 menu item 的 id 与对应 view 的 pageId 一致
- [ ] title 与 menu、mountListPage 一致
- [ ] columns 的 key 与 generateXxxRow 返回对象 key 一致
- [ ] 需要下拉的 queryFields 使用 `type: 'select'` 和 `options`
- [ ] 子项目若有 index.html，brand、crumb 使用项目名称

## 配置模板

### queryFields 常用模式

```javascript
// 文本框模糊
{ key: 'name', label: '名称', placeholder: '请输入', mode: 'like' }

// 下拉精确
{ key: 'status', label: '状态', type: 'select', mode: 'eq', options: [
  { value: '', label: '全部' }, { value: '是', label: '是' }, { value: '否', label: '否' }
]}

// 年月
{ key: 'summaryMonth', label: '月份', type: 'month', mode: 'eq' }
```

### columns 常用模式

```javascript
{ key: 'serialNo', title: '序号' }
{ key: 'code', title: '编码', mono: true }
{ key: 'name', title: '名称', align: 'left', required: true }
{ key: 'remark', title: '备注', align: 'left' }
{ key: 'createTime', title: '创建时间', mono: true }
```

### rowActions + onRowAction（可选）

```javascript
rowActions: [
  { act: 'view', label: '查看' },
  { act: 'edit', label: '编辑' },
  { act: 'custom', label: '自定义' },
  { act: 'delete', label: '删除', danger: true }
],
onRowAction: function (row, act, helpers) {
  if (act === 'custom') {
    if (confirm('确认操作？')) {
      row.xxx = '新值';
      helpers.toast('操作成功', 'success');
      helpers.refresh();
    }
  }
}
```

## 需求示例到产出对照

| 用户输入示例 | 产出 |
|-------------|------|
| 「做一个供应商管理，有名称、主体、备注」 | 1 个 group「基础数据」，1 页「供应商列表」，3 列 + remark/createTime |
| 「发票池要能按销方、购方、是否推送查询」 | queryFields 中 销方/购方/是否推送；销方购方用 select（或根据已有选项复用） |
| 「OA 审批发票要有报废、重置推送按钮」 | rowActions 增加 scrap、resetPush，onRowAction 中实现 |

## 引用规则

生成时如项目中有以下规则可一并遵循：
- `.cursor/rules/prototype-menu.mdc`：菜单与列表页结构
- 科菲康原型 `.cursor/rules/kfk-prototype.mdc`：列表页 config、样式、CRUD 约定
