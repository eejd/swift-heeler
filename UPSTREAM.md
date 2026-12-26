# Upstream disposition of changes carried on `local`

`local` is this fork's integration branch. `main` mirrors `ZingerLittleBee/Heeler` by fast-forward only.
Each change below lives on its own topic branch, cut from the upstream release tag, and is merged into
`local` with its ancestry kept. When upstream adopts one, the next upstream release merge brings it in
and the topic is retired.

Base: `builds/0.1.29/88` (`740e462a2548c5aec5ea75038393e59b61a3d642`).

| Change | Source | Why carried | Upstream status |
| --- | --- | --- | --- |
| A live `status` event updates the terminal's `status_ms`; null clears it, and an older core that omits it keeps the last one | `topic/core-status-timestamp`, `508a3263a1d9a7c439619a167433820015d309f7` | Heeler read the time from snapshots only, so it went stale after the first live change | not submitted upstream |
| The locator looks in the standard installation directories after the SSH `PATH` | `topic/core-canonical-paths`, `c2512d34834edc29617dafd20a8bd57a6d4efcd1` | A non-interactive SSH `PATH` often lacks the directory a package manager installed `herdr-core` in, which read as not installed | not submitted upstream |

Index of related research and proposals: https://github.com/eejd/swift-heeler/issues/1
