# AGENTS.md - Templetry common pieces (public repo)

Pieces not tied to one form: units a user adopts into an existing project with `templetry add <name> <dir>`. MIT.
**`main` is live:** the official catalog points these pieces at `ref: main`, and adopted projects follow this repo through `templetry update`.

## Layout
- `renovate/`, `audit-trail-go-sqlite/`, `doppler/`, `doppler-android/`, `agent-pointers/`: one piece each, with a `piece.yml`
- `bin/check-manifests.mjs`: pieces, catalog and README agree
- `bin/registry-at-head.sh`: copy of the official registry with these pieces pinned to `$GITHUB_SHA` (default `main`)
- `.github/workflows/verify.yml`: applies each piece to a rendered project and checks the result

## Check (from CI; not run when this file was written)
```sh
node bin/check-manifests.mjs                  # Node 22 in CI; fetches the catalog from GitHub
./bin/registry-at-head.sh /tmp/registry.json  # needs curl and jq
templetry init go/cli --out <tmp-dir> --set "project_name=Verify App" --set "module_path=example.com/verify-app"
templetry add <piece> <tmp-dir> --registry /tmp/registry.json
cd <tmp-dir> && go build ./...
```
The registry copy fetches pieces from GitHub at that ref, so uncommitted or unpushed edits are not what gets tested. Per-piece targets and assertions are in `verify.yml`.

## Dependencies between repos
- Templetry/catalog must list every piece directory (`path` and `name` match); its validator reads `piece.yml` from here. One side fails until both are merged: tell the owner the order.
- `applies_to` entries are template `name`s from the catalog; none means universal.
- CI renders with the `templetry` tool (Templetry/engine) via `Templetry/.github/actions/setup-templetry@main`.
- `renovate/renovate.json` extends Templetry/renovate-config.

## Conventions
- A piece may only add files that do not exist in the project, and may touch shared files only through declared patches. Code wiring needs a socket exposed by the form.
- Each directory needs `piece.yml` with `name` and `description`, a mention as `` `dir/` `` in README, and a job in `verify.yml`.
- Same concept for another ecosystem: new directory, same `name`, disjoint `applies_to`.
- `# tpl:var` comments are template directives (see `doppler/doppler.yaml`): keep them intact; none may be left in the output.
- Files under `agent-pointers/` (including its `CLAUDE.md`) are templates shipped into user projects, not instructions for this repo.
- English in docs, comments and commit messages.
- Commits use the owner's configured git identity, with no `Co-Authored-By` or any other trailer. Commit or push only when asked.

## Do not
- Do not push to `main` or merge a pull request without the owner's approval (it reaches users).
- Do not create tags or releases.
- Never put real secrets, project names or tokens in the Doppler pieces: keep placeholders such as `my-project`.
- Do not run `doppler` against a real account to test; CI uses a stand-in script. Do not change repository settings (owner only).
