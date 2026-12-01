# pestpp-sup release notes

The full notes of each beta: what is new, what to know when upgrading, and what was tested where.
Commit hashes refer to the development repository.

## v0.4.0-beta.11

A second program, `pestpp-rev`, for those who run pestpp-glm themselves and want only the review; a
command of yours that may rewrite model inputs between rounds (`pre_round_command`); a review of the
observations after each round; and a setting that sets the weights of flagged observations to 0
(`zero_weight_locations`). The observations review is on in every run: it adds files to the log
folder, a section to each report, and a short field to the LLM's bundle, so the LLM's decisions can
differ from v0.4.0-beta.10's. Everything else is used only when asked for. The pestpp-glm is the same
(PEST++ fork, `local-combined` at `3fa69a6d`).

- **`pre_round_command`**, a new setting: a command that runs before each round's pestpp-glm, on the
  round's final control file, and may rewrite model inputs, for example fixed pumping recomputed for
  the current parameters with the model's own supply adjustment. It answers
  `{"changed": ..., "files": [...], "note": ...}`; see "Before each round" in the README.
  - When it changed inputs, the round's carry-forward check is skipped (phi has a new baseline, and
    the log and the LLM are told so), the flat-phi count starts again, and only rounds run with the
    current inputs compete for the best (`best_inputs/` holds those inputs;
    `phi_best_earlier_inputs` in `summary.json`).
  - `inputs_version_par` (a fixed parameter that carries the input version into each model run) and
    `inputs_publish_dir` (a folder that receives the changed files for agents on other machines)
    let model runs check that their inputs are the right ones.
  - A command that fails stops the run before pestpp-glm (`pre_round_command_failed`); `--resume`
    continues it.
  - New in the log folder: `hook_siter_NNN.json` / `.log`, `inputs_vNNN/`, `best_inputs/`,
    `inputs_version.txt`; new keys in the log, `summary.json` and the bundle, only with the setting.
- **`examples/c2vsim_pumping/`**, new: a worked example of `pre_round_command` for any model with
  inputs that must be re-derived from the current parameters between rounds, rather than held fixed
  or calibrated: inputs computed once for one parameter set and stale as the parameters move.
  It has the three pieces such a hook needs:
  - a rule for when to regenerate (here: when phi has moved 1% or more since the last time);
  - the regeneration itself, written into the work folder with a report of the files changed;
  - a model-run check that keeps agents on other machines on the current version of those files.

  The demonstration is C2VSimCG's fixed ("specified") pumping, recomputed with the model's own
  supply adjustment: one KOPTDV=10 run on the original pumping files, then fixed pumping with damped
  corrections, about 30 minutes. Its README says what to change for another model.
- **`pestpp-rev`**, a second program in the archive: the review of `pestpp-sup run` without the run.
  `pestpp-rev -new case.pst` makes the decision before the first run and writes `case_r0.pst`; after
  your pestpp-glm run of `case_rN.pst`, `pestpp-rev case_rN.pst` reviews it and writes
  `case_r{N+1}.pst`, with the decision applied and pestpp-glm's state carried forward. The report of
  each review is written next to the control files as `REVIEW_<new file>_<date>_<time>.md`. See
  "pestpp-rev" in the README. It uses the same code as `pestpp-sup run`: the review steps of the
  round loop are now functions that both call.

- **Observations to refine or remove**, new after each round: locations the parameters cannot or should
  not fit, sorted by what they do to the estimate. **pulling** locations (barely sensitive yet steering
  the parameter step) bias it; **floor** locations only add to phi; **offset** and **pinned** ones
  point to data or structure. Written to `observations_review_siter_NNN.md` (pestpp-rev: a section of
  each report), with a log line; the first 8 go to the LLM as `observations_to_review` (about 700
  tokens). On run 8's round 4 it found 69 locations with 25.7% of phi: two pulling head wells with constant offsets of 280 and
  476 ft, about 20 more with offsets of 160-300 ft (datum or well elevation?), and the rest inert.

