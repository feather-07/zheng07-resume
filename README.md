# 郑鑫羽个人简历网站

直接用浏览器打开 `index.html` 即可浏览，也可以在 VS Code 中使用 Live Server 预览。

## 页面内容

- 个人概况与 Web / Python 学习方向
- 通用会议注册表、思政教育页面、32 个网页基础实验等课程项目
- 2026 辽宁省大学生华为 ICT 大赛三等奖
- NCRE 二级 Python 语言程序设计合格证书
- 响应式布局、项目筛选、主题切换、导航定位、滚动进度和打印样式

## 使用前请补充

现有材料中没有提供手机号和邮箱，页面中已用“待补充”标注，没有编造联系方式。

在 `index.html` 中搜索以下两个位置并替换文本：

```html
<dd id="contactPhone">待补充</dd>
<dd id="contactEmail">待补充</dd>
```

## 导出 PDF

打开页面后点击右上角“打印简历”，会打开专为 A4 排版的 `resume-print.html`，再点击“打印 / 另存为 PDF”即可生成两页简历。

也可以直接使用已导出的 `郑鑫羽-个人简历.pdf`。

## 部署为在线网站

整个 `个人简历网站` 文件夹可作为静态站点上传到 GitHub Pages、Gitee Pages、Vercel 或其他静态托管平台。若用于课程实验报告，可在部署后生成访问二维码并附入报告。

## 已发布地址

- 在线网站：https://feather-07.github.io/zheng-xinyu-resume/
- 仓库地址：https://github.com/feather-07/zheng-xinyu-resume
- 高清二维码：`assets/online-qr.png`、`assets/online-qr.svg`
