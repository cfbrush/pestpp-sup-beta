# pestpp-sup (beta)

pestpp-sup runs **pestpp-glm** calibrations in rounds and lets a large language model (LLM) review
each round. Before the first model run it reads your PEST control file (`.pst`) and asks the LLM
about the setup. It then runs pestpp-glm for a few iterations (`NOPTMAX`), reads pestpp-glm's
results, and sends them to the LLM with your model description and physical limits. The LLM
suggests changes; pestpp-sup checks every change against the parameter table and your guardrails,
writes a new control file with the changes that pass, and starts the next round.

Changes the LLM can make include fixing or freeing parameters, widening bounds, switching
parameters between linear and log space, adjusting lambdas and change limits, switching from
forward to central derivatives, splitting a family of tied parameters, and stopping. pestpp-glm
and your model run unchanged: only the control file is edited between rounds, and every prompt,
reply and decision is written to a log folder you can read afterwards.

**This is a beta**, and you are invited to try it on a calibration of your own and tell us what
you see.

**Using an AI coding agent?** Claude Code, Codex or a similar agent can install pestpp-sup and
prepare and start a run for you. Tell it:

> Install pestpp-sup from https://github.com/cfbrush/pestpp-sup-beta following its AGENTS.md, then
> help me set up a run of my case in `<folder of your case>`.

[AGENTS.md](AGENTS.md) tells the agent each step and what to ask you. It does not handle your API
key: you set that yourself. It works in a copy of your case folder and asks before changing your
PATH or starting a calibration. The physical limits for your parameters (the guardrails) come
from you; the agent drafts the file and asks you to correct it.

## pestpp-glm is included, and needed

Use the **pestpp-glm in the archive**, on your machine and on every PANTHER agent, not a
pestpp-glm you already have. It is PEST++ pestpp-glm (6.0.0a4) with a few changes that pestpp-sup
needs:
- a fix for scaled lambda trials with frozen parameters, without which a round can start from a
  slightly worse point than pestpp-glm reported;
- a new option, `glm_rec_full_precision`, that pestpp-sup writes into every round's control file.

An unmodified pestpp-glm, or the one from an earlier beta, stops on that option. Without the option
the record file is written as upstream PEST++ writes it, so the included pestpp-glm can also be
used on its own. `PESTPP-GLM-CHANGES.md` in the archive lists every change and why. The source is
the branch [`local-combined`](https://github.com/cfbrush/pestpp/tree/local-combined) of the PEST++
fork [cfbrush/pestpp](https://github.com/cfbrush/pestpp).

## Download

The current beta is **v0.4.0-beta.10**:
[releases page](https://github.com/cfbrush/pestpp-sup-beta/releases/tag/v0.4.0-beta.10).

| Archive | For |
|---|---|
| `pestpp-sup-v0.4.0-beta.10-windows-x64.zip` | 64-bit Windows 10 (version 1903 or later) or Windows 11 |
| `pestpp-sup-v0.4.0-beta.10-linux-x64.tar.gz` | x86-64 Linux with glibc 2.29 or newer (Ubuntu 20.04+, Debian 11+, RHEL/Rocky/Alma 9, Fedora 30+); needs the system's libcurl |
| `pestpp-sup-v0.4.0-beta.10-macos-arm64.tar.gz` | Macs with an Apple processor (M1 and later), macOS 12.0 or newer |
| `SHA256SUMS.txt` | checksums to verify a download |

Each archive contains:
- `pestpp-sup`, the supervisor;
- the `pestpp-glm` it needs (see above);
- a `README.md` with installation and a first run;
- the example files;
- `BUILD-INFO.txt`, with the exact sources, compilers and libraries;
- the licences.

The programs are not code-signed. Windows SmartScreen and macOS will warn the first time; the
`README.md` in the archive says what to do on each system.

## What you need

- One of the three systems above.
- A PEST++ case: a control file that pestpp-glm runs, and the model it calls.
- An LLM, one of:
  - Claude through the Anthropic API (an API key);
  - an [Ollama](https://ollama.com) server with a capable model (tested: `qwen3:32b`);
  - an OpenAI-compatible service (OpenAI, OpenRouter, DeepSeek, Gemini, Groq, Mistral, xAI, LM
    Studio, vLLM, ...). These routes are implemented but have not run a real calibration yet.

  **[LLM-SETUP.md](LLM-SETUP.md)** explains how to connect each one: the `model` setting, the
  environment variable with the key, and how to check that the connection works.

## Quick start

1. Unpack the archive into a folder of its own and put that folder on your PATH.
2. Set `PESTPP_GLM` to the full path of the `pestpp-glm` in that folder.
3. Connect the LLM: set its key or address as [LLM-SETUP.md](LLM-SETUP.md) describes.
4. Check: `pestpp-sup --version` prints `pestpp-sup v0.4.0-beta.10`.
5. In a copy of your case folder: `pestpp-sup check case.pst`, then write a `guardrails.yaml`, a
   `model_card.md` and a `sup.json` (start from `examples/freyberg/`), with the `model` of your LLM.
6. Run: `pestpp-sup run sup.json`. The first LLM call comes before the first model run, so a
   connection problem shows within a minute or two.

The `README.md` in the archive walks through each step. [SETTINGS.md](SETTINGS.md) lists every
command and setting.

## What is new in beta.10

- **Separate LLM instructions for the first call and for the rounds.** The decision before the
  first model run gets a shorter text about setup only. Either text can be replaced with a file of
  your own (`system_prompt_pre_run_file`, `system_prompt_file`). `pestpp-sup prompt pre_run
  my_pre_run.md` writes the packaged text as a starting point. A table of your parameter groups
  (quantity, units, usual range) in that file lets the LLM check the starting ranges against what
  is known about such a quantity. See `examples/system_text/`.
- **Per-group ranges in the first call.** For each parameter group, the first call sees the number
  of adjustable parameters, their transform, and the smallest and largest starting value and
  bounds.
- **pestpp-glm writes its run record as upstream PEST++ does** unless the new option
  `++glm_rec_full_precision(true)` is set. pestpp-sup sets it for the runs it starts, because it
  reads small lambdas (below 0.005) from that record.

## Reporting

Please open an [issue](https://github.com/cfbrush/pestpp-sup-beta/issues) for each run, good or
bad, with:

- the line `pestpp-sup --version` prints, and your operating system;
- the console output of `pestpp-sup run` (or the run's log);
- what you expected and what happened instead.

The run's `supervisor/` folder, zipped, helps most. It contains no API keys, but it does contain
your parameter and observation names and your model card: attach it only if you can share those.

## Licence

pestpp-sup is released under the CC0 1.0 Universal public domain dedication, as PEST++ is (see
[LICENSE.md](LICENSE.md)). Bundled third-party code keeps its own licence (miniz and
nlohmann/json, both MIT); the archives' `LICENSES/` folder has the texts.
