# 独立模式 HTML 模板说明

当项目无 kfk-mock-ui 等框架时，生成自包含的单页 HTML。结构如下。

## 基本结构

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>页面标题</title>
  <style>
    * { box-sizing: border-box; }
    body { font-family: system-ui, sans-serif; margin: 0; padding: 16px; }
    .query-form { display: flex; flex-wrap: wrap; gap: 12px; margin-bottom: 16px; }
    .query-form .field { display: flex; flex-direction: column; gap: 4px; }
    .query-form input, .query-form select { padding: 6px 10px; }
    .query-form .actions { display: flex; gap: 8px; align-items: flex-end; }
    .data-table { width: 100%; border-collapse: collapse; }
    .data-table th, .data-table td { border: 1px solid #ddd; padding: 8px; text-align: left; }
    .data-table th { background: #f5f5f5; }
    .pager { margin-top: 16px; display: flex; gap: 8px; align-items: center; }
    .btn { padding: 6px 12px; cursor: pointer; }
    .btn-primary { background: #1890ff; color: #fff; border: none; }
    .btn-default { background: #fff; border: 1px solid #ddd; }
    .kfk-mini-btn { padding: 2px 8px; margin-right: 4px; font-size: 12px; cursor: pointer; }
  </style>
</head>
<body>
  <h2>页面标题</h2>
  <form class="query-form" id="queryForm">
    <!-- 根据 queryFields 动态生成 -->
    <div class="actions">
      <button type="button" class="btn btn-primary" id="btnQuery">查询</button>
      <button type="button" class="btn btn-default" id="btnReset">重置</button>
    </div>
  </form>
  <div class="table-wrap" style="overflow-x: auto;">
    <table class="data-table" id="dataTable">
      <thead><tr><!-- 根据 columns 生成 th --></tr></thead>
      <tbody id="tableBody"></tbody>
    </table>
  </div>
  <div class="pager">
    <button class="btn btn-default" id="btnPrev">上一页</button>
    <button class="btn btn-default" id="btnNext">下一页</button>
    <span>第 <input type="number" id="pageNum" min="1" style="width:50px"> 页 / 共 <span id="totalPages">1</span> 页</span>
  </div>

  <script>
    (function() {
      var PAGE_SIZE = 20;
      var allRows = [];  // 假数据数组
      var state = { pageNum: 1, filtered: [] };

      function generateRows(count) {
        var rows = [];
        for (var i = 0; i < count; i++) {
          rows.push({
            serialNo: i + 1,
            name: '示例-' + (i + 1),
            status: Math.random() > 0.5 ? '是' : '否',
            createTime: new Date().toISOString().slice(0, 19).replace('T', ' ')
          });
        }
        return rows;
      }

      function filterRows() {
        var q = {};
        // 从 queryForm 读取条件
        state.filtered = allRows.filter(function(r) {
          for (var k in q) if (q[k] && String(r[k]).indexOf(q[k]) < 0) return false;
          return true;
        });
      }

      function render() {
        var start = (state.pageNum - 1) * PAGE_SIZE;
        var pageRows = state.filtered.slice(start, start + PAGE_SIZE);
        var tbody = document.getElementById('tableBody');
        tbody.innerHTML = pageRows.map(function(r) {
          return '<tr><td>' + r.serialNo + '</td><td>' + r.name + '</td><td>' + r.status + '</td><td>' + r.createTime + '</td><td><button class="kfk-mini-btn">查看</button><button class="kfk-mini-btn">编辑</button></td></tr>';
        }).join('');
      }

      allRows = generateRows(120);
      filterRows();
      render();

      document.getElementById('btnQuery').onclick = function() { filterRows(); state.pageNum = 1; render(); };
      document.getElementById('btnPrev').onclick = function() { if (state.pageNum > 1) { state.pageNum--; render(); } };
      document.getElementById('btnNext').onclick = function() { if (state.pageNum < Math.ceil(state.filtered.length / PAGE_SIZE)) { state.pageNum++; render(); } };
    })();
  </script>
</body>
</html>
```

## 生成时需替换的部分

- **queryForm**：按 queryFields 生成 input/select
- **columns**：表头 th、tbody 中 td 的字段 key
- **generateRows**：假数据逻辑，与 columns 的 key 一致
- **filterRows**：根据 queryFields 的 key 和 mode 实现筛选

## 多页导航（可选）

若有多个 list 页，可生成 index.html：

```html
<div class="layout" style="display:flex;">
  <aside style="width:200px;border-right:1px solid #eee;">
    <ul id="menu">
      <li><a href="view_a.html" target="frame">列表A</a></li>
      <li><a href="view_b.html" target="frame">列表B</a></li>
    </ul>
  </aside>
  <main style="flex:1;">
    <iframe name="frame" style="width:100%;height:100vh;border:none;"></iframe>
  </main>
</div>
```
