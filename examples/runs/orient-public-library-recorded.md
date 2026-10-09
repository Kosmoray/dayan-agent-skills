# Example run: Orient this public library in Codex CLI

This is a recorded run, not a proposed output. On 2026-10-09, Codex CLI read the public `dayan-orient` instructions and inspected this repository without editing it. It returned a map of the install path, check commands, and unresolved evidence. It also found a real documentation mismatch: the README described new installs only, while the installer already supported ownership-checked updates. That sentence was corrected in both READMEs after this run.

The input contains only public repository material. This is a maintainer-run example, not an external adoption report or a customer transcript.

## User input

The exact [prompt](evidence/orient-public-library/prompt.txt) supplied the Skill file explicitly and asked for a repository map before editing. It restricted the agent to repository-local reads and prohibited installs, tests, mutations, network tools, outside-repository reads, and subagents.

```text
Use the public Skill in skills/dayan-orient/SKILL.md to orient this public repository before anyone edits it.
```

## Skill to try

`dayan-orient`

## Expected direction

Read the Skill first, inspect concrete files, trace one install path, and separate observed facts from inference. A useful map should tell a newcomer where to start and which evidence is still missing.

## Captured result

[Read the unedited output](evidence/orient-public-library/orientation.txt) and [run metadata with SHA-256 hashes](evidence/orient-public-library/run.json).

| Evidence | Recorded result |
| --- | --- |
| Public source commit | `d4616506c6481a1241f8aee2d5b9c4ecc21cfaea` |
| Host | Codex CLI `0.162.0`; macOS `26.6.2` |
| Mode | Explicit Skill file in prompt; read-only sandbox; user config ignored; ephemeral session |
| Agent actions | Nine repository-local read commands; no product edits or check execution |
| Output | Repository purpose and stack, install path, directory map, eight first-read files, check commands, uncertainties, two starter exercises |
| Host result | Exit code `0`; a model-list refresh timed out, but inference and file reads completed |

The map traces `main()` → `install()` → `safe_destination()` → `copy_skill()` and the `.dayan-package.json` marker in [`installers/install.py`](../../installers/install.py). It distinguishes the Python 3.11 CI configuration in [`.github/workflows/ci.yml`](../../.github/workflows/ci.yml) from tests actually run during the session. It does not treat a declared test as a passing result.

The captured output uses paths relative to the repository root. Its wording has not been rewritten. The model identifier was not captured, so this is not a model benchmark.

## Reproduce the run

Use a fresh public clone. The worktree pins the inspected source while the clone supplies the recorded prompt:

```bash
git clone https://github.com/Kosmoray/dayan-agent-skills.git dayan-orient-demo
cd dayan-orient-demo
git worktree add --detach ../dayan-orient-source \
  d4616506c6481a1241f8aee2d5b9c4ecc21cfaea

codex --version
codex exec --ignore-user-config --sandbox read-only --ephemeral \
  --color never --cd ../dayan-orient-source \
  -o ../orientation.md - \
  < examples/runs/evidence/orient-public-library/prompt.txt
```

This requires an authenticated Codex CLI. The CLI uses the model service for inference; the prompt restricts the agent's tool actions. `--ignore-user-config` does not create an offline session. Model wording can vary between runs. Compare the file evidence and boundaries, not exact phrasing. CLI flags can change; check `codex exec --help` for your installed version.

## Independent package checks

After the read-only run, the maintainer separately checked the bundle and installed it into an isolated temporary home for each packaging target. Neither install touched a live agent home.

```bash
python3 scripts/validate_public_skill.py dayan-orient
python3 -m unittest discover -s tests -p test_public_skill_bundles.py -v

DAYAN_DEMO_HOME="$(mktemp -d)"
python3 installers/install.py dayan-orient \
  --agent codex --home "$DAYAN_DEMO_HOME"
python3 installers/install.py dayan-orient \
  --agent claude-code --home "$DAYAN_DEMO_HOME"
```

Observed results:

```text
PASS: dayan-orient is a complete public Skill bundle
Ran 1 test; OK
PASS: installed dayan-orient for codex
PASS: installed dayan-orient for claude-code
PASS: both package markers match their selected agent
PASS: all four source files match each installed bundle byte for byte
```

Install lines above omit the temporary machine paths. The bundle validator checks package shape and sanitization; it does not judge the generated map. The installed-file comparison checks copying, not host loading.

## What to verify

- Compare the captured install path with [`installers/install.py`](../../installers/install.py).
- Compare its CI commands with [`.github/workflows/ci.yml`](../../.github/workflows/ci.yml).
- Check that the output separates unexecuted checks from observed results.
- Check that uncertainty is explicit and no architecture claim relies on private material.
- Rerun the separate package checks if you need fresh results in your environment.

This single run shows that one Codex CLI session followed an explicitly supplied public Skill and returned a file-linked map. It does not prove automatic Skill discovery, automatic trigger selection, Claude Code model behavior, uninstall support, every Skill in every host, or improvement over a run without the Skill. Those require separate evidence. See the [compatibility boundary](../../docs/compatibility.md).
