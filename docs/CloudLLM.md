# 云端大模型 (CloudLLM)

通用云端大模型调用器，采用行业标准接口协议。广泛支持 DeepSeek、OpenAI、通义千问、Kimi、本地 Ollama 等主流服务端点。提供上下文提示词插值、系统角色定义、思维链提取、温度调节、结构化 JSON Mode、Strict JSON Schema 约束及 Token 消耗统计。

## 权限要求
> 无要求

## 运行参数

* `endpoint` (String)：大模型 API 服务端点，默认 `https://api.deepseek.com/v1`，亦可使用通义千问、Kimi 或本地 Ollama（如 `http://localhost:11434/v1`）。
* `api_key` (String)：大模型 API 密钥凭证，支持直接输入或通过 `env.DEEPSEEK_API_KEY` 引用系统环境变量（日志中自动脱敏屏蔽）。
* `model` (String)：模型标识名称，例如 `deepseek-chat`、`deepseek-reasoner`、`gpt-4o`、`gpt-4o-mini`、`qwen-plus`、`moonshot-v1-8k` 等。
* `prompt` (String)：用户主提示词，支持变量插值与动态上下文拼接。
* `system_prompt` (String)：系统角色提示词，用于定义模型的人设定位、回答风格与业务逻辑边界。
* `temperature` (Real)：采样温度（0.0 ~ 2.0 浮点数），数值越小模型回答越严谨确定，数值越大创造性越丰富，默认 0.7。
* `max_tokens` (Number)：单次最大生成 Token 数量限制，默认 2048。
* `json_mode` (Number)：是否强制模型输出符合标准的结构化 JSON 格式（0: 关闭, 1: 开启），开启后模型必返回严格合法的 JSON 字符串。
* `json_schema_spec` (String)：自定义 Strict JSON Schema 定义（开启 `json_mode=1` 且传入 Schema 时，自动按 OpenAI 规约传递 `json_schema` 强约束输出数据结构）。
* `output_var` (String)：用于接收模型生成回答内容的目标上下文变量名。

## 输出
> 返回大模型生成的最终文本内容。同时自动将消耗的 Prompt Tokens、Completion Tokens 及 Total Tokens 保存至上下文变量 `llm_prompt_tokens`、`llm_completion_tokens` 与 `llm_total_tokens`；若使用的为推理模型（如 DeepSeek-R1），自动将思维链提取存入 `llm_reasoning_content`。

## 示例
```json
{
  "endpoint": "https://api.deepseek.com/v1",
  "api_key": "env.DEEPSEEK_API_KEY",
  "model": "deepseek-chat",
  "system_prompt": "你是一个严谨的数据抽取助手，只输出合法 JSON。",
  "prompt": "请从文本中提取人名和电话：张三，电话 13800138000",
  "json_mode": 1,
  "json_schema_spec": "{\"type\":\"object\",\"properties\":{\"name\":{\"type\":\"string\"},\"phone\":{\"type\":\"string\"}},\"required\":[\"name\",\"phone\"]}",
  "output_var": "ai_result"
}
```

## 注意事项
* 若需要进行深度推理或复杂分析，可选择推理类模型（如 `deepseek-reasoner`），其思维链内容将自动保存至 `llm_reasoning_content` 变量。
* 在生产批处理自动化中，建议开启 `json_mode=1` 并配置 `json_schema_spec`，以保证下游节点解析的安全可靠。
