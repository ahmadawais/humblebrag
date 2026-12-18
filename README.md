# humblebrag

humblebrag is a command-line tool that adds up your all-time npm downloads and your GitHub stars, forks, watchers, and followers. Give it an npm user and it counts every package they maintain. Give it a package and it counts that package and its GitHub repository.

```sh
npx humblebrag ahmadawais --top 5
```

```text
  npm downloads · user ahmadawais · 2015-01-10 → 2026-12-16
  ─────────────────────────────────────────────
  TOTAL                 90,180,671
  packages                     184
  last 30 days           2,649,257
  last 365 days         26,372,794
  peak day                 156,749  (2026-06-02)

  by year
  2015          14,287
  2016          22,639
  2017          13,344
  2018          75,621
  2019         182,520
  2020         405,034
  2021       2,472,937  ███
  2022       8,658,909  ██████████
  2023      14,177,418  █████████████████
  2024      18,294,253  █████████████████████
  2025      20,123,210  ███████████████████████
  2026      25,740,499  ██████████████████████████████

  top 5 packages
      16,468,821   18.3%  clear-any-console
      16,403,616   18.2%  cli-welcome
      15,727,059   17.4%  cli-handle-error
      15,694,585   17.4%  cli-handle-unhandled
      11,780,785   13.1%  cli-check-node

  github · user ahmadawais
  ─────────────────────────────────────────────
  stars                     12,836
  forks                      1,607
  watchers                     572
  followers                  7,140
  repos                        282  (public, not forks)

  top 5 repos
                               stars     forks  watchers
  corona-cli                   1,832       180        37
  WPGulp                       1,750       285        88
  Emoji-Log                      901        71        15
  chartli                        836        51         4
  shades-of-purple-vscode        794        70        10
```

npm's daily counts start on 2015-01-10 and usually run a day or two behind today.

## Install

Run it with `npx humblebrag`, or install it globally:

```sh
npm install -g humblebrag
```

The global install adds two commands, `humblebrag` and the shorter `hb`. The examples below use `hb`.

