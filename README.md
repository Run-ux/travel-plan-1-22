# travel-1-22-website

旅行规划项目，包含南苏杭 8 日行程的网页展示与 Markdown 版行程规划。

## 项目内容

- `kmTravel.html`：主页面（可视化行程 + 高德地图线路）
- `南苏杭之旅行程规划.md`：行程规划文档

## 本地查看

- 直接用浏览器打开 `kmTravel.html`

## 高德地图 API Key 使用方式

网页地图需要高德 Web API Key：

- 通过 URL 参数注入：`?amapKey=你的Key`
- 或在控制台执行：`localStorage.setItem('amapKey', '你的Key')`

请勿在仓库中提交真实 Key。

## GitHub Pages

部署方式为 `main` 分支根目录。开启后访问：

`https://run-ux.github.io/travel-1-22-website/`

> 如仓库为私有，GitHub Pages 需要 GitHub 付费计划或改为公开仓库。
