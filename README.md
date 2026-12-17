# Padoru Nero · Christmas Theme 🎄

为 [CF-Server-Monitor](https://github.com/huilang-me/CF-Server-Monitor) 制作的第三方圣诞主题：
Padoru 尼禄在挂满彩灯、礼物的圣诞树旁转圈，雪花飘落，顶部一串圣诞彩灯。

![preview](preview.png)

## 功能

- 首页：站点标题（来自 `/api/config`）、总数/在线/离线/总上下行统计、搜索、分组筛选、排序、网格/列表切换
- 服务器卡片：国旗、在线状态、CPU/内存/磁盘进度条、实时速率、累计流量、负载、在线时长、价格/到期、三网延迟小图与延迟/丢包
- 详情页 `#/server/:id`：全部指标 + CPU/内存、网络、三网延迟、丢包历史曲线，时间范围 10m–7d
- 实时更新走 WebSocket `batchUpdate`（首页 `subscribe=all` + ids 过滤，详情页 `subscribe=<id>`），
  渲染最多每秒一次；页面隐藏时断开 WS，恢复时补一次 REST 再重连；断线指数退避重连
- 严格遵守官方数据消耗规则：`/api/config`、`/api/servers` 各只查一次，无 REST 轮询，
  卡片三网小图只用列表接口的 `ping`/`loss` 窗口数组
- 鉴权兼容：JWT（`localStorage.jwt_token`）、Turnstile（验证后缓存 `turnstile_verified` 复用）、
  401 跳转 `/admin#/admin` 登录，主题内不实现登录/管理页
- 深色/浅色切换（跟随后台 `preferred_theme`）、雪花开关、点尼禄切换转圈/站立并冒泡台词
- `prefers-reduced-motion` 时自动停雪花与转圈
- 页脚 `Powered by CF-Server-Monitor`（title 带后端版本号）

## 目录

```
padoru-nero-christmas/
├── index.html          # 主题入口（约 6KB）
├── assets/
│   ├── app.css
│   ├── app.js
│   ├── nero-spin.gif   # 转圈尼禄
│   └── nero-front.webp # 站立尼禄
├── preview.png         # 1200×675 封面图
└── theme-store-entry.json  # 提交主题商店时 themes.json 的条目模板
```

产物只有 `index.html` + `assets/`（总量约 300KB），无外部 CDN/字体/图片依赖
（Turnstile 启用时按官方流程加载 Cloudflare 验证脚本）。

## 使用方法

### 方式一：自定义主题 URL（自用，最快）

1. 把 `index.html` + `assets/` 推到自己 GitHub 仓库的一个分支（例如 `dist`），
   该分支根目录只放这两个东西；或部署到任意静态托管。
2. 在监控站后台「主题商店」里填「自定义主题 URL」指向它，保存后刷新首页。

### 方式二：提交主题商店

1. 主题仓库准备构建分支（根目录只有 `index.html` + `assets/`），
   封面图放仓库 `docs/preview.png`。
2. Fork [CFSM-Theme-Store](https://github.com/huilang-me/CFSM-Theme-Store)，
   把 `theme-store-entry.json` 里的条目（改好 `cover`/`url`/`author`）追加到 `themes.json`，
   提 PR 并附截图。合并后约 5 分钟内各站点主题商店可见。

### 纯静态跨域部署

主题和后端不同域时，在 `index.html` 里取消注释并填写
`<meta name="apiBase" content="https://你的Worker域名">`，
同时在 Worker 环境变量 `CORS_ALLOWED_ORIGINS` 里加入主题域名（纯 origin，逗号分隔）。

## 本地预览

```bash
cd padoru-nero-christmas
python3 -m http.server 8000
# 打开 http://localhost:8000/index.html?demo=1
```

`?demo=1` 使用内置演示数据（4 台示例服务器），不发任何网络请求；
不带参数时按同源 `/api/*` 拉真实数据，拉不到会明确报错并给出 DEMO 入口。

## theme_options（可选）

后台外观设置里可给主题下发 JSON 配置，主题会读取：

```json
{ "snow": true, "layout": "grid", "subtitle": "圣诞快乐，padoru padoru！" }
```

- `snow`：默认是否飘雪（用户本地开关优先）
- `layout`：`grid` / `list` 默认布局
- `subtitle`：副标题文案

## 说明

尼禄为同人形象，本主题为非官方同人作品，仅供个人使用。