You need Node.js 18 or newer on macOS, Linux, or Windows. The first run downloads a native binary for your platform. See [How npx runs a native binary](#how-npx-runs-a-native-binary).

## Usage

| Command | What it counts |
|---|---|
| `hb <name>` | npm downloads and GitHub stats for a user or a package |
| `hb npm <name>...` | npm downloads only |
| `hb user <name>` | npm downloads for a user, when a package has the same name |
| `hb gh <login>...` | GitHub stats only, for users or orgs |
| `hb gh <owner/repo>...` | GitHub stats only, for specific repos |
| `hb contrib <login>` | merged pull requests to public repos the user doesn't own |
| `hb onboard` | nothing; it sets up a [profile](#profiles) |

`hb npm` and `hb gh` add several names together:

```sh
hb npm react vue svelte
hb gh vuejs vitejs
```

When a name is both a package and a user, `hb <name>` picks the package. Use `hb user <name>` to get the user.

### GitHub account

For an npm user, humblebrag looks up the GitHub account with the same login. For a package, it uses the repository in the package's `package.json`. If neither is right, pass the GitHub login or repo yourself:

```sh
hb ahmadawais --gh AhmadAwais
```

User and org totals cover the public repos the account owns, without forks. GitHub follower counts cover users, not orgs.

### GitHub token

humblebrag works without a GitHub token, but GitHub then allows only 60 requests an hour, and user and org totals leave out watchers. `hb contrib` always needs a token.

humblebrag uses the first token it finds in `GITHUB_TOKEN`, `GH_TOKEN`, or the GitHub CLI. If you use the GitHub CLI, `gh auth login` is all the setup you need. humblebrag sends the token only to api.github.com.

### Reports

Save the results as a web page, as JSON, or both:

```sh
hb ahmadawais --html report.html --json report.json
```

The HTML report is one self-contained file. It charts downloads by month, by year, and as a running total, and lists every package in a table you can sort and filter. Click a package to chart it alone. The HTML report needs npm data, so `--html` doesn't work with `hb gh` or `hb contrib`.

## Profiles

A profile groups all your accounts under one name, so one command totals them. Create or update one with:

```sh
hb onboard
```

It asks for your npm users and packages, your GitHub accounts, whether to track your merged pull requests, and your social accounts. Then run `hb <profile>` to see everything, including one total audience: your followers and subscribers on every site, plus your GitHub followers.

Each `hb <profile>` run saves the day's numbers and prints what changed since the last day you ran it.

### Social accounts

humblebrag reads these public counts without logging in:

| Site | Config key | Value to enter | What it reads |
|---|---|---|---|
| X | `x` | handle | followers |
| Instagram | `instagram` | handle | followers |
| LinkedIn | `linkedin` | the name in `linkedin.com/in/<name>` | followers |
| YouTube | `youtube` | handle, such as `@AhmadAwais` | subscribers and channel views |
| Bluesky | `bluesky` | handle, such as `name.bsky.social` | followers |
| Mastodon | `mastodon` | account, such as `user@mastodon.social` | followers |
| Reddit | `reddit` | username | followers, or karma if there are none |
| Stack Overflow | `stackoverflow` | the number in your profile URL | reputation, people reached, and answers |
| Hacker News | `hackernews` | username | karma |

For any other site, such as Quora, type in your follower count and update it by running `hb onboard` again.

Several of these counts come from pages that can change without notice. When one can't be read, humblebrag prints an error and uses that site's value from your last saved run, if there is one. For X, humblebrag tries three sources before giving up: the embed timeline, the profile page, and [FxTwitter](https://github.com/FxEmbed/FxEmbed).

### Config file

`hb onboard` writes `~/.config/humblebrag/config.json`. You can also edit it by hand:

```json
{
  "profiles": {
    "ahmadawais": {
      "npm": ["~ahmadawais"],
      "github": ["ahmadawais", "CommandCodeAI"],
      "contributions": true,
      "social": {
        "x": "MrAhmadAwais",
        "linkedin": "mrahmadawais",
        "youtube": ["@AhmadAwais", "@AhmadAwaisUrdu"],
        "stackoverflow": "950111",
        "quora": 1200
      }
    }
  }
}
```

- In `npm`, a `~` before a name means an npm user. Without it, humblebrag checks for a package first, then a user.
- In `github`, put your own login first. humblebrag looks up merged pull requests for that login.
- In `social`, use a list for several accounts on one site. A plain number is a follower count you keep up to date yourself, except for `stackoverflow`, where it's your user ID.

To keep the config somewhere else, such as a dotfiles repo, give `hb onboard` that path. On macOS and Linux it links the default path to your file. You can also set `HUMBLEBRAG_CONFIG` to the path.

### Saved records

humblebrag keeps two kinds of records:

- `history-<profile>.jsonl` has one line per day with that day's totals.
- `contributions-<login>.json` has every merged pull request found so far.

They go in the same folder as the config file, or in `~/.local/share/humblebrag` if you don't have one. Set `record_dir` at the top level of the config to use another folder.

## Contributions

```sh
hb contrib ahmadawais
```

This lists the public repos that merged the user's pull requests, sorted by stars, and leaves out repos the user owns. If the name is also a profile, it leaves out repos owned by any of the profile's GitHub accounts.

Each run adds new pull requests to the saved record and keeps the old ones, even if GitHub stops returning them. Use `--no-record` to leave the record alone.

GitHub search returns at most 1,000 results per query. humblebrag searches one year at a time, so the limit applies to each year.

## Options

Put options after the names.

**What to count**

| Option | Description | Default |
|---|---|---|
| `--gh <target>` | GitHub login or `owner/repo`, when it differs from the npm name | same as the npm name |
| `--from <YYYY-MM-DD>` | first day of npm downloads to count | `2015-01-10` |
| `--to <YYYY-MM-DD>` | last day of npm downloads to count | the last day npm has published |
| `--exact` | also count downloads from before a package's first publish | off |
| `--no-profile` | ignore a profile with the same name | off |
| `--no-record` | don't update the contributions record | off |

**Output**

| Option | Description | Default |
|---|---|---|
| `--top <n>` | how many packages and repos to list | `25` |
| `--all` | list every package, repo, and contribution | off |
| `--json <file>` | write the results as JSON | off |
| `--html <file>` | write an HTML report | off |
| `-V`, `--version` | print the version; use it alone | |
| `-h`, `--help` | print the help text; use it alone | |

**Fetching and cache**

| Option | Description | Default |
|---|---|---|
| `--ttl <minutes>` | how long to reuse counts for the last 180 days | `360` |
| `--fresh` | fetch the last 180 days again now | off |
| `--no-cache` | fetch all download counts again, and don't save them | off |
| `-c <n>` | most npm download requests to run at once | `8` |
| `--rate <n>` | npm download requests per second after the first burst; `0` turns pacing off | `0.4` |
| `--burst <n>` | npm download requests to send before pacing starts | `10` |

`--exact` matters when a package reuses the name of a deleted one. By default, humblebrag leaves out the older package's downloads.

## How long it takes

The first run for a user with many packages can take a couple of minutes. The npm downloads API blocks clients that send too many requests at once, so humblebrag paces itself. Later runs reuse cached counts.

These are npm fetch times for `ahmadawais`, with 184 packages and data since 2015:

| Run | Requests | Time |
|---|---|---|
| First run, empty cache | 42 | 2 minutes |
| Again within 6 hours | 0 | 0.3 seconds |
| Again after 6 hours | 14 | 11 seconds |

A user with many scoped packages waits longer on the first run, because npm makes humblebrag request each scoped package on its own.

### If a total looks too low

npm sometimes reports zero downloads for a day and fills in the real number weeks later. humblebrag fetches the last 180 days again whenever the cached counts are more than 6 hours old, so it picks up those corrections. To pick them up right away, use `--fresh`.

humblebrag keeps counts older than 180 days for good. To fetch those again too, delete the cache and run the command again:

```sh
rm -rf ~/.cache/humblebrag
```

This removes only cached counts and the downloaded binary. Your config and records are stored elsewhere. If you set `XDG_CACHE_HOME`, the cache is in its `humblebrag` folder instead.

## How it fetches npm data

humblebrag keeps the number of requests low in five ways:

1. It asks for up to 128 packages and 365 days in one request, using npm's bulk endpoint.
2. The bulk endpoint doesn't accept scoped packages such as `@scope/name`, so it requests each of those alone, 540 days at a time.
3. It looks up each package's first publish date in the npm registry and skips the time before it.
4. It caches daily counts, so later runs only fetch the last 180 days.
5. It sends 10 requests right away, then one every 2.5 seconds. If npm still answers with a rate limit error, all requests wait before trying again.

To find a user's packages, humblebrag combines the registry's package list for that user with a search for packages they maintain.

## How npx runs a native binary

humblebrag is written in Rust. The npm package holds a small Node.js script and the SHA-256 checksum of each prebuilt binary. On the first run of each version, the script downloads the binary for your platform from the matching [GitHub release](https://github.com/ahmadawais/humblebrag/releases), verifies its checksum, and caches it. Later runs start the cached binary.

| Platform | Binary |
|---|---|
| macOS, Apple silicon | `humblebrag-darwin-arm64` |
| macOS, Intel | `humblebrag-darwin-x64` |
| Linux, x64 | `humblebrag-linux-x64` |
| Linux, arm64 | `humblebrag-linux-arm64` |
| Windows, x64 | `humblebrag-win32-x64.exe` |

The Linux binaries are static musl builds.

## Development

Build and run from source with Cargo:

```sh
cargo build --release
./target/release/humblebrag ahmadawais
```

To install your build as `humblebrag` and `hb` in `~/.local/bin`, run `scripts/install.sh`.

### Release

Releases have two steps: GitHub Actions builds the binaries, then you publish to npm.

1. Push to `main`. The release workflow builds the five binaries and creates a GitHub release with a `SHA256SUMS` file. It skips pushes that change only Markdown files, the license, `scripts/release.sh`, or the CI workflow.
2. On a Mac, run `pnpm release`. It tests and publishes every GitHub release newer than the version on npm. npm asks you to approve each publish in the browser. You need the [GitHub CLI](https://cli.github.com), logged in.

The workflow takes the major and minor version from `Cargo.toml` and picks the next free patch number. With `0.1.0` in `Cargo.toml` and `v0.1.4` released, the next release is `v0.1.5`. To start `0.2`, set the version in `Cargo.toml` to `0.2.0`.

| Command | What it does |
|---|---|
| `pnpm release` | publishes every unpublished release, oldest first |
| `pnpm release --latest` | publishes only the newest release |
| `pnpm release --dry-run` | builds and tests without publishing |

## Related

[starz](https://github.com/yyx990803/starz) counts GitHub stars, and [forkz](https://github.com/ahmadawais/forkz) counts forks.

## License

[MIT](LICENSE)
