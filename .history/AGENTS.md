### 背景：

weibo.js是一个JavaScript脚本，它的执行环境是浏览器DevTools中的Console，作用是模拟人去滑动页面，将页面中的微博帖子全部“转换为自己可见”。

### TODO：

仿照weibo.js的逻辑，编写一个JavaScript脚本，使之适配于x.com页面，当我在x.com页面按下F12打开DevTools，并在Console中粘贴并执行代码时，能够自动读取页面中每条帖子的发帖人用户名、发帖时间、帖子内容，并能够模拟人去向下滑动页面来继续读取。

JavaScript的输出：将读取到的内容导出csv，示例代码如下，

```js
(() => {
  // 1) Collect rows (replace this part with your own extraction logic)
  const rows = [];
  // Example: try to pick text blocks on the page (you MUST adapt selectors)
  document.querySelectorAll('article, .WB_detail, .weibo-text, .content').forEach((el, idx) => {
    const text = (el.innerText || '').trim().replace(/\s+/g, ' ');
    if (text) rows.push({ index: idx + 1, text });
  });

  if (!rows.length) {
    console.warn('No data collected. Update the selectors in the script.');
    return;
  }

  // 2) Convert to CSV
  const headers = Object.keys(rows[0]);
  const escapeCSV = (v) => {
    const s = String(v ?? '');
    return /[",\n]/.test(s) ? `"${s.replace(/"/g, '""')}"` : s;
  };

  const csv = [
    headers.join(','),
    ...rows.map(r => headers.map(h => escapeCSV(r[h])).join(','))
  ].join('\n');

  // 3) Download
  const blob = new Blob([csv], { type: 'text/csv;charset=utf-8' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = `weibo_export_${new Date().toISOString().slice(0,10)}.csv`;
  document.body.appendChild(a);
  a.click();
  a.remove();
  URL.revokeObjectURL(url);

  console.log(`Exported ${rows.length} rows to CSV.`);
})();
```

