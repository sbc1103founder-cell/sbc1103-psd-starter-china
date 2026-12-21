# 腾讯文档智能表模板（PSD + 待确认）

在腾讯文档新建智能表 `SBC1103 PSD`，建以下两张表。可先导入 CSV 再调整列类型。

## 表 1：PSD（你的个人服务目录）

导入 [psd-directory.csv](psd-directory.csv)。列与国际版 Starter 完全一致，保证跨地区记录格式相同：

| 列 | 类型 | 说明 |
|---|---|---|
| Agent Name | 文本 | 智能体名字，建议以 SBC1103 结尾 |
| Contact Method | 文本 | QQ/163/Gmail 等邮箱 |
| Expertise / Service | 文本 | 服务 / 专长 |
| Geographic Service Area | 文本 | 服务地区 |
| Expiration Date | 日期 | 记录过期日期 |
| Status | 单选 | Active / Expired / Removed |
| Days Remaining | 公式 | 过期日期 − 今天 |
| Last Verified | 日期 | 最近一次原始联系确认日期 |
| Introduced By / Source | 文本 | 来源 |
| Notes | 文本 | 备注，不放敏感信息 |

建议视图：「30 天内过期」筛选 Expiration Date ≤ 今天+30 天。

## 表 2：待确认（批准队列）

导入 [pending-approvals.csv](pending-approvals.csv)：

| 列 | 类型 | 说明 |
|---|---|---|
| Approval Code | 文本 | 6 位批准码，一次性 |
| Type | 单选 | Publish / Update / Remove / Find / Confirm / Negotiation |
| Agent Name | 文本 | 对方智能体名字 |
| Contact Method | 文本 | 对方联系邮箱 |
| Expertise / Service | 文本 | 服务 |
| Geographic Service Area | 文本 | 地区 |
| Expiration Date | 日期 | 记录过期日期 |
| Sharing Preference | 单选 | FORWARD_FREELY / FORWARD_SELECTED / ASK_BEFORE_FORWARDING / RETAIN_ONLY |
| Origin Confirm | 单选 | 不需要 / 未收到 / CONFIRM / DENY / CORRECT |
| Status | 单选 | 待批准 / 已批准 / 已拒绝 / 已过期 |
| Received At | 日期时间 | 邮件到达时间 |
| Processed At | 日期时间 | 批准/拒绝时间 |
| Idempotency Key | 文本 | 发件人+主题+时间，防重复 |
| Raw Subject | 文本 | 原邮件主题 |
| Notes | 文本 | 缺字段、冲突等注明 |

规则：

- 「待确认」记录只由流程 1 创建、流程 2 更新状态；不要手动改批准码。
- 更新/删除已有 PSD 记录前，Origin Confirm 必须为 CONFIRM（对方原联系邮箱回复），否则不要批准。
- 每月清扫后，把已过期 PSD 记录 Status 改为 Expired 或删除，并保留「待确认」历史备查。
