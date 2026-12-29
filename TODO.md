# TODO

## Where we stopped

- Nothing in progress. `main` at `1986c2d` (PR #17), deployed on Render and
  live; https://developers.gods.academy/loic-truchot/projects/haiku-generator/
  serves it through the hub.

## Later

- The default branch was renamed `master` → `main` on 2026-12-29. Two places still say
  `master`, outside this repo's reach:
  - Render: the static site `haiku-generator` and its Blueprint still track `master`. Switch
    both to `main` in the Render dashboard, or no push deploys any more. The live page is
    unaffected until then.
  - qol-mini: the `qa-pr` skill is rendered with the answer `DEFAULT_BRANCH=master`
    (`.claude/qol-mini.lock.json`). Re-render it with `main`.
- Delete the 4 merged remote branches (owner's action, auto mode refuses it):
  `git push origin --delete chore/modernize feat/ontology fix/lockfile-pnpm-12 fix/render-build-rustup-home`.
- Tag `v0.1.0`: the page is live behind the hub.
- Words that can never be drawn, as "raie" could not: "bigarré" (id of
  "hâlé") and "doux" (id of "paisible"); `AdjId::Grand` and
  `AdjId::Diaphane` have no row. Each fix adds lines to the goldens: owner's
  call → skill `haiku-grammar-data`.
- `src/haiku.rs`: a line found at the 10,001st try is replaced by the error
  line but its words are already blacklisted. Pinned by a test, not fixed.
- `.vscode/launch.json` still debugs the binary of 2020; harmless.
- Skills that would serve other repos, once a second one needs them
  (qol-mini's entry rule): `changelog-upgrade`, `characterization-tests`,
  `render-subpath-deploy`.
