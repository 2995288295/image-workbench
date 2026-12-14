# 生图工作台

单文件 HTML 生图工作台：文生图 / 图生图 / 中文排版模板 / 批量队列 / 本地画廊。

- `index.html` —— 工作台本体，双击即用（需要后端代理，见下）
- 后端与部署说明见本地交付包中的 `server.py`、`worker.js`、`README.md`

## 为什么需要后端

上游生图接口不返回 CORS 头，浏览器不能直连。跑 `python3 server.py --port 8787` 后打开 `http://127.0.0.1:8787` 即可；
公网使用需再挂一层 https 代理（worker.js 或自建）。
