# FAQ

常见报错与处置。语义从仓内契约与代码核实；此处只给结论与入口。

## 账号显示 credential_error，但密码明明是对的？

`credential_error` 只由**签到引擎**在签到轮里写入（登录类失败落账）。平台偶发抽风会造成瞬时误报。处置顺序：

1. 先对该账号跑一次校验（`POST /api/accounts/:id/verify`）确认平台结论——凭据零落库，响应不含凭据。
2. 若是误报：**只改口令或设备码**（哪怕重填同款）即把账号恢复 `active`；不必换号。
3. 若换了手机号，则视为**改绑**——账号回 `pending` 重新复核（审核决定绑定在旧手机号上）。
4. 非 active 状态不参与自动签到；手动签到也回 409。

502 `upstream_unavailable` 是平台传输失败的中性信封（不改账号状态），稍后重试即可。

## 注销后手机号被别人注册了，还能恢复吗？

注销（`POST /api/me/delete`）即**立即释放**名下易班账号的手机号——释放防占号，接受的代价是 7 天窗内可被他人抢注（取舍记录在 `docs/ops/cutover.md` §6）。

- 7 天窗内、口令正确：冷静期登录回 401 但带 `details.recoverable`＋`recover_until`，走 `POST /api/me/restore` 恢复。
- 口令验对后撞活跃行唯一索引（手机号或邮箱被抢注）：恢复回 **409**，文案不含占用者身份，事务整体回滚——此时联系管理员协调（例如先让抢注方改绑，或由 master 在窗满后对旧数据执行物理清除释放占用）。
- 超窗 / 被管理员删除 / 口令错：与「邮箱不存在」同形 401（防枚举），不再有恢复入口。

## 手动签到回 503？

全局暂停（急停）生效中。暂停时手动签到与平台交互面（校验、姓名揭示等）回 503（wire 码 `capacity_exceeded`，消息 "engine is paused"），不排队、不外呼平台。

- 暂停开关：`PUT /api/admin/engine/pause`；**暂停 master/admin 皆可，恢复仅 master**，需带 `current_password`。
- 状态 DB 持久、热生效、跨重启；`GET /api/admin/engine` 可看 `paused`。
- 配置行损坏时**视为暂停**（fail-closed），不会静默放行。

## 容量不够，计划会失败吗？

不会拒绝。需求超过当前窗口能承载的量时，计划构建**降级**：只落放得下的行，请求本身成功；响应与预览保留真实数字（`demand` / `capacity` / `shortfall`），并发布 `capacity.changed` 事件与管理员 `capacity_rejected` 通知（提升 `YIBAN_WORKERS` 能装下时会给出建议值，上限 64）。旧的 409 `capacity_shortfall` 码仅为线上兼容保留，不再返回。容量下调后的重建会把超出的 pending 行标 `skipped(capacity_released)`，当日不再执行。

## 登录一直 401，但账号肯定存在？

401 是**同形**设计：口令错与邮箱不存在同码同文案，防枚举。自查清单：

- 本人在 7 天注销窗内且口令正确 → 401 的 `details.recoverable` 为 true，按引导恢复，而不是重试登录。
- 口令错多次会触发限流（429＋`Retry-After`）；登录/忘记/恢复/注册各自独立限流域，一个域洪泛不挤占其他域。
- `production` 下经 HTTP 直连会因 Secure cookie 回传不了会话——表现是「登录成功但立刻掉线」，请走 HTTPS 反代。

## 收不到邮件 / 通知？

- 邮件总开关是 `YIBAN_RESET_MAIL_ENABLE`（Go 侧，历史名）：管口令重置信、测试信、通知与每日摘要；开启时要求非回环的 `YIBAN_PUBLIC_BASE_URL`，缺省回环值会**启动失败**并点名该键。
- 通知账本里的 `skipped(smtp_not_configured)` / `skipped(webhook_not_configured)` 表示对应渠道未启用，是记录不是错误。
- 邮件参数可在线编辑（`GET/PUT /api/admin/mail-settings`，master，改密要 `current_password`）；测试信/测试推送各有 60 秒冷却（429）。
- 通知类别×渠道按订阅矩阵过滤：读面与投递都遵循它；同题内容在冷却窗口内会折叠（每主题冷却 `YIBAN_WEBHOOK_COOLDOWN_SEC`、每日额度 `YIBAN_WEBHOOK_DAILY_MAX`）。

## 429 rate_limited 是被攻击了吗？

通常是自身触发：手动签到/校验与登录共用「IP＋账号键」限流；SSE 并发流上限 10，第 11 条连接即 429（断开即释放）。批量动作单条与整批同桶。带 `Retry-After` 按秒等待即可；时间偏好冷却与容量类 429 不带该头。

## 升级失败怎么自救？

看 `/var/lib/yiban-updater/state/update-state.json` 与 `update.log`；自检报告在 `selfcheck-latest.json`。多数失败已自动回滚（旧件继续服务）；数据库恢复失败等 manual action 场景按 `deploy/README.md` §4.3 的 runbook 操作，完成后重跑 `--selfcheck-only` 确认全 PASS 再升级。容器形态没有 update.sh，升级=重建镜像。

---

> 🔗 **正本指回**：错误码与状态机以 `server/contracts/openapi.yaml` 为准；部署排障见 `deploy/README.md` §7；旧线故障排查（历史参考）见 `docs/dev/troubleshooting.md`。
