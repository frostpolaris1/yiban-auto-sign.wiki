# API 概览

> 本页只给导航与横切语义；**每个端点的形状、角色与错误码以契约为准**。

## 契约单一事实源

- 机器可读契约：[`server/contracts/openapi.yaml`](https://github.com/frostpolaris1/yiban-auto-sign/blob/develop/server/contracts/openapi.yaml)（OpenAPI 3.1）。Go 传输类型与前端 `schema.d.ts` 都由它生成；`scripts/generate.sh --check` 防漂移。
- 镜像名册（方法/路径/角色/逐端点语义）：[`server/contracts/README.md`](https://github.com/frostpolaris1/yiban-auto-sign/blob/develop/server/contracts/README.md)；门测试保证两侧一致。
- `info.version` 是**API 契约版本**（破坏性变更才动）；产品版本在仓库根 `VERSION`（tag `v$VERSION`）。两个计数器**永不同步**。

## 角色矩阵

| 角色 | 作用域 |
|---|---|
| `master` | 全部学校、管理员、设置、审计、出口 |
| `admin` | 仅绑定的学校 |
| `user` | 仅本人的账号 |
| public | 登录/注册/重置/公开页等 |

横切口径：**跨作用域对象一律 404**（不泄露存在性）；**动作被禁一律 403**。例如 user 校验他人账号、admin 查非绑定校都是 404。

## 认证与会话

- 会话是 HttpOnly cookie（production 用 `__Host-yiban_session` 前缀＋`Secure`；`production` 下 `YIBAN_INSECURE_COOKIES=true` 直接拒启）。
- **写请求需 `X-CSRF-Token`**（读请求不需要）。
- 密码哈希 Argon2id（进程级并发上限 `YIBAN_KDF_CONCURRENCY`，每哈希约 19 MiB）；口令重置先验一次性令牌再哈希新口令。
- 会话签发时记录客户端 IP/UA 的 HMAC 摘要（只记录、不做变更踢线）。
- 登录 401 **同形**：口令错与邮箱不存在同码同文案（防枚举）；本人 7 天注销窗内且口令正确时，`details` 增补 `recoverable`＋`recover_until` 引导恢复。

## 限流（429）

入站限流统一回 **429＋`Retry-After` 秒数**；按域拆桶，登录洪泛不挤占其他域：

| 域 | 限流键 |
|---|---|
| 登录 / 重置密码 / 改密码 / 校验 / 签到 | 客户端 IP ＋ 账号键（归一化邮箱/令牌摘要/用户 id/账号 id） |
| 忘记密码 | 仅客户端 IP |
| 注册 / 账号恢复 | 客户端 IP ＋ 归一化邮箱 |
| 建号 / 改号 | 调用者 |
| 管理员测试信/测试推送 | 每 master 60 秒一次（进程内，重启清空） |

特例：时间偏好冷却与容量类 429 不带 `Retry-After`；SSE（`GET /api/admin/events`）进程内并发流上限 **10**，第 11 条连接回 429 `rate_limited`＋`Retry-After: 5`，断开即释放槽位。IP 限流在会话解析之前、账号限流在口令哈希之前（省贵操作）。

## 错误信封与稳定码

```json
{"error":{"code":"forbidden","message":"...","details":{},"trace_id":"..."}}
```

稳定错误码**只增不改**：`validation_failed`、`unauthorized`、`forbidden`、`not_found`、`conflict`、`rate_limited`、`capacity_exceeded`、`capacity_shortfall`（保留不再返回）、`window_closed`、`already_signed`、`sign_running`、`task_ambiguous`（保留不再返回）、`photo_missing`、`photo_invalid`、`photo_rejected`、`location_out_of_range`、`upstream_unavailable`、`internal_error`。

平台类失败（校验/姓名揭示/detect 等）统一 **502 中性信封**——平台原文、对端应答、主机与密钥永不出现在响应、日志与审计。

## 其他横切约定

- **分页**：`?cursor=&limit=`（默认 50、最大 200；站内信例外：默认 20、最大 100），键集分页。
- **条件请求**：`GET /api/me/photos/{id}`、`GET /api/accounts`、`GET /api/users` 带 ETag（照片＝内容 sha256，列表＝body sha256）；`If-None-Match` 弱比较；304 无 body；鉴权先于校验器（无权会话永远拿不到 304）。
- **请求体上限**：超限回 413 `validation_failed`，与形状错误（400）区分。
- **响应零敏感原文**：任何响应不含手机号、凭据或平台原文；敏感配置键只回 `{set, masked, source}`。
- **GET 无副作用**：窗口/容量/预览的 GET 只读缓存，强制平台发现走对应的 `/refresh` POST 端点。
- **二次口令**：危险操作（改他人凭据、邮件设置变更、引擎暂停等）要求 `current_password`，失败零写入零审计；连败走全局再认证节流 429 并写无 PII 审计。

---

> 🔗 **正本指回**：路由清单以 `server/contracts/openapi.yaml`（权威角色表）与 `server/contracts/README.md`（镜像名册）为准；环境变量总表见 `server/README.md`。
