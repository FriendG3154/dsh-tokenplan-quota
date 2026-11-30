![Token Plan quota panel showing remaining credits, usage bar and reset time](preview.svg)

密钥口径（v0.1.1 起）：sk-sp 密钥仅通过环境变量在本机解析（`QWEN_TOKEN_PLAN_CN_API_KEY`，可选项 `apiKeyRef` 指定其它变量名），不再使用宿主凭据存储（credentials seam 已移除）。面板与日志不回显完整 key。真实额度数据来自官方 qianwen CLI；未安装/未登录时降级为本地用量估算并明确标注「估算」。

HTTP 准入（v0.2.5 起）：`/api/tokenplan/*` 四条路由在 handler 入口统一调用 DSH `connection` 服务的 `requestRejection(req)`——与官方 rpc 通道同一道准入围栏（Host/Origin 信任校验 + 须为已认证 owner：浏览器 /connect 会话 cookie 或 API 凭据），未通过直接回 401/403，不再有匿名可达的只读数据面。`connection` 以软取（`ctx.get`）方式获取并做特性探测，缺失时保持旧行为；`engines.dsh` 因此下限提高到 `>=0.2.2-rc.5`（该 API 在此版本源码与实机均验证存在）。设置面板所在的浏览器页面对这些路由是同源请求，默认携带会话 cookie，显示不受影响。
