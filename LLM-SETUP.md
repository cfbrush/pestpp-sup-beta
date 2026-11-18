# Connecting pestpp-sup to an LLM

pestpp-sup calls the LLM itself over HTTPS; nothing else needs to be installed. You choose the LLM
with the `model` setting in `sup.json`, and give it what it needs to connect, usually an API key,
in an environment variable. Keys never go into `sup.json`, and pestpp-sup does not write them into
its logs.

Pick one of the three routes below.

## 1. Claude (Anthropic API)

What has been used most so far.

1. Create an API key at [console.anthropic.com](https://console.anthropic.com) (this needs an
   account with billing set up).
2. Put it in the environment variable `ANTHROPIC_API_KEY` (see "Setting an environment variable"
   below).
3. In `sup.json`:

   ```
   "model": "claude-opus-5-5"
   ```

   `claude-sonnet-5-5` is cheaper and faster but less capable. Without a `model` setting 
   pestpp-sup uses `claude-opus-5-5`.

## 2. A local model with Ollama

Free to run, and nothing leaves your network. You need a machine with enough memory for the model:
`qwen3:32b`, the model tested so far, takes about 20 GB of GPU or unified memory.

1. Install [Ollama](https://ollama.com) and download the model: `ollama pull qwen3:32b`.
2. In `sup.json`:

   ```
   "model": "ollama/qwen3:32b",
   "num_ctx": 40960
   ```

   Set the context size `num_ctx`. Ollama's own default context is small, and a prompt longer than 
   it is cut off without an error; the prompt is about 20 000 tokens.
3. If Ollama runs on another machine, set `OLLAMA_HOST` on the machine that runs pestpp-sup to
   that machine's address, for example `192.168.1.20` or `192.168.1.20:11434`. The default is this
   machine, port 11434. On the other machine Ollama must accept network connections: start it with
   `OLLAMA_HOST=0.0.0.0` set there.

## 3. An OpenAI-compatible service

Implemented but not yet used for a real calibration; please report how it goes.

| `model` | Environment variable with the key |
|---|---|
| `openai/gpt-5` (any OpenAI model) | `OPENAI_API_KEY` |
| `openrouter/<vendor>/<model>` | `OPENROUTER_API_KEY` |
| `deepseek/deepseek-reasoner` | `DEEPSEEK_API_KEY` |
| `gemini/gemini-2.5-pro` | `GEMINI_API_KEY` |
| `groq/<model>` | `GROQ_API_KEY` |
| `mistral/<model>` | `MISTRAL_API_KEY` |
| `xai/<model>` | `XAI_API_KEY` |

For a server of your own or a company gateway with an OpenAI-compatible endpoint (LM Studio, vLLM,
llama.cpp server, a LiteLLM proxy), give its address and the model name as the server knows it:

```
"model": "my-model-name",
"llm_base_url": "http://192.168.1.20:1234/v1",
"llm_api_key_env": "MY_SERVER_KEY"
```

pestpp-sup sends requests to `<llm_base_url>/chat/completions`. `llm_api_key_env` names the
environment variable that holds the key; leave it out for a server that needs none. Such a server
sets its context size itself (`num_ctx` does not reach it); make it at least 32 000 tokens.

## Setting an environment variable

For the current terminal only:

| System | Command |
|---|---|
| macOS, Linux (bash, zsh) | `export ANTHROPIC_API_KEY="sk-ant-..."` |
| Windows PowerShell | `$env:ANTHROPIC_API_KEY = "sk-ant-..."` |
| Windows cmd | `set ANTHROPIC_API_KEY=sk-ant-...` |

To keep it for new terminals:
- **macOS, Linux:** add the `export` line to `~/.zshrc` or `~/.bashrc`.
- **Windows:** run `setx ANTHROPIC_API_KEY "sk-ant-..."` once, then open a new terminal.

Use the variable name of your route in place of `ANTHROPIC_API_KEY`.

## Checking the connection

The first LLM call comes before the first model run: pestpp-sup asks about the setup before it
starts pestpp-glm. So `pestpp-sup run sup.json` shows within a minute or two whether the
connection works:

- **It works:** the log shows the decision before the first run, and pestpp-glm starts.
- **It doesn't:** the run stops with the provider's message. A missing or wrong key, an unknown
  model name or a bad request stops at once. A server that cannot be reached, a timeout or a rate
  limit is retried a few times first (`llm_retries`, `llm_retry_wait`).

Each call is saved in the run's `supervisor/` folder (`llm_reply_*.json`, `llm_decision_*.json`)
with its token counts. For a local or self-hosted model, compare the reply's `prompt_tokens` with
the size of the prompt the first time: a much smaller number means the server cut the prompt.

## Costs

With Claude or a paid service, each round is one call, plus one before the first run. A call
sends about 20 000 tokens and gets a few thousand back; your provider's price list turns that into
a cost. Each call's token use is in `llm_decision_*.json`.
