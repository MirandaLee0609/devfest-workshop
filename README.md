# Google DevFest Workshop - Chrome DevTools MCP Server

这是一个记录 Google DevFest Workshop 活动的网站，主题是 Chrome DevTools MCP Server。

## 页面结构

- **首页** (`index.html`) - 总体信息展示
- **GDG & DevFest** (`gdg-devfest.html`) - 介绍 GDG 和 DevFest
- **DevTools MCP** (`devtools-mcp.html`) - 介绍 DevTools MCP
- **关于我** (`about.html`) - 个人介绍

## 本地运行

```bash
python3 -m http.server 8000
```

然后在浏览器中打开 `http://localhost:8000`

## 部署

网站通过 GitHub Actions 自动部署到 GitHub Pages。

