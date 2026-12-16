# 云端 HTTP 请求 (CloudHttpRequest)

通用 REST API 与 HTTP 接口调用器，支持 GET、POST、PUT、DELETE、PATCH、HEAD 等多种标准请求方法。提供动态模板变量插值、多种鉴权认证机制（Bearer Token、API Key、Basic Auth）、网络代理、忽略 TLS 证书校验、自动重试以及针对响应体数据的 JSONPath 抽取与上下文变量自动绑定。

## 权限要求
> 无要求

## 运行参数

* `url` (String)：请求的目标 URL 地址，支持通过 `{variable}` 或上下文变量进行模板插值。
* `method` (String)：HTTP 请求方法，支持 GET、POST、PUT、DELETE、PATCH、HEAD。
* `headers` (String)：自定义 HTTP 请求头，支持多行 `Key: Value` 格式或标准 JSON 对象格式。
* `query_params` (String)：URL 查询参数，支持多行 `key=value` 格式或标准 JSON 对象。
* `auth_type` (String)：认证方式，支持 None (无认证)、Bearer Token、API Key (Header)、API Key (Query)、Basic Auth。
* `auth_token` (String)：认证凭证或密钥令牌，支持通过 `env.API_KEY` 引用系统环境变量或 `global.TOKEN` 引用全局变量（日志中自动脱敏屏蔽）。
* `auth_header_key` (String)：API Key 模式下的 Header 字段名，默认为 Authorization 或 X-API-Key。
* `body` (String)：HTTP 请求体内容，支持标准 JSON 字符串、表单文本或 XML，支持动态变量插值。
* `content_type` (String)：请求体内容类型 Content-Type，默认为 `application/json`，可选 `application/x-www-form-urlencoded`、`text/plain` 等。
* `timeout_secs` (Number)：请求超时时间（单位：秒），默认 30 秒。
* `proxy` (String)：网络代理服务器地址（可选，如 `http://127.0.0.1:7890`）。
* `ignore_tls_errors` (Number)：忽略 TLS/SSL 证书校验错误（0: 校验, 1: 忽略），适用于自签名证书或私有云内部服务。
* `retry_count` (Number)：自动重试次数，当遇到 429 (速率限制)、500、502、503 等服务端临时错误或网络抖动时自动执行指数退避重试，默认 3 次。
* `json_path` (String)：JSONPath 抽取表达式，支持从返回的 JSON 响应体中直接提取特定字段（如 `data.token` 或 `items[0].id`）。
* `output_var` (String)：用于接收响应结果的目标上下文变量名。

## 输出
> 返回 HTTP 响应正文文本（若配置了 json_path 则输出抽取后的目标字段值）。同时自动将响应状态码存入上下文变量 `http_status`，将请求耗时（毫秒）存入 `http_latency_ms`。

## 示例
```json
{
  "url": "https://api.example.com/v1/orders",
  "method": "POST",
  "auth_type": "Bearer Token",
  "auth_token": "env.MY_API_KEY",
  "body": "{\"order_id\": \"ORD-1001\", \"status\": \"active\"}",
  "ignore_tls_errors": 1,
  "json_path": "data.order_id",
  "output_var": "saved_order_id"
}
```

## 注意事项
* 若请求涉及私密密钥（如 API Key），推荐使用 `env.KEY` 环境变量配置，执行器将自动在运行日志中对密钥与 URL 进行掩码保护（例如 `sk-***cdef`）。
* 当开启 `retry_count` 时，请求将基于指数抖动算法自动延迟重试，避免瞬间并发冲击对端接口。
