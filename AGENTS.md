# AGENTS.md

lmgh is a Go lmcode host that turns the GitHub CLI (`gh`) into a typed, schema-checked API for LMScript. Upstream `cli/cli` is vendored in `third_party/cli` (pinned by `cli.lock`); the host, schema and tests here are lmgh's own.

## Start here

Read `durable-memory/index.md` first (60-second takeover, document map), then only the chapters relevant to your task.

## Build and test

```sh
scripts/sync-cli.sh        # fetch the pinned cli/cli checkout
go build -o build/lmgh .
./test.sh                  # build, schema parity, examples against a fake gh, refusals
```

`test.sh` needs the lmscript compiler (`LMSCRIPT_BIN` or `lmscript` on PATH).

## Rules for agents

- Do not edit `third_party/cli`; bump it with `scripts/sync-cli.sh` and `cli.lock`. The SDK pin is `sdk.lock`.
- `gh` is driven by argv only with prompts disabled; keep write operations behind the existing refusal and dry-run rules.
- Keep `schema/lmgh.dsl.json` and the Go host in parity (checked by `test.sh`).
- Update the matching `durable-memory/` chapter with any behaviour change. Markdown only, no secrets, no emoji.
- Do not edit CI (`.github/workflows/`) unless asked.
