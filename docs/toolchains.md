# Toolchains and where builds run

A build needs the repo's languages and tools installed. The loop keeps one rule: `./scripts/check.sh` is the only command that says "this change is good", and it runs the same way on a laptop and in GitHub Actions.

## What GitHub Actions installs

CI, the Claude build and the Claude fix rounds all start with the shared step `.github/actions/setup-toolchains`. It looks at the files in the repo and installs only what they call for, with caches on.

| Toolchain | Switched on by | Version comes from |
|---|---|---|
| Node | `package.json`, `.nvmrc` or `.node-version` | `.nvmrc` or `.node-version`, else the current LTS |
| pnpm | `pnpm-lock.yaml` | `packageManager` in `package.json`, else the latest |
| Yarn | `yarn.lock` | `packageManager` in `package.json` (through Corepack) |
| Bun | `bun.lock` or `bun.lockb` | the latest |
| Python | `.python-version`, `pyproject.toml`, `requirements*.txt`, `Pipfile`, `uv.lock` or `poetry.lock` | `.python-version`, else the latest 3.x |
| uv, Poetry | `uv.lock`, `poetry.lock` | the latest |
| .NET | `global.json` | `global.json` |
| Java | `.java-version`, `pom.xml` or `build.gradle` | `.java-version`, else 21 (Temurin) |
| Go | `go.mod` | `go.mod` |
| Ruby | `Gemfile` | `.ruby-version` or `.tool-versions`, else the latest |
| Rust | `Cargo.toml` | `rust-toolchain.toml`, else the runner's stable |

GitHub's runner image already has current .NET SDKs, Java, PHP with Composer, Rust, Go, Docker, the Azure CLI and the GitHub CLI. A .NET repo without `global.json`, or a PHP repo, builds with those and needs nothing here.

Pin versions with the version files. That is what keeps a laptop, CI and Claude on the same toolchain.

The step installs tools only. Installing the repo's own packages (`pnpm install`, `pip install -r requirements.txt`, `dotnet restore`) belongs in `scripts/check.sh`, because Claude's workflows may run that script, plus `cargo` and `rustup` in Rust repos, and nothing else.

### Rust

Rust needs a little more than the table says, because a Rust step is usually the slow, heavy part of a project and is often built for more than one place (natively and to WebAssembly for the browser).

- **Pin the version.** Add `rust-toolchain.toml` at the root with an exact `channel` (for example `"1.97.0"`), the `targets` you build for (for example `wasm32-unknown-unknown`), `profile = "minimal"` and `components = ["rustfmt", "clippy"]` (the minimal profile has only `rustc`, `rust-std` and `cargo`, and the `cargo fmt` and `cargo clippy` checks need the other two). rustup, which is on GitHub's runner image, installs it on first use. Bump it on purpose, in its own pull request.
- **Use a workspace.** Put a `Cargo.toml` with `[workspace]` at the root and one crate per compiled step under it, with one `Cargo.lock` and one `target/`. The next heavy step then becomes a new member, not a new build setup.
- **Put it in `scripts/check.sh`.** At least `cargo test --workspace --locked`, and the build for every target you ship (for example `cargo build --release --locked --target wasm32-unknown-unknown`). Make a failed Rust build fail the script. A site build that quietly falls back to a slower path when Rust fails will ship without it, with every check green.
- **Keep the slow code checked against the reference.** When a Rust step replaces a slower one (for example a Python model), keep the slower one as the reference and have CI compare the two over a grid of inputs.
- **Claude may run `cargo` and `rustup`.** The build and fix workflows allow them next to `./scripts/check.sh`, so Claude can run one crate's tests while it works instead of the whole script each time.
- **Caches.** The shared step caches `~/.cargo/registry`, `~/.cargo/git` and `target/`, keyed on `Cargo.lock`. A cold Rust build can take many minutes, and on a private repo every one of them is billed.

### Adding a tool that is not listed

Add a step to `.github/actions/setup-toolchains/action.yml`, so every workflow gets it at once. A pull request that changes only this file is reviewed and merged like any other. If the tool is a download, pin its version.

### Organizations that restrict actions

If the organization only allows listed actions, allow these: `actions/*`, `anthropics/claude-code-action`, `pnpm/action-setup`, `oven-sh/setup-bun` and `ruby/setup-ruby`. The last three run only in repos that use pnpm, Bun or Ruby.

## Where a build runs

There are two places Claude can build an issue. Both follow the same rules in `CLAUDE.md` and open the same kind of pull request, so the reviews, the fix rounds, the Merge gate and the merge are identical.

| | In GitHub Actions | On your computer |
|---|---|---|
| Starts when | the issue gets the `claude` label | you paste [prompts/build-locally.md](../prompts/build-locally.md) into Claude Code in the repo |
| Uses | the repo's `CLAUDE_CODE_OAUTH_TOKEN` | your own Claude sign-in |
| Toolchains | installed by the shared step | whatever your computer has |
| Good for | most issues; nothing to keep open | work that needs local tools, a VPN, a device, or a long debugging session |

Use either, or both across different issues. Never both on the same issue: when you build one locally, leave the `claude` label off until your pull request is open, so Actions does not start a second build. After the pull request opens, the reviews and fix rounds run in Actions as usual.

To run the checks locally, install the versions in the repo's version files, then run `./scripts/check.sh`. A version manager such as mise or asdf reads the same files.

### Self-hosted runners

If builds must run inside your own network, or GitHub-hosted minutes cost too much on a private repo, change `runs-on: ubuntu-latest` in the workflows to your runner's label. The shared toolchain step works there as long as the runner can download tools, or already has them.

The Claude build, fix and review jobs are the best ones to move first: they spend most of their time waiting on the model, so they need little CPU, and they make up most of a busy repo's minutes. Keep Deploy (it holds your hosting secrets) and the Merge gate (it must post even when your machine is off) on GitHub, along with macOS and Windows builds. Using a repository variable for the label, for example `runs-on: ${{ vars.CLAUDE_RUNNER || 'ubuntu-latest' }}`, lets you switch back in one step.

A self-hosted runner runs Claude with a shell, and third-party packages, on your machine, with the repo's secrets. Set it up for that:
- Private repos only, in a runner group limited to the loop's repos. Require approval for fork pull requests.
- A separate operating-system user with no access to your other services, and one fresh container per job (ephemeral just-in-time runners), so nothing one job leaves behind reaches the next.
- Outbound network only, with no access to the machine's other ports or your local network.
- An image that already has what the jobs need: Node, Python, `gh`, `jq`, browser libraries if you run Playwright, and rustup with your `rust-toolchain.toml` targets if you build Rust. Use an Ubuntu LTS base that `actions/setup-python` has prebuilt Pythons for.
- For Rust, keep the cargo registry and an sccache directory on a size-capped volume that every job mounts. A fresh container per job otherwise throws away the cache that makes Rust builds fast.
- Low priority if the machine does other work, so builds never slow it down.
