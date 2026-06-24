# LiteLLM Local Proxy For Claude Code

This runs a local LiteLLM proxy on `http://localhost:4000` and exposes OpenAI GPT 5.5 plus Gemini Flash aliases through LiteLLM's Anthropic-compatible `/v1/messages` endpoint.

## Setup

1. Create your local env file:

```bash
cp .env.example .env
```

2. Edit `.env` and set real values for:

```bash
OPENAI_API_KEY=...
GEMINI_API_KEY=...
LITELLM_MASTER_KEY=sk-litellm-local
```

3. Start the proxy:

```bash
docker compose up -d
```

4. Check logs:

```bash
docker compose logs -f litellm
```

## Test The Anthropic Endpoint

```bash
curl -L http://localhost:4000/v1/messages \
  -H "content-type: application/json" \
  -H "x-api-key: sk-litellm-local" \
  -H "anthropic-version: 2023-06-01" \
  -d '{
    "model": "gpt-5.5",
    "max_tokens": 200,
    "messages": [{"role": "user", "content": "Say hi"}]
  }'
```

## Use With Claude Code

For a single terminal session:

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

claude
```

To make it persistent for Claude Code CLI, add this to `~/.claude/settings.json`:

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

## Switch Models

With `CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY=1`, Claude Code queries LiteLLM's `/v1/models` endpoint on startup and should add the configured LiteLLM models to `/model` as gateway models.

You can also start directly on any configured alias:

```bash
claude --model gpt-5.5
claude --model sonnet
claude --model claude-sonnet-4-6
claude --model opusplan
claude --model gemini-3.5
```

The config also exposes Claude Code compatibility aliases for `best`, `fable`, `opus`, `sonnet`, `haiku`, `opusplan`, and canonical IDs such as `claude-opus-4-8`, `claude-sonnet-4-6`, and `claude-haiku-4-5`. Claude Code strips `[1m]` suffixes before sending requests to the gateway, so separate LiteLLM aliases for `opus[1m]` or `sonnet[1m]` are not required.

## Optional Manual Picker Entry

If gateway discovery does not show a model in `/model`, add it manually.

Add Gemini as a custom picker option for a session:

```bash
export ANTHROPIC_CUSTOM_MODEL_OPTION="gemini-3-flash"
export ANTHROPIC_CUSTOM_MODEL_OPTION_NAME="Gemini 3 Flash via LiteLLM"
export ANTHROPIC_CUSTOM_MODEL_OPTION_DESCRIPTION="Local LiteLLM Gemini alias"
```

Then start Claude Code and select it through `/model`, or run:

```bash
claude --model gemini-3-flash
```

## Notes

- Keep `.env` local. It contains real provider credentials.
- The configured Gemini alias uses LiteLLM's documented `gemini/gemini-3-flash-preview`. If your Google account has a different model ID, update `config.yaml`.
- Do not use LiteLLM PyPI versions `1.82.7` or `1.82.8`. This Docker setup uses the upstream container image instead of a local Python install.
