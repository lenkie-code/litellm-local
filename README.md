# LiteLLM Local Proxy for Claude Code

This repository provides a pre-configured, local **LiteLLM Proxy** designed specifically to interface with **Claude Code**. It runs inside Docker, listens on `http://localhost:4000`, and exposes non-Anthropic models (such as OpenAI's GPT models or Google's Gemini models) through an Anthropic-compatible `/v1/messages` endpoint.

This allows you to seamlessly use models like **GPT-5.5**, **GPT-5.5-pro**, **GPT-5.5-mini**, or **Gemini 3.5** as the backend engine for your Claude Code sessions.

---

## Features

- ⚡️ **Anthropic API Compatibility**: Exposes non-Anthropic models via an Anthropic-compliant `/v1/messages` endpoint.
- 🔄 **Claude Code Model Aliases**: Pre-configured aliases for Claude Code's expected model names (`best`, `fable`, `opus`, `sonnet`, `haiku`, `claude-sonnet-4-6`, `claude-opus-4-8`, etc.) redirecting them to your preferred default models.
- 🐋 **Dockerized**: Spin up the proxy instantly with Docker Compose without needing to set up local Python environments.
- 🛠 **Customizable**: Add, update, or re-route any model by modifying `config.yaml`.

---

## Quick Start

### 1. Clone the Repository
If you haven't already, clone this repository:
```bash
git clone git@github.com:lenkie-code/litellm-local.git
cd litellm-local
```

### 2. Configure Environment Variables
Create your local `.env` file from the provided example:
```bash
cp .env.example .env
```

Open `.env` in your editor and add your API keys:
```env
OPENAI_API_KEY=your_openai_api_key_here
GEMINI_API_KEY=your_gemini_api_key_here
LITELLM_MASTER_KEY=sk-litellm-local
```

### 3. Spin Up the Proxy
Start the local proxy using Docker Compose:
```bash
docker compose up -d
```

### 4. Verify It's Running
Check the container logs to ensure everything started correctly:
```bash
docker compose logs -f litellm
```

You can test that the Anthropic compatibility endpoint is working by running a quick curl request:
```bash
curl -L http://localhost:4000/v1/messages \
  -H "content-type: application/json" \
  -H "x-api-key: sk-litellm-local" \
  -H "anthropic-version: 2023-06-01" \
  -d '{
    "model": "gpt-5.5",
    "max_tokens": 200,
    "messages": [{"role": "user", "content": "Say hello!"}]
  }'
```

---

## Integrating with Claude Code

You can use the local proxy for a **single session**, configure it **persistently** as your default, or use a **hybrid setup** that lets you easily switch back and forth.

### Option A: Hybrid Setup / Quick Switch (Recommended)
This is the most flexible approach. By setting up a custom command in your shell profile (`~/.zshrc` or `~/.bashrc`), you can run `claude` normally to use Anthropic's official servers, or `claude-local` when you want to switch to your local LiteLLM proxy (e.g., if you run out of official tokens).

Add this to your `~/.zshrc` or `~/.bashrc`:
```bash
# Run Claude Code using your local LiteLLM proxy
claude-local() {
  ANTHROPIC_BASE_URL="http://localhost:4000" \
  ANTHROPIC_AUTH_TOKEN="sk-litellm-local" \
  ANTHROPIC_MODEL="sonnet" \
  ANTHROPIC_DEFAULT_OPUS_MODEL="claude-opus-4-8" \
  ANTHROPIC_DEFAULT_SONNET_MODEL="claude-sonnet-4-6" \
  ANTHROPIC_DEFAULT_HAIKU_MODEL="claude-haiku-4-5" \
  CLAUDE_CODE_SUBAGENT_MODEL="claude-sonnet-4-6" \
  CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY=1 \
  CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1 \
  MAX_THINKING_TOKENS=0 \
  claude "$@"
}
```

Now you can run:
- `claude` to use standard Anthropic servers.
- `claude-local` to launch Claude Code using LiteLLM.
- `claude-local --model gemini-3.5` to launch directly using a specific LiteLLM-routed model.

### Option B: Single Session (Environment Variables)
Run these export commands in your terminal before launching Claude Code:

