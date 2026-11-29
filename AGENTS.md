# Instructions for AI coding agents

You are helping a person install and use **pestpp-sup v0.4.0-beta.11**. The archive holds two
programs that use the same LLM review:
- **`pestpp-sup`** runs a whole calibration: pestpp-glm in rounds, with the LLM reviewing each
  round and pestpp-sup writing the next round's control file.
- **`pestpp-rev`** is the review alone, for a person who runs pestpp-glm themselves:
  - `pestpp-rev -new case.pst` reviews the setup and writes `case_r0.pst`;
  - after their pestpp-glm run of it, `pestpp-rev case_r0.pst` reviews that run and writes
    `case_r1.pst`, and so on.

Installation (steps 1 to 6) is the same for both. Ask early which way the person wants to work,
because it decides steps 7 and 8. Follow the steps in order. Where a step says to ask the person,
ask and wait for the answer. Tell the person what you did at the end (see "Report").

The other files of this repository are the reference: [README.md](README.md) for what the program
does, [LLM-SETUP.md](LLM-SETUP.md) for connecting an LLM, [SETTINGS.md](SETTINGS.md) for every
command and setting.

## Rules

- **Never handle the API key.** Do not ask the person to paste a key into the chat, and do not
  write a key into `sup.json`, a script, a profile file or any other file. The person sets the
  environment variable themselves. You may check that the variable is set without printing its
  value.
- **Use the pestpp-glm from the archive.** It has changes that pestpp-sup needs; another
  pestpp-glm, including one already on PATH, stops on an option pestpp-sup writes. Do not install
  PEST++ from anywhere else and do not build it.
- **Do not change security settings.** Do not disable Gatekeeper, SmartScreen or antivirus, and do
  not sign the programs. The only allowed step is removing the download mark from the two
  programs, as below.
- **Ask before changing anything permanent:** PATH or environment variables in a shell profile or
  the Windows user environment.
- **Ask before starting a calibration.** A run starts many model runs and LLM calls; it can take
  hours, and with a paid LLM it costs money.
- **Never work in the person's original case folder.** Make a copy and work there.
- **Do not edit the model's input files or the person's control file.** pestpp-sup writes its own
  control file for each round.

## 1. Pick the archive

Find the operating system and processor (`uname -s`, `uname -m` on macOS and Linux;
`$env:PROCESSOR_ARCHITECTURE` in PowerShell).

| System | File |
|---|---|
| Windows, x64 (`AMD64`) | `pestpp-sup-v0.4.0-beta.11-windows-x64.zip` |
| Linux, x86_64 | `pestpp-sup-v0.4.0-beta.11-linux-x64.tar.gz` |
| macOS, arm64 (Apple processor) | `pestpp-sup-v0.4.0-beta.11-macos-arm64.tar.gz` |

There is no build for macOS on Intel, Linux on ARM or Windows on ARM: if the machine is one of
those, stop and tell the person.

Linux also needs glibc 2.29 or newer (`ldd --version`) and the system's libcurl (`libcurl.so.4`;
package `libcurl4` on Ubuntu and Debian, `libcurl` on RHEL, Rocky and Fedora). If libcurl is
missing, ask the person before installing it.

## 2. Download and verify

Ask the person where to install (suggest `~/pestpp-sup` on macOS and Linux,
`$env:USERPROFILE\pestpp-sup` on Windows). Download the archive and the checksum file:

```
https://github.com/cfbrush/pestpp-sup-beta/releases/download/v0.4.0-beta.11/<file>
https://github.com/cfbrush/pestpp-sup-beta/releases/download/v0.4.0-beta.11/SHA256SUMS.txt
```

Verify the archive before unpacking it, and stop if the checksum does not match:

| System | Command |
|---|---|
| macOS | `shasum -a 256 -c SHA256SUMS.txt --ignore-missing` |
| Linux | `sha256sum -c SHA256SUMS.txt --ignore-missing` |
| Windows (PowerShell) | `(Get-FileHash <file> -Algorithm SHA256).Hash`, then compare with the file's line in `SHA256SUMS.txt` (any case) |

## 3. Unpack

| System | Command |
|---|---|
| macOS, Linux | `tar -xzf <file>` |
| Windows (PowerShell) | `Expand-Archive <file> -DestinationPath .` |

Each archive unpacks to one folder, `pestpp-sup-v0.4.0-beta.11-<platform>`. In it are
`pestpp-sup`, `pestpp-rev` and `pestpp-glm` (`.exe` on Windows), a `README.md`,
`PESTPP-GLM-CHANGES.md`, `BUILD-INFO.txt`, `examples/` and `LICENSES/`.

Then, in that folder:
- **macOS:** `xattr -d com.apple.quarantine pestpp-sup pestpp-rev pestpp-glm`. An error saying the attribute
  does not exist is fine.
- **Linux:** `chmod +x pestpp-sup pestpp-rev pestpp-glm` if they are not executable.
- **Windows:** `Unblock-File pestpp-sup.exe, pestpp-rev.exe, pestpp-glm.exe`.

## 4. PATH and PESTPP_GLM

pestpp-sup needs to find itself on PATH, and the variable `PESTPP_GLM` must hold the full path of
the `pestpp-glm` in the unpacked folder.

For the current session:
- **macOS, Linux:**
  `export PATH="<folder>:$PATH"; export PESTPP_GLM="<folder>/pestpp-glm"`
- **Windows (PowerShell):**
  `$env:Path = "<folder>;$env:Path"; $env:PESTPP_GLM = "<folder>\pestpp-glm.exe"`

