# Connecting pestpp-sup and pestpp-rev to an LLM

Both programs, `pestpp-sup` and `pestpp-rev`, call the LLM themselves over HTTPS, in the same way;
nothing else needs to be installed. You choose the LLM with the `model` setting, in `sup.json` for
pestpp-sup or `rev.json` (next to the control file) for pestpp-rev; `pestpp-rev --model <name>`
works too. Wherever this page says `sup.json`, the same lines go into `rev.json`. You give the
program what it needs to connect, usually an API key, in an environment variable. Keys never go into
these files, and neither program writes them into its logs.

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
3. If Ollama runs on another machine, set `OLLAMA_HOST` on the machine that runs pestpp-sup or
   pestpp-rev to
   that machine's address, for example `192.168.1.20` or `192.168.1.20:11434`. The default is this
   machine, port 11434. On the other machine Ollama must accept network connections: start it with
   `OLLAMA_HOST=0.0.0.0` set there.

## 3. An OpenAI-compatible service

Tested with DeepSeek (`deepseek/deepseek-v4-pro`) in beta.11: a decision on a Freyberg round on
macOS, and a pestpp-sup run on Windows, both read and applied. A reasoning model like this one takes
a minute or more per call and spends most of its reply tokens thinking. The other providers below
have not been called yet; please report how they go.

| `model` | Environment variable with the key |
|---|---|
| `openai/gpt-5` (any OpenAI model) | `OPENAI_API_KEY` |
| `openrouter/<vendor>/<model>` | `OPENROUTER_API_KEY` |
| `deepseek/deepseek-v4-pro` (or `deepseek/deepseek-flash`) | `DEEPSEEK_API_KEY` |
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

pestpp-sup and pestpp-rev send requests to `<llm_base_url>/chat/completions`. `llm_api_key_env` names the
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

The first LLM call comes before any model run:
- `pestpp-sup run sup.json` asks about the setup before it starts pestpp-glm;
- `pestpp-rev -new case.pst` does nothing else.

So either shows within a minute or two whether the connection works:

- **It works:** pestpp-sup's log shows the decision before the first run and pestpp-glm starts;
  pestpp-rev writes `case_r0.pst` and its report.
- **It doesn't:** the program stops with the provider's message, and pestpp-rev writes nothing. A
  missing or wrong key, an unknown model name or a bad request stops at once. A server that cannot
  be reached, a timeout or a rate limit is retried a few times first (`llm_retries`,
  `llm_retry_wait`).
- **macOS with an outbound firewall** (Little Snitch, LuLu): a timeout while the network otherwise
  works ("Failed to connect ... Timeout was reached") is often the firewall holding the program's
  first connection. Allow the program when the firewall asks; each new version asks again.

Each call is saved with its token counts: in pestpp-sup's `supervisor/` folder, or in pestpp-rev's
`<case>_rev/` folder (`llm_reply_*.json`, `llm_decision_*.json`). For a local or self-hosted
model, compare the reply's `prompt_tokens` with the size of the prompt the first time: a much
smaller number means the server cut the prompt.

## Costs

With Claude or a paid service, pestpp-sup makes one call per round plus one before the first run,
and pestpp-rev one call per review. A call
sends about 20 000 tokens and gets a few thousand back; your provider's price list turns that into
a cost. Each call's token use is in `llm_decision_*.json`.
