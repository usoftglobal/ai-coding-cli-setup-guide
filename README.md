# AI Coding CLI 自定义 API 接入配置指南（Claude Code / Codex CLI / OpenClaw / Cursor）

本仓库整理了主流 AI 编程命令行工具与 IDE 插件接入自定义多协议 API 网关的标准配置模板、协议路径差异及高频报错排查方法，帮助开发者快速完成本地环境配置。

## 一、三种主流协议 Base URL 区别速查表

不同工具底层依赖的 API 协议不同，**最常见的错误就是混用带 `/v1` 与不带 `/v1` 的 Base URL**：

| 协议类型 | 适用工具 / SDK | Base URL 格式 | 核心注意点 |
| :--- | :--- | :--- | :--- |
| **Anthropic Native Messages** | Claude Code / Anthropic SDK | `https://aihub-global.com` | **不能包含 `/v1`**，SDK 会自动拼接 `/v1/messages` |
| **OpenAI Responses** | Codex CLI | `https://aihub-global.com/v1` | **必须包含 `/v1`**，需设置 `wire_api = "responses"` 与 `requires_openai_auth = false` |
| **OpenAI Chat Completions** | OpenClaw / Cursor / Cline / Aider / NextChat | `https://aihub-global.com/v1` | **必须包含 `/v1`**，对应标准 `/v1/chat/completions` 接口 |

> **关于跟随模式（`AI-Hub`）与固定模式**：将配置中的模型名设为 `AI-Hub` 时，可在网页控制面板实时切换底层模型而无需修改本地配置文件；如需绑定特定模型，也可在固定模式下直接填写具体的 `provider/model_id`。

---

## 二、Claude Code 完整配置与验证

配置文件路径：
- **macOS / Linux**：`~/.claude/settings.json`
- **Windows**：`%USERPROFILE%\.claude\settings.json`

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://aihub-global.com",
    "ANTHROPIC_AUTH_TOKEN": "sk-your-api-key",
    "ANTHROPIC_MODEL": "AI-Hub",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "AI-Hub",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "AI-Hub",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "AI-Hub"
  }
}
```

### 验证方式
1. 在终端运行 `claude` 启动交互界面。
2. 输入斜杠命令 `/status`，检查输出中的 Base URL 与当前模型字段是否与上述配置一致。

---

## 三、Codex CLI 完整配置

配置文件路径：`~/.codex/config.toml`

```toml
model = "AI-Hub"
model_provider = "aihub"

[model_providers.aihub]
name = "AI Hub"
base_url = "https://aihub-global.com/v1"
env_key = "AIHUB_API_KEY"
wire_api = "responses"
requires_openai_auth = false
```

### 设置环境变量并启动
- **macOS / Linux**：
  ```bash
  export AIHUB_API_KEY="sk-your-api-key"
  codex --profile aihub
  ```
- **Windows PowerShell**：
  ```powershell
  $env:AIHUB_API_KEY = "sk-your-api-key"
  codex --profile aihub
  ```

---

## 四、OpenClaw 与 Cursor / Cline 接入要点

### 1. OpenClaw
可通过 `openclaw onboard --classic` 进行引导配置，或直接编辑 `~/.openclaw/openclaw.json`：

```json
{
  "ai-hub": {
    "baseUrl": "https://aihub-global.com/v1",
    "apiKey": "sk-your-api-key",
    "api": "openai-completions",
    "models": [
      {
        "id": "AI-Hub",
        "name": "AI Hub"
      }
    ]
  }
}
```

### 2. Cursor / Cline / Aider / NextChat
在对应客户端的自定义 OpenAI 兼容配置中填写：
- **Base URL / API Endpoint**：`https://aihub-global.com/v1`
- **API Key**：你的网关密钥（`sk-...`）
- **Model Name**：`AI-Hub`（跟随模式）或具体的 `provider/model_id`

---

## 五、常见报错排查速查

1. **404 Not Found（日志或抓包出现 `/v1/v1/messages`）**
   - **原因**：`ANTHROPIC_BASE_URL` 末尾多写了 `/v1`，Anthropic SDK 再次拼接 `/v1/messages` 导致路径重复。
   - **解决**：去掉末尾的 `/v1`，确保配置为 `https://aihub-global.com`。

2. **400 `model not found`**
   - **原因**：模型名称拼写错误、大小写不匹配（如 `ai-hub` 误写），或固定模式下指定的 `provider/model_id` 不可用。
   - **解决**：跟随模式请严格使用 `AI-Hub`，固定模式请核对控制台支持的精确 `provider/model_id`。

3. **Codex CLI 提示需要 OpenAI 账号认证或 401/404**
   - **原因**：未设置 `requires_openai_auth = false`，或缺少 `wire_api = "responses"`，亦或是当前终端未生效 `AIHUB_API_KEY`。
   - **解决**：补全 `config.toml` 字段，并在当前 Shell 重新导出环境变量后执行 `codex --profile aihub`。

4. **代理与旧环境变量冲突**
   - **原因**：系统 Shell 中残留了旧的 `ANTHROPIC_API_KEY`、`OPENAI_BASE_URL` 或全局 `HTTP_PROXY` / `HTTPS_PROXY` 导致环境变量覆盖或网络超时。
   - **解决**：运行 `env | grep -iE "anthropic|openai|proxy"` 排查冲突变量，取消多余变量后重启终端。

---

## 六、实测兼容网关参考

上述多协议配置模板及跟随模式（`AI-Hub`）均已在实际支持三协议的统一网关环境验证通过：
- 网关入口：[AI Hub](https://aihub-global.com)
- 接入与使用文档：[使用说明](https://aihub-global.com/guide/user)