Ask the person whether to make this permanent. If yes:
- **macOS, Linux:** add the two `export` lines to `~/.zshrc` (macOS default) or `~/.bashrc`.
- **Windows:** `[Environment]::SetEnvironmentVariable` for `PESTPP_GLM` and for the user's `Path`,
  scope `User`; new terminals see them.

## 5. Check the installation

All four must succeed:

1. `pestpp-sup --version` prints `pestpp-sup v0.4.0-beta.11`.
2. Running `"$PESTPP_GLM"` with no arguments (`& $env:PESTPP_GLM` in PowerShell) prints a banner
   that includes `version: 6.0.0a4`.
3. `pestpp-sup prompt rounds` prints the LLM instructions; this shows the program runs.
4. `pestpp-rev --version` prints `pestpp-rev v0.4.0-beta.11`.

If `pestpp-sup` refuses to start:
- **macOS:** the quarantine mark was not removed. If the first LLM call later times out
  ("Failed to connect ... Timeout was reached") while the network works, an outbound firewall
  such as Little Snitch or LuLu may be holding the connection: tell the person to allow it.
- **Linux:** an error naming `libcurl.so.4` means libcurl is missing.
- **Windows:** SmartScreen or an antivirus may have blocked it. Tell the person; they can allow it
  ("More info", "Run anyway", or an antivirus exception for the folder). Do not do that for them.

## 6. Connect the LLM

Ask the person which LLM to use:
- **Claude:** the Anthropic API, with an API key.
- **Ollama:** a local or networked server.
- **Another OpenAI-compatible service.**

Then follow [LLM-SETUP.md](LLM-SETUP.md) for that route:
- tell the person which environment variable to set and the command for their shell (from that
  file), and let them set it;
- check that it is set without printing it: `test -n "$ANTHROPIC_API_KEY" && echo set` on macOS
  and Linux, `[bool]$env:ANTHROPIC_API_KEY` in PowerShell (with the route's variable name);
- for Ollama, check that the server answers (`curl -s http://<host>:11434/api/tags` lists its
  models) and that the model is there.

## 7. Prepare a run

Ask the person for the folder of their PEST++ case: a control file (`.pst`) that pestpp-glm runs,
with its model. Copy the whole folder to a new one and work in the copy.

1. Run `pestpp-sup check <case>.pst` and show the person the result. `problem:` lines must be fixed
   before a run; ask the person how, since they concern their model. `advice:` and `note:` lines
   are for them to decide.
2. With the person, write three files next to the control file, starting from
   `examples/freyberg/` of the archive:
   - **`guardrails.yaml`:** the physical limits of each parameter group. The ranges must come from
     the person, not from you: show them a draft and ask them to correct it. Check it with
     `pestpp-sup guardrails guardrails.yaml`.
   - **`model_card.md`:** a few paragraphs on the model and its parameters, from what the person
     tells you.
   - **`sup.json`:** `pst`, the `model` of the chosen LLM (and `num_ctx` for Ollama),
     `guardrails`, `model_card_file`. For a first run use `"max_rounds": 2` and
     `"noptmax_per_round": 1`. If the model runs take long, ask the person about PANTHER agents
     (`run_command`, see [SETTINGS.md](SETTINGS.md)).

## 7b. With pestpp-rev: the review without the run

If the person runs pestpp-glm themselves, prepare the same files as in step 7 (guardrails, model
card), but put the settings in `rev.json` next to the control file: the same keys as `sup.json`
(`model`, `num_ctx` for Ollama, `guardrails`, `model_card_file`), without `pst`, since the control
file is the argument. Then:
1. `pestpp-rev -new case.pst` reviews the setup and writes `case_r0.pst`. The first LLM call is
   made at once, so a connection problem shows here.
2. The person runs pestpp-glm on `case_r0.pst`, with the pestpp-glm of this archive (their own
   PANTHER agents too, if they have them). Do not start that run for them without asking.
3. `pestpp-rev case_r0.pst` reviews that run and writes `case_r1.pst`; then `case_r1.pst` is run,
   reviewed into `case_r2.pst`, and so on.

After each review:
- Show the person the report it wrote next to the control files, `REVIEW_<file>_<date>_<time>.md`:
  what was changed, what was refused and why.
- Go through its "For your review" points with them, and its "Observations to refine or remove"
  section: changing or zeroing weights is the person's decision, not yours.
- pestpp-rev never changes the file it reads.
- A review that was made already is not made again without `--force`.

## 8. Run

Tell the person roughly what a run does and how long one model run of their case takes. Ask before
starting `pestpp-sup run sup.json` in the copy.

The first LLM call comes before the first model run. Watch the first minute or two: a missing key,
a wrong model name or an unreachable server stops the run there with the provider's message. After
that, a run can be left alone; everything is written to the `supervisor/` folder. A stopped or
finished run can be continued with `pestpp-sup run sup.json --resume` after raising `max_rounds`.

## Report

Tell the person:
- where pestpp-sup is installed, and whether PATH and `PESTPP_GLM` were made permanent;
- the output of the four checks in step 5;
- which LLM is set up, and whether the connection worked;
- where the copy of the case is, and the result of `pestpp-sup check`;
- if a run was made with pestpp-sup: how it ended and the best phi. Both are in
  `supervisor/summary.json`;
- with pestpp-rev: the control files written so far (`case_r0.pst`, ...) and the latest `REVIEW_...md`
  report.

For problems, the person can open an issue at
https://github.com/cfbrush/pestpp-sup-beta/issues with the output of `pestpp-sup --version`, the
operating system, and the console output. Do not attach the `supervisor/` folder without asking
them: it holds their parameter and observation names and their model card.
