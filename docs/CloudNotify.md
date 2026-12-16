# 群机器人通知 (CloudNotify)

群机器人与 Webhook 自动化通知组件。支持钉钉 (DingTalk)、企业微信 (WeCom)、飞书 (Feishu)、Slack、Discord、Telegram 以及通用 CustomWebhook。支持发送纯文本 (text)、富文本 Markdown 格式卡片以及飞书交互卡片 (interactive_card)，内置标准加签防伪造安全校验与@指定人提醒。

## 权限要求
> 无要求

## 运行参数

* `channel` (String)：通知渠道类型，支持 `DingTalk` (钉钉)、`WeCom` (企业微信)、`Feishu` (飞书)、`Slack`、`Discord`、`Telegram` 或 `CustomWebhook` (通用接口)。
* `webhook_url` (String)：群机器人的完整 Webhook 接口地址，支持通过 `env.NOTIFY_WEBHOOK_URL` 引用系统环境变量。
* `secret` (String)：安全加签密钥（可选，钉钉与飞书群机器人开启“加签”防伪造安全设置时填写，支持 `env.NOTIFY_SECRET`）。
* `msg_type` (String)：消息类型格式，支持 `text` (纯文本)、`markdown` (富文本格式) 或 `interactive_card` (飞书交互卡片格式)。
* `at_users` (String)：@提醒的目标用户，使用 `@all` 提醒所有人，或使用逗号分隔的手机号/用户 ID 提醒指定人员。
* `title` (String)：消息标题（在 Markdown 或卡片格式时作为首选标题生效）。
* `content` (String)：要推送的消息正文文本或卡片 JSON Payload，支持多行排版与流程上下文变量插值。
* `output_var` (String)：用于接收推送接口返回状态的结果变量名（可选）。

## 输出
> 返回第三方机器人服务返回的原生 JSON 响应字符串（例如 `{"errcode":0,"errmsg":"ok"}`）。

## 示例
```json
{
  "channel": "DingTalk",
  "webhook_url": "env.DINGTALK_WEBHOOK",
  "secret": "env.DINGTALK_SECRET",
  "msg_type": "markdown",
  "at_users": "13800138000, 13900139000",
  "title": "流程执行完成通知",
  "content": "### 自动对账任务完成\n- 处理笔数: 1,024 笔\n- 异常情况: 0\n- 完成时间: 2026-09-03",
  "output_var": "notify_res"
}
```

## 注意事项
* **钉钉加签**：若钉钉群机器人安全设置勾选了“加签”，请务必在 `secret` 中配置以 `SEC` 开头的密钥字符串，执行时将自动根据毫秒级时间戳生成合法签名。
* **企业微信限制**：企业微信机器人的 Webhook 地址已自带 `key` 参数，无需额外配置 Secret。
* **错误码校验**：系统会自动判定钉钉 (`errcode != 0`)、企微 (`errcode != 0`)、飞书 (`code != 0`) 等平台返回的业务错误码，确保推送异常时能准确上报失败。