- **Flagged against ok observations, by group**, at the top of the observations review: locations,
  observations, RMS weight, RMS residual, shares of phi and of the gradient, and whether the weights
  differ. In the report only, not in the LLM prompt. For the short C2VSimCG case: 7% of the
  observations, weighted as the others in their groups, carry 46% of phi and 15% of the gradient.
- **`*` in the observations review**: a location that was sensitive to parameters a decision has
  fixed since is marked, with their names and share, from the Jacobian of the round that fixed them.
- **`zero_weight_locations`**, a new setting (off unless set): weight 0, for the rest of the run, for
  every observation of a location with one of the flags you list (e.g. `["pulling"]`). The next
  round gets a new baseline as after changed model inputs; `best.pst` keeps your original weights
  (`best_zeroed.pst` as the rounds ran it). A location can become pulling in a later round, when
  fixed parameters or zeroed locations change the step: in the test below the stream gauge `wbr`
  (458 observations, 11% of phi) was floor in round 0, pulling in round 1, and zeroed from round 2.
  `["pulling"]` can therefore remove a whole gauge; the log and the review name each one zeroed.

- **`examples/freyberg/prepare_freyberg.py`, fixed on macOS and Linux** (in the development
  repository, not in the archives): the `python` it gives the
  agents (`sup_bin/python`) is now a two-line script that runs the interpreter by its full path,
  not a symlink to it. A venv's python started through a link elsewhere does not find its
  `pyvenv.cfg` and runs as the base interpreter, without the venv's packages, so every model run
  failed ("No module named pandas"); a copy of the work folder also held the binary, not the link.
  Windows was not affected (it uses the interpreter's own folder). Checked on macOS and Linux with a
  venv's python: the wrapper is written and a Freyberg model run through it succeeds.

To know when upgrading:

- Without `pre_round_command` and `zero_weight_locations`, a run's control files and stopping rules
  are as in v0.4.0-beta.10. The LLM now also sees the observations review (the first 8 locations,
  about 700 tokens), so its decisions can differ.
- **macOS with an outbound firewall** (Little Snitch, LuLu): each new build of `pestpp-sup` or
  `pestpp-rev` is a new program to it, and its first connection to the LLM provider waits for your
  approval. The program sees that as a timeout ("Failed to connect ... Timeout was reached") and,
  after its retries, stops. Allow the program's connection when the firewall asks.

Known issue (pestpp-glm, also in v0.4.0-beta.10): in one long run the PANTHER master stopped reading
its agents in the middle of a Jacobian, at the moment two remote agents dropped their connection, and
spun at full CPU without progress (its `.rmr` file stopped growing while all agents were idle). Its
stack showed a receive loop that does not give up. Ending the master (`kill` its pid) lets pestpp-sup
read the round's completed iterations and go on; only that iteration's runs are lost. If a round's
`.rmr` file stops growing for much longer than a few model runs take, check the master's CPU.

Tested (completed before the tag):
- **macOS (arm64), at `47c2514`:**
  - test suites: `test_core` 384, `test_validate` 248, `test_prompt` 198, `test_transport` 136,
    `test_run` 322, `test_rev` 56, `test_process` 134;
  - ctest 9 of 9 (the `version` test fails from the VERSION change until the tag, as it is meant
    to), pytest 16.
- **Windows (MSVC 19.44, static runtime) and WSL (Ubuntu 24.04, gcc 13.3), at `9d9e7e3`, as reported
  from that machine:**
  - built from a fresh clone, against PEST++ `3fa69a6d`, no warnings;
  - ctest 9 of 9 (`version` failing until the tag, as on macOS), pytest 16;
  - the suites as on macOS, except on Windows `test_run` 324 (its Windows-only checks) and
    `test_process` 70 (its Windows tests in place of the POSIX ones), the same as at `28cf279`;
  - at `28cf279`: pestpp-rev's file-time check and output names behave the same on NTFS and ext4.
- **The hosted OpenAI-compatible route, first real calls by the C++ core** (`deepseek/deepseek-v4-pro`):
  - macOS, at `47c2514`: one `pestpp-sup ask` on a Freyberg round bundle, 11,512 prompt and 14,461
    reply tokens (mostly reasoning), 179 s, temperature accepted, the decision parsed and validated;
  - Windows, at `9d9e7e3`: a pestpp-sup run on Freyberg (4 local agents), the pre-run decision and
    round 0's, 57 and 61 s, both parsed and applied; the LLM stopped the run after round 0 (phi
    below the noise reference).
