# Contributing

## Setup

You need Ruby 3.3 or newer. [mise](https://mise.jdx.dev) installs the Ruby version that CI uses for lint and publishing, and actionlint, shellcheck and zizmor in the versions of CI.

For the git hooks you also need [qlty](https://docs.qlty.sh/cli/quickstart) and [jq](https://jqlang.org/download/).

```sh
bundle install
mise run hooks
bundle exec rake    # default task: RuboCop, then RSpec
```

`mise run hooks` installs the pre-commit hook from `.githooks` as a symlink into the git hooks directory shared by all worktrees. Run it again in the main checkout after a hook was added. Don't set `core.hooksPath`. The pre-commit hook runs the fast checks of CI: RuboCop, `qlty check --all` and the qlty smells that are new against `origin/main`. When the commit changes `.github/` or `mise.toml`, it also runs actionlint (with shellcheck) and zizmor (offline) in the versions of `mise.toml`. The tests are not part of a hook; run them as described below.

Development gems in `Gemfile` are pinned to exact versions.

## Tests and lint

```sh
bundle exec rubocop                                     # lint only (CI runs this on the Ruby of mise.toml)
bundle exec rspec                                       # tests only (CI matrix: Ruby 3.3, 3.4, 4.0)
bundle exec rspec spec/hostlist_expression_spec.rb:42   # single example by line
bundle exec rspec -e "numeric from 1 to 99"             # single example by name
qlty smells --all                                       # code smells (config in .qlty/qlty.toml)
```

Specs run in random order with warnings enabled (`spec/spec_helper.rb`).

CI requires 100% line and branch coverage. The minimum is only enforced when the `CI` environment variable is set, so that a single example doesn't fail locally. To check it locally:

```sh
CI=1 bundle exec rake
```

The `qlty` CI job fails a pull request that introduces new code smells compared to main. RuboCop's metrics cops and the qlty smell check apply to the library too: keep each method small instead of adding exclusions.

## Project rules

- The minimum Ruby version is 3.3, set in the gemspec and as `TargetRubyVersion` in `.rubocop.yml`.
- The gemspec's `s.files` lists only `lib/hostlist_expression.rb`. Add any new file under `lib/` there too.
- If you change the dependencies of the gemspec, run `bundle lock` and commit `Gemfile.lock`.
- Don't bump the version by hand. release-please bumps `s.version` in the gemspec and writes `CHANGELOG.md`.
- Keep the README in step with the behavior of the library.

## CI

`.github/workflows/test.yml`: every job waits for the `Queue` job (boarding-gate) and fails if it failed, so nothing runs in parallel while another run holds the turn. On pull requests, `Lint` and the test matrix only run if the `changes` job (`dorny/paths-filter`) found a changed code or build file. When the code starts depending on another file, add it to that filter, or the checks silently skip. Pushes to main always run the tests. The Ruby version for lint and publishing is pinned only in `mise.toml` (`ruby/setup-ruby` reads it from there); the test matrix lists the supported versions.

CodeQL (`.github/workflows/codeql.yml`) runs from the Test workflow, one analysis per language, each only when its `codeql-<language>` filter matches. The `required` job covers it: a skipped analysis passes, and an analysis fails on an open alert of severity `error` or of security severity high or above. Fix such an alert, or dismiss a false positive on GitHub with its reason (for example "used in tests"): a dismissed alert no longer blocks.

## Commits

Commit messages and pull request titles follow [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` and `fix:` only for changes to the shipped library.
- `chore:` for tooling, CI and dev dependencies.
- `build(deps):` for updates of runtime dependencies.
- `docs:` for documentation.

Pull requests are squash merged with their title as commit message, which `.github/workflows/pr-conventional-title.yml` checks. release-please derives the version from these titles.

## Releases

release-please (`release-type: ruby`) opens a release pull request with the new version and changelog. Tags are prefixed with `v`. release-please updates the gem version in the `PATH` section of `Gemfile.lock` but not in `CHECKSUMS`, which frozen-mode `bundle install` rejects, so `release-please.yml` runs `bundle lock` on the release branch. `automerge-schedule.yml` enables auto-merge on the open release pull request every Monday at 09:00 UTC. Publishing a GitHub release starts `publish.yml`, which pushes the gem to RubyGems with trusted publishing (OIDC, environment `rubygems`, no API key).
