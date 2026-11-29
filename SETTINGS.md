# pestpp-sup commands and settings

For v0.4.0-beta.11. Start with the `README.md` in the archive (installation and a first run) and
[LLM-SETUP.md](LLM-SETUP.md) (connecting the LLM); this page is the reference.

## Commands

```
pestpp-sup run sup.json            # the calibration rounds
pestpp-sup run sup.json --resume   # continue a finished or stopped run (see below)
pestpp-sup check case.pst          # structural checks, PEST++'s own input checks, and advice
pestpp-sup guardrails guardrails.yaml   # show what pestpp-sup understood of a guardrails file
pestpp-sup prompt pre_run my_pre_run.md # the packaged LLM instructions of a stage (pre_run or rounds) into a new file
pestpp-sup panther case.pst 10 4019 --exe /path/pestpp-glm --path /path/model/bin   # local PANTHER run
pestpp-sup bundle case.pst b.json  # the bundle the LLM would get, from existing outputs of case.pst (no run)
pestpp-sup ask sup.json b.json 2 d.json   # the prompt and LLM call for a saved bundle (round 2), not validated
pestpp-sup validate sup.json round.pst params.json b.json d.json out.json   # validate a saved decision as a run would
pestpp-sup replay --config sup.json --round -1 --repeats 10 --out replays/a   # ask a saved round again (see below)
pestpp-sup --version               # which build this is; quote it in a report

pestpp-rev -new case.pst           # review the setup, write case_r0.pst (see "pestpp-rev" below)
pestpp-rev case_r0.pst             # review your pestpp-glm run of case_r0.pst, write case_r1.pst
```

**`pestpp-sup panther <case.pst> [n_agents=10] [port=4019]`** runs pestpp-glm with PANTHER agents
on this machine:
- it copies the current folder to `../<folder>_agents/agent_1..N` (or `--agent-root DIR`), leaving
  out the run's logs and pestpp-glm's outputs;
- it starts one agent in each copy and the master in the current folder;
- when the master ends, it stops the agents and any model run they started.

`--exe` names pestpp-glm (else `PESTPP_GLM`, else `pestpp-glm` on PATH). `--path` puts folders in
front of PATH for the model's programs. In `sup.json`, `"run_command": "{sup} panther {pst} 10
4019"` runs each round this way. Agents on other machines can join the same port; each needs its
own copy of the model and the pestpp-glm of this archive.

## `sup.json`

A JSON file; lines starting with `//` are comments. Only `pst` is required.