```bash
export ANTHROPIC_BASE_URL="http://localhost:4000"
export ANTHROPIC_AUTH_TOKEN="sk-litellm-local"
export ANTHROPIC_MODEL="sonnet"
export ANTHROPIC_DEFAULT_OPUS_MODEL="claude-opus-4-8"
export ANTHROPIC_DEFAULT_SONNET_MODEL="claude-sonnet-4-6"
export ANTHROPIC_DEFAULT_HAIKU_MODEL="claude-haiku-4-5"
export CLAUDE_CODE_SUBAGENT_MODEL="claude-sonnet-4-6"
export CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY=1
export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1
export MAX_THINKING_TOKENS=0

# Start Claude Code
claude
```

### Option C: Persistent Setup (Claude Code Settings)
To avoid exporting environment variables every time, you can configure them directly inside Claude Code's global configuration file. 

Add the following to your `~/.claude/settings.json` file:

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "http://localhost:4000",
    "ANTHROPIC_AUTH_TOKEN": "sk-litellm-local",
    "ANTHROPIC_MODEL": "sonnet",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "claude-opus-4-8",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "claude-sonnet-4-6",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "claude-haiku-4-5",
    "CLAUDE_CODE_SUBAGENT_MODEL": "claude-sonnet-4-6",
    "CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY": "1",
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1",
    "MAX_THINKING_TOKENS": "0"
  }
}
```

---

## Switching Models inside Claude Code

With `CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY=1`, Claude Code will query the local LiteLLM `/v1/models` endpoint on startup and automatically register all configured models.

### Via the interactive CLI:
Type `/model` in your Claude Code terminal and select your preferred model from the menu, or type `/model <model-name>` (e.g., `/model gemini-3.5`).

### Directly from the command line:
You can start a session pre-configured to use any specific alias:
```bash
claude --model gpt-5.5
claude --model gpt-5.5-pro
claude --model gemini-3.5
claude --model sonnet
```

---

## Customizing Models (`config.yaml`)

You can map additional models or change which models power the default aliases by editing `config.yaml`. 

For example, to route Claude Code's `sonnet` requests to a different backend:
```yaml
  - model_name: sonnet
    litellm_params:
      model: openai/gpt-5.5-pro   # Change this to your preferred model
      api_key: os.environ/OPENAI_API_KEY
```

After modifying `config.yaml`, restart the proxy container:
```bash
docker compose restart litellm
```

### Key Configurations Included:
- **`drop_params: true`**: Automatically drops unsupported Anthropic parameters (like `thinking`) when sending requests to OpenAI or Gemini, ensuring smooth compatibility.
- **`route_all_chat_openai_to_responses: true`**: Enables modern OpenAI chat completion formats.

---

## Troubleshooting

### Connection Errors / "Network error"
If Claude Code returns a connection error, make sure the Docker container is running:
```bash
docker compose ps
```
And check that you can reach the proxy locally:
```bash
curl http://localhost:4000/ping
```

### Unsupported Parameter Errors
If you encounter errors regarding unrecognized payload parameters when using non-Anthropic models, ensure that:
1. `drop_params: true` is set under `litellm_settings` in `config.yaml`.
2. `MAX_THINKING_TOKENS=0` is exported or configured in your settings. This disables Anthropic-specific reasoning token fields that other API providers reject.

### Agent Teams Failures / Crashes
Claude Code has an experimental multi-agent "Teams" feature (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`). If you experience hangs, crashes, or subagents failing to coordinate when using a local proxy, this is due to several technical bottlenecks:
1. **Strict Tool-Calling Formats**: Claude Code is built around Anthropic's tool-calling specification. When using OpenAI/Gemini through LiteLLM, LiteLLM must translate these schemas on the fly. Some models (like Gemini) can be highly restrictive about tool constraints, leading to schema errors (such as `allowed_function_names should be a subset of...`).
2. **Instruction Compliance**: Subagent coordination relies on highly complex XML system prompts. Non-Claude models may struggle to follow these structural formatting constraints perfectly, causing the orchestrator to break or hang.
3. **Concurrency Rate Limits**: Running teams spawns multiple agents simultaneously, causing a massive spike in Requests Per Minute (RPM) and Tokens Per Minute (TPM). This can trigger immediate API rate limits (`429 Too Many Requests`) on upstream providers, crashing subagents.

**Recommendation**: If you wish to use teams, keep `CLAUDE_CODE_SUBAGENT_MODEL` pointed to an official Anthropic Sonnet model (which has native compatibility), or disable agent teams (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=0`) when using proxy-only setups.
