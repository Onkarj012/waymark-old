# After v0.4.0

- Status: proposed on December 29, 2026. Nothing here is built.
- Replaces the order of R5 to R9 in the
  [public release roadmap](public-release-roadmap.md). Its product limits and
  security rules still apply.
- Sources: separate rankings from `gpt-6.1-sol` and Gemini Neon, and the
  defects found while testing the release.

The release review found that Waymark's gaps were in places nobody had run it:
macOS, Docker, and a skill the user had edited. So v0.4.x tests the promises
already made, and v0.5.0 adds features.

## v0.4.x: prove what we already promise

| # | Work | Why | Done when |
|---|---|---|---|
| 1 | Test login grants and conflict-checked updates against real local D1 | The test database runs one statement at a time, so it cannot show a race. This guards tokens. | Parallel polls for one grant return exactly one token, a failed batch leaves no partial rows, and CI runs both tests |
| 2 | Run the CLI on Windows in CI | We ship Windows binaries nobody has run. | `login`, `create`, `pull` and `skill install` pass on Windows, or the docs name what does not |
| 3 | Make the gate scripts portable and run them in CI | They need GNU `stat` and `timeout`, so on a Mac they run only with stand-ins. | Smoke, Workers and upgrade gates pass on Linux and macOS without edits |
| 4 | Warn when a page outlives its assets | A permanent page loses its images when their TTL ends. | `create` and `update` name each asset on the same instance that expires before the page |
| 5 | `waymark server token create` for the Go server | CI and Docker users cannot approve a device without a browser. Already agreed as D12. | It writes a scoped, expiring token to the local database and opens no network route |

Do 1 first. If it finds a race, fix that before anything else.

## v0.5.0: publish a folder, update it safely

| # | Work | Why | Done when |
|---|---|---|---|
| 6 | `waymark create --bundle page.html` | Publishing images means uploading, copying URLs and editing HTML. The demo needs a 466-line script for this. | It uploads local files the page references with the page's TTL, rewrites the links, and deletes its uploads if publishing fails. The demo script uses it. |
| 7 | A source file that remembers its page | Updating from a second machine means copying a timestamp by hand. | `waymark publish` creates or updates from that file, and stops if the page changed elsewhere |

Build 6 before 7, because 7 has to record the assets that 6 uploads. Item 4
stays useful for pages published without a bundle.

## Waiting for a reason

- **History and restore (R7).** The judges disagreed. Sol wants it in v0.5.0
  to recover from a bad update. Neon would cut it, because sources live in Git
  and D1 storage is limited. Decision: wait. Item 7 prevents most accidental
  overwrites. Build it when someone loses work that item 7 would not have saved.
- **Search in the owner page (R8).** Build it when `waymark list` stops being enough.
- **Guided `waymark init` (R5).** Build it if new users get stuck in the Workers guide.

## Cut

- **Starter templates (R9).** Both judges cut these. The agent designs the page.
- **Built-in screenshots.** The skill already has a headless Chrome recipe.

## What would change this order

- A report of lost data or a leaked token goes first.
- If the first ten outside issues are mostly about setup, move R5 ahead of item 6.
- If real D1 fails item 1, hold v0.5.0 until it is fixed.