- **Windows, `pre_round_command`, at `9d9e7e3`:** in that run the command (a Python script) ran
  before round 0 and answered "unchanged"; a second run, with scripted decisions so that round 1
  ran without LLM calls, had it change an input file before round 1: input version 1, the
  carry-forward check skipped, the best counted only from round 1 (`phi_best_earlier_inputs` for
  round 0), `inputs_v001/` and `best_inputs/` written, a normal end. No location was pulling in
  these Freyberg runs, so zeroing ran on macOS only (above).
- **WSL, a pestpp-rev cycle at `9d9e7e3`** with `ollama/qwen3:32b` on another machine: `-new` (136 s),
  a PANTHER run of `case_r0.pst` (4 agents, 2,428 runs, none failed, phi 1421.9 to 6.22), the
  review (379 s) with its observations section, and `case_r1.pst` accepted by `pestpp-sup check`.
  The first try of that run failed every model run: the `prepare_freyberg.py` fault above.
- **pre_round_command, real runs:**
  - The short C2VSimCG case, 2 rounds, 8 local agents, with a forced regeneration before round 1:
    - 28 minutes, mismatch to the supply-adjusted pumping 0.19%, the wells' columns unchanged;
    - every agent on the new version, 59 model runs, none failed;
    - the carry-forward check skipped, not a mismatch.
  - Run 8, the long C2VSimCG run with Opus (384 adjustable parameters at the start; 10 local agents,
    and 6 agents in Windows and WSL on another machine), built from `52de6b5`:
    - 12 rounds to `max_rounds`, 22,173 model runs, none failed;
    - pumping regenerated 7 times (before rounds 2 to 8, input versions 1 to 7), about 25 minutes
      each; skipped before rounds 9 to 11, when phi had moved less than 1%;
    - the remote agents fetched each version after checking every file against the manifest. They
      left in the middle of round 7 (that machine shut down) and rejoined in round 8 on version 7;
      the master went on with the local agents, without a hang;
    - phi 2.333e9 to 1.607e9 (31.1%), against 1.639e9 for run 7 with the pumping fixed throughout
      (22,086 runs); the pumping differs, so the two are not strictly comparable;
    - one PANTHER master hang, in round 2 (the known issue above), ended by hand.
- **pestpp-rev, real reviews on the short C2VSimCG case with Opus:**
  - `-new`;
  - a pestpp-glm run with 4 local agents;
  - its review: `case_r1.pst` accepted by PEST++, all starting values those of the best iterate;
  - the observations review in the report (74 locations, 46.3% of phi, 3 pulling; the LLM named the
    pulling ones first), with the ok-against-flagged table matching a separate computation;
  - `zero_weight_locations: ["pulling"]`: 68 observations of the three pulling locations set to 0
    and nothing else; PEST++ accepted the file.
- **pestpp-sup at `47c2514`, a real run of the short C2VSimCG case** (Opus, 10 local agents, 3 rounds,
  `zero_weight_locations: ["pulling"]`):
  - the pre-run decision and 3 rounds through the restructured round loop, to `max_rounds`;
  - the observations review each round (75, 66 and 90 locations); the LLM named the pulling ones
    first;
  - 3 wells zeroed after round 0 (68 observations) and `wbr` after round 1 (458); rounds 1 and 2
    skipped the carry-forward check ("observation weights set to 0 before this round") and only
    round 2 counted for the best;
  - `best.pst` with weights identical to the original control file, `best_zeroed.pst` with the 526
    observations at 0 and nothing else changed;
  - the `*` mark on locations whose sensitivity came from leakances fixed in earlier rounds.

Not tested: a pestpp-sup run on Linux, a pestpp-rev review on Windows, `zero_weight_locations` on
Windows or Linux, and hosted OpenAI-compatible providers other than DeepSeek.