| key | default | meaning |
|---|---|---|
| `pst` | required | starting control file |
| `run_command` | `pestpp-glm {pst}` | runs one round, as a shell command started in `work_dir`; `{pst}` = the round's control file name, `{sup}` = the path of this `pestpp-sup` (for `{sup} panther {pst} ...`), both quoted for the shell by the core, so do not put quotes around them |
| `llm_command` | built-in | an external program that makes the LLM call (arguments are appended); only for providers pestpp-sup does not call itself, see [LLM-SETUP.md](LLM-SETUP.md) for those it does |
| `model` | `claude-opus-5-5` | `claude-*`, `ollama/<name>`, `omlx/<name>`, `openai/<name>` and the other provider prefixes below, or any id together with `llm_base_url` |
| `llm_base_url`, `llm_api_key_env` | the provider's | an OpenAI-compatible endpoint (requests go to `<llm_base_url>/chat/completions`) and the name of the environment variable holding its key (`""` or unset for a server that needs none) |
| `guardrails` | none | YAML (or JSON) with physical ranges per parameter group (start from `examples/freyberg/guardrails.yaml`; `pestpp-sup guardrails <file>` shows what it understood); groups may list `prefixes:` or `pest_groups:`, otherwise IWFM-style names are matched by prefix; `constraints:` between groups (`a < b`, `<=`, `>`, `>=`: a's upper bound may not exceed b's largest upper bound, proposed in the same decision or physical). Misspelled keys, unknown groups in constraints and a non-boolean `reject_on_violation` are refused when the file is read. Its text is added to the system prompt |
| `model_card` / `model_card_file` | none | model description added to the system prompt |
| `noptmax_per_round` | 3 | pestpp-glm iterations per round |
| `max_noptmax` | 20 | most iterations one round may use; larger LLM requests are clamped to it (and logged). Shown to the LLM with the default |
| `max_rounds` | 5 | |
| `flat_rounds_stop`, `flat_threshold` | 2, 1e-3 | stop after N rounds improving phi by less than this fraction |
| `reuse_jacobian` | `exact` | `exact`, `approximate` or `never` |
| `max_names` | 200 | name lists longer than this are summarized in the bundle (counts + examples per group) |
| `allow_bound_value_moves` | false | bound changes that would change a parameter's value are rejected and logged; true clamps the value onto the new bound (logged) |
| `phimlim_min_ratio`, `phimlim_max_ratio` | 0.5, 1.1 | regularization mode: an LLM `phimlim` change must lie within this range x the current measurement phi; PHIMACCEPT keeps its ratio to PHIMLIM |
| `system_prompt_file` | – | the run's own instructions for the decisions after each round, in place of the packaged ones (plain markdown; a leading `<!-- -->` block is not sent). The decision before the first run keeps its packaged text unless `system_prompt_pre_run_file` is set: see "The LLM's instructions" |
| `system_prompt_pre_run_file` | – | the run's own instructions for the decision before the first model run, in place of the packaged ones; the place for a table of what the parameter groups are (quantity, units, usual range). The rounds keep their text |
| `split_advisor_command` | – | optional command run after each round with `{rei}` (best iterate's residuals), `{pst}` (the round's control file) and `{out}` (JSON to write), each quoted by the core; its result goes into the bundle as `split_advisor`. |
| `pre_round_command` | – | optional command run before each round's pestpp-glm, on the round's final control file, that may rewrite model inputs (for example fixed pumping recomputed for the current parameters): see "Before each round" below. Placeholders `{pst}` (the round's control file), `{round}`, `{work_dir}`, `{log_dir}`, `{out}` (JSON to write), each quoted by the core |
| `inputs_version_par` | – | with `pre_round_command`: a fixed parameter of the control file that gets the model-input version, so that a model run (through a template) can check that its inputs are the current ones |
| `inputs_publish_dir` | – | with `pre_round_command`: a folder that receives the changed input files, then `inputs_version.txt`, for agents on other machines to fetch |
| `zero_weight_locations` | – | flags (`pulling`, `floor`, `offset`, `pinned`) whose locations get weight 0 in the next control file, for the rest of the run: see "Observations to refine or remove" below |
| `max_splits_per_round` | 3 | most `split_families` (tied-family splits) one decision may apply |
| `max_unfix_per_round` | 50 | most parameters one decision may unfix (each adds Jacobian runs; a wildcard is cut at the cap) |
| `bound_change_review_above` | 50 | a bound change (pattern or `group`) touching more than this many parameters is applied but added to `human_review_flags` |
| `max_bound_widen_factor` | 10 | how far one bound change may move a bound outward, for each parameter it reaches (name, pattern or `group`; adjustable and fixed): this factor times a bound away from zero (`13.7` to `137`), the bound divided by it toward zero (`0.68` to `0.068`), and from a bound at zero (factor - 1) times the width of the old range (`[0, 1]` to `[-9, 1]`); measured from the parameter's value where that lies beyond the bound (a fixed parameter outside its bounds). A request beyond that is cut down to it and listed in `adjusted`; narrowing is not limited. The limit is on one change and has no memory: a bound that is widened in every round grows by the factor in every round. With the limit on, no change moves a bound onto or across zero (a lower bound of `0.5` can go to `0.05`, then `0.005`, not to `0` or below). `0` switches the limit off, which is also the way to let a decision do that |
| `carry_lambda` | true | start each round's `++lambdas` around the last accepted lambda (1/1000x to 100x). A round restarts pestpp-glm, whose own lambda walk would otherwise reset to its default 0.1-1000 every round; a list set in the control file is used unchanged for the round, hence the wide window. LLM `initial_lambda`/`numlam` override it |
| `lambda_window_top` | 1.0 | the carried lambda window always reaches this lambda: when center x 100 is below it, it is added to the list, so a round that starts at tiny lambdas can still take a damped step (0 = no extension) |
| `glm_rec_full_precision` | true | write `++glm_rec_full_precision(true)` into each round's control file, so that pestpp-glm writes its lambdas with their digits (`0.001`, not `0.00`) for `carry_lambda` to read. Done only where the PEST++ that pestpp-sup was built with has the option; `best.pst` has the option as your control file has it. Set false to run a pestpp-glm without the option: a lambda below 0.005 is then not carried to the next round |
| `carry_central` | true | once a round has used central derivatives, set FORCEN `always_3` (central; `always_2` means always forward) for later rounds (a continuous run never switches back) |
| `change_limit_min`, `change_limit_max` | 1.5, 20 | allowed range for LLM `change_limits` (RELPARMAX / FACPARMAX) |
| `pre_run_decision` | true | one LLM decision before the first model run, on a bundle of what the control file alone tells (settings, transform advice, each group's starting values and bounds, starting values at bounds, tied families, consistency warnings); setup changes only (no splits). Scripted runs use `scripted_pre_run` |
| `phase_intent` | `fit` | what the rounds are for: `fit` (reduce measurement phi) or `polish` (Tikhonov regularization around the best fit). Each round the setup is checked against it (mismatches logged and shown to the LLM), and LLM `phimlim` proposals against it are rejected |
| `final_polish`, `final_polish_factor` | false, 1.02 | make the last round a regularized polish: PHIMLIM = factor x best measurement phi (switches to regularization mode if the file has a regularization section). Its result is kept as the final parameters if measurement phi stays within PHIMACCEPT |
| `carry_forward_tol` | 1e-6 | relative tolerance for the carry-forward check (next round's base run vs previous best, phi from .rei files) |
| `archive_rounds` | true | copy each round's pestpp outputs (.iobj, .rec, .upg.csv, .rmr, .N.par, .reiN) to `log_dir/round_NNN/` |
| `archive_jacobian` | true | also archive the round's final Jacobian (`<stem>.jcb`, the source of the bundle's sensitivity sections; about 8 bytes per observation per adjustable parameter before compression) |
| `archive_compress` | true | zip earlier rounds to `round_NNN.zip` (miniz, verified before the folder is removed); the latest round stays a folder. Any zip tool opens them; Python reads members directly with `zipfile.ZipFile(...).open(name)` |
| `llm_retries`, `llm_retry_wait` | 3, 30 | retries of transient LLM failures and the first wait in seconds (doubling) |
| `ollama_keep_alive` | -1 | -1 keeps an Ollama model loaded between rounds, 0 unloads it |
| `num_ctx` | 32768 | context size for `ollama/<model>` (Ollama's own default is small and cuts long prompts silently, starting with the system prompt) |
| `temperature` | 0.1, unset (Claude) | sampling temperature; for `claude-*` models it is sent only when set, and current Claude models reject it. An OpenAI-compatible provider that refuses it gets the request again without it |
| `effort` | unset | `low`, `medium`, `high`, `xhigh` or `max` (unset uses the model's default): sent as `output_config.effort` to `claude-*` models and as `reasoning_effort` to OpenAI-compatible providers (`xhigh`/`max` become `high`; dropped if the provider refuses it); ignored for `ollama/` and `omlx/` models |
| `max_tokens` | 16384 (Claude, `ollama/`, `omlx/`), 32768 (others) | reply token cap; reasoning models spend most of it thinking. Sent to OpenAI as `max_completion_tokens`, elsewhere as `max_tokens` (renamed once if the provider asks for the other) |
| `retry_without_thinking` | true | when an `ollama/` reply hits `max_tokens` with no decision (a thinking model that never finished thinking), ask once more with thinking off |
| `prompt_budget_tokens` | 16000 | target prompt size: above it the bundle's long lists are shortened (to 20, 12, then 8 and 6 items, most important first; `<field>_omitted` counts the rest) and its field notes dropped. 0 = never shorten. The decision's `usage.prompt_compaction` records the level used |
| `prompt_sig_figs` | 4 | significant figures for bundle numbers in the prompt (6 under phi keys); 0 = as the core wrote them |
| `chars_per_token` | 2.4 | prompt size estimate for the budget (measured on JSON-heavy prompts with qwen3) |
| `prompt_cut_ratio` | 0.5 | when the provider reports fewer prompt tokens than this share of the estimated prompt size, it cut the prompt to its context window without an error (Ollama's OpenAI-compatible endpoint with its default context does): a WARNING in the log, `usage.prompt_cut` in the record, a line under `human_review_flags`, and the reason in front of an "unparseable LLM response" message; a thinking model's reply is then not asked for a second time. Whole prompts have been reported at 0.6 to 1.1 of the estimate, lowest for a small case, where the prompt is mostly the instructions' prose; a cut that keeps more than half is not seen by this check (for `ollama/` models a prompt too long for `num_ctx` is also warned about before the call). 0 = no check, for a server whose `prompt_tokens` leaves out the tokens it had cached |
| `prompt_cache` | unset | `5m` or `1h`: cache the system prompt (`claude-*`); worth it when calls come closer together than that (replays, fast rounds). Cache reads and writes are logged in `usage` |
| `work_dir`, `run_pst`, `log_dir` | pst folder, `<stem>_sup.pst`, `<work_dir>/supervisor` | |
| `scripted_decisions` | none | JSON list of decisions, one per round, used in place of the LLM (for testing a setup without LLM calls) |

The settings the core enforces on a decision (`allow_bound_value_moves`, `change_limit_min/max`, `max_splits_per_round`, `max_unfix_per_round`, `bound_change_review_above`, `max_bound_widen_factor`, the phimlim ratios and the current measurement phi) are written into each bundle as `supervisor.limits`, so the LLM sees them and `pestpp-sup validate` can check a saved decision exactly as the run did. From the bundle, `validate` and `replay` take the phimlim ratios, the current measurement phi, `max_splits_per_round` and `max_bound_widen_factor` ; the other settings are read from the config, so they have to be the ones of the run. The validator resolves names, patterns and guardrails, then applies the result to a scratch copy of the control file in the order the round will (fix, unfix, log transforms, splits, bounds, increments, hints): whatever that refuses, a split of a parameter the same decision fixes or (with `max_bound_widen_factor` 0) a bound at zero for a parameter it log-transforms, is dropped from the clean decision and listed in `rejected`, and a `noptmax` above the cap is set to it and listed in `adjusted`. The round then applies the clean decision with nothing left to refuse. Three or more core rejections of one kind for the same reason are collapsed to one line (`bounds (N parameters)` with `first`), and the core's own adjustments (a noptmax above the cap) reach the LLM as `adjusted_by_core_last_round`.

## Before each round (`pre_round_command`)

Some model inputs should follow the parameters without being parameters themselves, such as fixed
pumping that the model's own supply adjustment would compute differently for the new parameters.
`pre_round_command` runs a command of yours before each round's pestpp-glm, once the round's control
file is final and PEST++ has accepted it. It works in the work folder and answers in `{out}`:

```json
{"changed": true, "files": ["C2VSimCG_PumpRates.dat", "C2VSimCG_ElemPump.dat"], "note": "pumping regenerated"}
```

`examples/c2vsim_pumping/` holds such a command for C2VSimCG, with its setup and the check that
keeps agents on the right pumping.

`"changed": false` means nothing was done, and the round runs as without the command; the command
decides itself, round by round, whether there is anything to do. Without the setting nothing of this
happens. When the inputs changed:

- the model-input version goes up by one: `log_dir/inputs_version.txt`, `inputs_version` in each log
  entry and in `summary.json`. The files are kept in `log_dir/inputs_vNNN/`, and the work folder gets
  `inputs_version.txt`, which local agents (`pestpp-sup panther`) receive with their copy of the work
  folder;
- `inputs_version_par`, if set, gets the version in the round's control file;
- `inputs_publish_dir`, if set, receives the files and then `inputs_version.txt`;
- the round's carry-forward check is skipped (its base run is not expected to reproduce the
  previous best, so it is not a mismatch), the flat-phi count starts again, and rounds run with
  earlier inputs no longer compete for the best: `best.pst` and `best.par` come from rounds with the
  current inputs, `best_inputs/` holds those inputs, and `summary.json` gives the best phi of the
  earlier ones as `phi_best_earlier_inputs`;
- the bundle carries `inputs_changed`, and the LLM is told that phi has a new baseline.

A command that exits with an error, writes no answer, or lists a file outside the work folder stops
the run (`pre_round_command_failed`) before pestpp-glm starts; fix the cause and continue with
`--resume`, which restores the version. The command runs again when a round is repeated after a
resume, so it should give the same result when run twice. It should leave no scratch files in the
work folder: `pestpp-sup panther` copies that folder to every agent.

Agents on other machines keep their own copy of the model and receive only parameter values, so they
need the new files from somewhere. With `inputs_version_par` and a template that writes its value
into a small file, the model's run script can compare it with the `inputs_version.txt` next to its
inputs, fetch the files from (its view of) `inputs_publish_dir` when they differ, and fail the run
when it cannot get them: a stale agent then reports a failed run, not a wrong one.

## Observations to refine or remove

After each round, pestpp-sup writes `observations_review_siter_NNN.md` (pestpp-rev: a section of
each report) and a log line. A location is an observation name without its trailing `_<number>`: a
well, a gauge. Listed are the locations whose misfit the parameters cannot or should not fit, by
what they do to the estimate:

- **pulling**: barely sensitive, yet steering the parameter step (a large share of the gradient for
  little sensitivity): it biases the parameters. Refine, down-weight or remove these first.
- **floor**: barely sensitive and inert: it only adds to phi.
- **offset**: a constant misfit, the mean residual 3 times its spread or more: datum, well
  elevation, units, layer?
- **pinned**: simulated at its lowest value much of the time (dry?).
- **\***: parameters that carried much of the location's sensitivity were fixed earlier in the run;
  the table names them. A floor location without the mark may have only parameters near it that
  were fixed from the start.

A table above the list compares flagged with ok observations in each group (locations,
observations, RMS weight, RMS residual, shares of phi and of the gradient) and says whether the
weights differ between them; it is for you, not the LLM. The LLM gets the first 8 locations (about
700 tokens) and is asked to name pulling ones first in its points for your review.

Weights stay your decision, unless you set `zero_weight_locations`, e.g. `["pulling"]`: then every
observation of such a location gets weight 0 in the next control file and keeps it for the rest of
the run (`zero_weighted.json` lists them, with the round). A location can become pulling only in a
later round, and it can be a whole stream gauge: in a test on a C2VSimCG case, a gauge with 458
observations and 11% of phi was zeroed after round 1. The next round has a new baseline, as after
changed model inputs: its carry-forward check is skipped, the flat-phi count starts again, and only
rounds with the same weights compete for the best. `best.pst` has your original weights with the
best parameters; `best_zeroed.pst` is the file as the rounds ran it. With pestpp-rev, the new
control file has the zeros and your weights stay in `<case>_rev/original.pst`. Zeroing pulling
locations removes a bias; zeroing offset or floor locations hides misfit that may be a data error
you want to see.

## pestpp-rev: the review without the run

`pestpp-rev` is the LLM review of `pestpp-sup run` for those who run pestpp-glm themselves: between
two runs it asks the LLM, checks every change against the parameter table and the guardrails,
applies what passes and writes the control file for the next run. It does what a supervised round
does between its runs, with the same code.

```
pestpp-rev -new case.pst          # the decision before the first run        -> case_r0.pst
pestpp-glm case_r0.pst            # your run (or with your PANTHER agents)
pestpp-rev case_r0.pst            # the review of that run                   -> case_r1.pst
pestpp-glm case_r1.pst
pestpp-rev case_r1.pst            #                                          -> case_r2.pst, ...
```

- **Names:** the file it writes is the input's name, less a trailing `_rN`, plus `_r` and the next
  number. `-new` always gives `<base>_r0.pst`; a file without `_rN` that you ran gives
  `<base>_r1.pst`. `-o other.pst` names it yourself. A file that exists is not written again
  without `--force`, because that run has been reviewed already.
- **Settings:** `-c config.json` takes the keys of a `sup.json` (`model`, `guardrails`,
  `model_card_file`, the system text files, the limits such as `max_noptmax` and
  `max_bound_widen_factor`); without `-c`, a `rev.json` next to the control file is read if there
  is one; `--model`, `--guardrails` and `--model-card` give the three most used ones on the command
  line and win over the file. `pst` is not needed in that file: the control file is the argument.
- **What it carries from a run:** the best iterate's values, a lambda window around the accepted
  lambda, central derivatives once the run used them, NOPTMAX (yours, unless the LLM asks for
  another, capped by `max_noptmax`), and, when nothing changed the parameter set, the run's Jacobian
  as `++base_jacobian` (kept as `case_rev/base_NNN.jcb`, since your next run overwrites
  `case_rN.jcb`).
- **What it asks of pestpp-glm:** each file it writes has `++glm_rec_full_precision(true)` (the
  lambdas of the run record with their digits) and, where your file had it false,
  `++iteration_summary(true)` (no `.iobj` otherwise). Run the pestpp-glm that comes with pestpp-sup.
  A review names any output the run did not leave (`.rec`, `.jcb`, `.rei0`, `.log`) and what is
  missing without it; it refuses outputs older than the control file.
- **The report** of each review is written next to the control files as
  `REVIEW_<new file>_<date>_<time>.md` (for example `REVIEW_case_r1_2026-11-24_0712.md`) and
  printed: what was applied, refused and adjusted, with the reasons, the LLM's diagnosis, the flags
  for your review ("For your review"), the options it asked of pestpp-glm, and for `-new` the lines
  of `pestpp-sup check`.
- **Its folder** `case_rev/`, next to the control file, holds what a run's log folder holds: the
  bundles, prompts, replies and decisions, `supervisor_log.jsonl` with one line per review, the
  family structure that unfix restores from, and a copy of each report (`review_pre_run.md`,
  `review_NNN.md`). Each review gives the LLM the history of the earlier ones. A
  second `-new` in a folder with reviews needs `--force` (or another `log_dir` in the config).
- **Not in pestpp-rev:** `pre_round_command`, the final polish, the round archives and the flat-phi
  stop belong to `pestpp-sup run`, which drives the rounds. When the LLM says stop, the new file is
  still written and the report says so: you decide.

## The LLM's instructions

Each call sends a system text (the instructions, then your model card, then your guardrails'
text) and one message with the bundle: what pestpp-sup read from the control file and from
pestpp-glm's outputs. There are two sets of instructions: one for the decision before the first
model run (about 10 kB), one for the decisions after each round (about 15 kB).

A run can replace either with a file of its own: `system_prompt_pre_run_file` for the first,
`system_prompt_file` for the rounds. Make the file from the packaged text with `pestpp-sup prompt
pre_run my_pre_run.md` (or `rounds`), keep the reply format and the rules, and add what you know
of your model. The pre-run file is the place for a table of what the parameter groups are:

```markdown
## Parameter groups

| group | quantity | units | usual range | notes |
|---|---|---|---|---|
| fackh | horizontal hydraulic conductivity at pilot points | ft/day | 0.1 - 500 (clay to gravel) | values, not multipliers |
| facss | specific storage | 1/ft | 1e-7 - 1e-4 | confined layers |
| facsy | specific yield | - | 0.01 - 0.35 | |
```

(The numbers show the form; they are not advice for a model.) The same table in the model card
reaches both stages. Neither replaces the guardrails: the table is what the LLM is told, the
guardrails are what pestpp-sup enforces on every decision. A file of your own is not updated by a
new version of pestpp-sup; compare it with the packaged text when you upgrade.

## Advice from `pestpp-sup check`

Besides PEST++'s own input checks (what they refuse is printed after `PEST++ rejects it:`),
`check` reports settings that often throttle or distort an estimation:
- FACPARMAX or RELPARMAX below 5 while adjustable parameters span 100x or more;
- MAXSING below the number of adjustable parameters;
- a large MAXSING in regularization mode, which makes each iteration slow;
- parameters starting at a bound;
- RLAMBDA1 and NUMLAM, which pestpp-glm ignores;
- adjustable linear parameters whose positive bounds span 10x or more, which may be better in log
  space.

These are advice, not errors. A fixed parameter outside its bounds is a note: pestpp-glm only
warns about it.

## Continuing a run

Raise `max_rounds` in the config and run `pestpp-sup run sup.json --resume`. pestpp-sup checks that
the work folder still holds the last round's outputs, rebuilds the history and the best result, asks
the LLM about that round and continues. A run that stopped because the LLM call failed (network,
provider, an unusable reply) is continued the same way, keeping the round's model runs. A run
started without `--resume` in a folder that already has a run's log is refused.

## Replaying a decision

`pestpp-sup replay` asks a saved round again, as often as you like and with any model, to see how
much the decisions vary. `--round -1` is the decision before the first run; `--model`,
`--temperature` and `--effort` override the run's settings. Each reply is validated as the run
validated its decision, and the results are saved as `rep_000.json`, ... with a `summary.csv`. One
`--out` folder holds the replays of one model and setting; giving the same command again adds the
missing ones.

## The log folder (`log_dir`, default `supervisor/`)

For each round `NNN`:
- `bundle_siter_NNN.json`: what pestpp-sup read;
- `prompt_siter_NNN.md`: what the LLM was sent;
- `llm_reply_siter_NNN.json`: what came back;
- `llm_decision_siter_NNN.json`: the decision as read from the reply, with token use;
- `decision_siter_NNN.json`: what was applied, rejected or adjusted, and why;
- `pst_siter_NNN.pst`: the round's control file;
- `run_siter_NNN.log`: pestpp-glm's console output;
- `round_NNN.zip` or `round_NNN/`: the round's pestpp-glm outputs;
- `observations_review_siter_NNN.md` and `.json`: the observations to refine or remove.

The decision before the first run has the same files with `pre_run` in place of `siter_NNN`.
`best.pst` and `best.par` hold the best parameters over all rounds (with `zero_weight_locations`, also
`best_zeroed.pst`, and `zero_weighted.json`; `fixed_acting.json` records which locations parameters
fixed during the run acted on). `summary.json` gives the best
phi, the round that found it and the version of pestpp-sup. `supervisor_log.jsonl` has one line per
round.

The folder holds no API keys, but it does hold your parameter and observation names and your model
card.
