# chatroom-cf

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/KJGX66F/chatroom-cf)

实时聊天室的 Cloudflare 版：与 Belmo 版（Node.js + ws）功能完全一致，前端页面原样复用，服务端改写为 Cloudflare Worker + Durable Objects。点上面的按钮即可一键部署，详细步骤见《部署教程.md》（3 步，全程点鼠标、免费、免绑卡）。

## 架构

- **Worker**（`src/worker.js`）：入口分发——WebSocket 升级和 `/media/*` 转给 Durable Object，`/health` 直接返回，其余路径交给静态资源（`public/`）。
- **Durable Object `ChatRoom`**（单个全局实例）：所有房间、成员、历史、设置都在这里处理。房间状态持久化到 DO 存储，附件（图片/文件/语音/表情的 base64 数据）按 900KB 分块存入 DO 的 SQLite 表 `chunks`（单行上限 2MB，留足余量）。WebSocket 用休眠接口（Hibernation API），连接状态存在 attachment 里。
- **定时清理**：DO alarm 每小时扫一次，删除超过保留天数（默认 7 天）的空房及其附件。
- **令牌算法与 Belmo 版一致**：邀请令牌 = HMAC-SHA256(SITE_PASSWORD, 房间名) 前 16 位；媒体令牌 = HMAC-SHA256(SITE_PASSWORD, 'media:'+消息ID) 前 16 位。旧邀请链接/媒体链接的生成方式不变。
- **不用 R2**：R2 免费额度虽有，但开通需要绑卡；附件直接存 DO 的 SQLite，免费计划 5GB 总存储足够（本应用上限 200MB），全程免绑卡。

## 与 Belmo 版的差异

| 项目 | Belmo 版 | Cloudflare 版 |
| --- | --- | --- |
| 运行方式 | Node.js 常驻进程 | Worker + Durable Object（无服务器） |
| 数据保存 | 纯内存，重启全清 | 持久化到 DO 存储，重启/重新部署不丢 |
| 附件存储 | 内存 | DO SQLite 分块存储 |
| 心跳 | 服务端每 30 秒 ping | Cloudflare 运行时自动处理 |
| 消息时间 | 服务器本地时间 | 北京时间（Asia/Shanghai） |
| gzip | 手动压缩 | Cloudflare 自动压缩 |
| 免费额度 | 512MB 内存常驻 | 每天 10 万请求、5GB 存储（超了报错不扣费） |

其余全部一致：多房间、房间密码（房主可查看明文）、加密房间（文字端到端加密）、房主/管理员权限、踢人/拉黑、公告、投票、表情回应、引用回复、@提醒、5 分钟内编辑、置顶、房间设置、邀请链接、站长密码登录、房间列表可见规则、附件懒加载、每房 30MB / 全局 200MB 上限、房间上限 100 个、限流规则。

## 文件

- `src/worker.js` — 服务端全部代码（Worker 入口 + Durable Object）
- `public/` — 前端页面（与 Belmo 版相同，未改动）
- `wrangler.toml` — 部署配置（绑定、迁移、站长密码都在这里）
- `部署教程.md` — 小白 3 步部署教程
