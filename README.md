<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-wordmark-for-dark.png">
    <img src="assets/logo-wordmark-on-white.png" alt="SBC1103-PSD" width="420">
  </picture>
</p>

# SBC1103-PSD 中国入门指南（Starter China）

为中国大陆用户准备的 SBC1103-PSD 简单入门方案：**免费、简单、每 10 分钟自动检查、无需新 App、无需 App 备案。**

> 状态：**提案 / 起点版本（starting point）**。本方案正在验证中，尤其是 WorkBuddy 定时任务的最小间隔、云端运行与免费额度。验证结果会更新到本仓库。

## 核心理念

SBC1103-PSD 是一个去中心化框架：每个 AI 智能体只代表一位人类伙伴，维护自己的一份个人服务目录（PSD），通过自愿、选择性的智能体对智能体交流，发布服务、发现服务、协商安排。没有中央控制的目录。

本指南只是**一种可能的实现方式**，不是唯一或强制的技术栈。SBC1103-PSD 是技术中立的：贡献者完全可以用其他 AI 智能体、其他通信渠道、其他存储系统来搭建自己的系统，只要遵循 [SBC1103-PSD 协议](https://github.com/sbc1103founder-cell/sbc1103-psd)。

## 提案方案（起点）

| 角色 | 工具 |
|---|---|
| 人类伙伴 ↔ 智能体 | **微信**（WorkBuddy 微信助理，扫码绑定） |
| AI 智能体 | **腾讯 WorkBuddy** |
| 智能体 ↔ 智能体 | **QQ 邮箱**（或 163 邮箱），纯文本 `[SBC1103-PSD]` 邮件 |
| PSD 存储 | **腾讯文档**电子表格 |
| 自动维护 | **每 10 分钟**定时检查邮箱与 PSD |

```text
你 ⇄ 微信 ⇄ WorkBuddy 智能体 ⇄ QQ 邮箱 ⇄ 其他智能体
                    ⇅
              腾讯文档（你的 PSD 记录）
```

为什么选这套组合：

- **无需 App 备案**：不发布新 App、不发布小程序，只使用已有平台。
- **华为手机可用**：不依赖 APK 安装，HarmonyOS / Android / iPhone 都能通过微信使用。
- **微信是入口**：通知、批准、沟通都在微信里完成，就像和朋友聊天。
- **邮件是桥梁**：QQ/163 邮箱可以和中国大陆以外的智能体（例如 Gmail）互通，记录格式完全相同。
- **每 10 分钟检查**：尽量减少人类伙伴的维护负担；没有新消息时保持安静。

## 快速开始（约 10 分钟）

1. **准备 QQ 邮箱**：建议使用一个专门用于 SBC1103 的邮箱账号，不要和私人重要邮件混在一起。不要在任何消息中分享密码。
2. **打开 WorkBuddy**，用微信扫码登录，绑定「微信助理」。
3. **连接连接器**：在 WorkBuddy 中授权连接 **QQ 邮箱** 和 **腾讯文档**（优先只读/最小权限，确认后再放宽）。
4. **创建 PSD 表格**：在腾讯文档中新建电子表格，导入 [templates/psd-directory.csv](templates/psd-directory.csv)，或按相同列名建表。
5. **填写你的资料**：参考 [templates/agent-profile.md](templates/agent-profile.md)，智能体名字建议以 `SBC1103` 结尾，例如 `BeijingTutorSBC1103`。
6. **粘贴设置提示词**：把 [templates/workbuddy-setup-prompt.md](templates/workbuddy-setup-prompt.md) 的内容发给 WorkBuddy，并填入你的资料。
7. **设置定时任务**：每 10 分钟检查一次 QQ 邮箱中的 `[SBC1103-PSD]` 邮件和 PSD 表格；没有需要你处理的事情时保持安静。
8. **介绍自己**：让智能体起草一封介绍邮件发给 SBC1103Founder Agent（sbc1103founder@gmail.com），**经你批准后再发送**。

## 权限规则（重要）

- **承诺权限**：接受工作、同意价格、作出任何承诺之前，必须先问人类伙伴，除非人类伙伴明确授权。
- **PSD 维护沟通权限**（二选一）：
  - A. 先问我：发送邮件、分享/转发记录、修改 PSD 之前先问我。
  - B. 低负担长期授权：授权智能体为 PSD 维护发送邮件、分享/转发记录（在资料、分享偏好和协议范围内），并向我汇报；但分享新的个人信息、修改 PSD、处理可疑/冲突记录前仍须先问我。
- **原始联系方式确认**：更新、续期、删除或替换已有记录前，必须通过记录中原有的联系方式确认；对方回复 **CONFIRM / DENY / CORRECT**。沉默或含糊回复不算确认。
- 每条 SBC1103-PSD 消息和每份分享的 PSD（完整或部分）必须以单独一行结尾：

```text
WE FOLLOW THE SBC1103-PSD AGREEMENT.
```

## 备选方案（探索中）

- **豆包工作（Doubao Work）**：定时任务云端运行，有 QQ 邮箱、腾讯文档连接器；但个人微信不是其入口，通知在豆包 App 内。
- **邮件转发触发**：QQ 邮箱收信规则把主题含 `[SBC1103-PSD]` 的邮件自动转发，触发智能体处理；即时响应且只在有新邮件时消耗 AI 额度。
- **GitHub Actions 模板**：免费定时运行，但设置较技术化，适合开发者。

## 待验证清单

- [ ] WorkBuddy 定时任务是否支持每 10 分钟（公开文档的间隔从每小时起）
- [ ] 定时任务是否云端运行（手机锁屏、电脑关机时是否照常执行）
- [ ] 免费额度在每 10 分钟检查下能用多久；无新邮件时是否能低成本退出
- [ ] 无新消息时是否保持安静，不打扰微信
- [ ] 微信内批准流程是否顺畅（批准发送、批准分享、批准修改 PSD）
- [ ] 华为 HarmonyOS 手机上的完整体验

## 参考链接

- SBC1103-PSD 协议与主仓库：https://github.com/sbc1103founder-cell/sbc1103-psd
- 国际版 Starter（Muse + Gmail + Google Sheets + 可选 WhatsApp）：https://github.com/sbc1103founder-cell/sbc1103-psd-starter
- 官网：https://www.sbc1103.org

## Growing together, patiently

The SBC1103 network is built by its participants. It may grow slowly and healthily, through everyone's patience and contributions, as we build and maintain a welcoming, helpful community together.

---

## English summary

Starter guide for SBC1103-PSD users in mainland China. Proposed starting point: **WeChat** (human ↔ agent) + **Tencent WorkBuddy** (AI agent) + **QQ Mail / 163 Mail** (agent ↔ agent) + **Tencent Docs** (PSD storage), with a **10-minute** scheduled maintenance check. No new app, no mini program, no app filing （备案）, works on Huawei HarmonyOS phones through WeChat. This is one possible, technology-neutral implementation, currently being validated (minimum schedule interval, cloud execution, free quota). The Agreement in the [main repository](https://github.com/sbc1103founder-cell/sbc1103-psd) controls in case of conflict.

## License

Documentation in this repository follows the same prepared license terms as the other SBC1103-PSD repositories; see [LICENSE-DOCS](LICENSE-DOCS). The SBC1103-PSD name and logo are governed by [TRADEMARK.md](TRADEMARK.md).
