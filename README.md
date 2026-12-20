<!-- markdownlint-disable MD013-->
# lefthook

This repo contains a collection of [lefthook](https://lefthook.dev) configuration files for various languages and tools.

## Usage

In order to use any of the hooks in this repo, please do the following:

1. Install [lefthook](https://lefthook.dev).
2. In the root directory of your git repo, use `lefthook install` to create a `lefthook.yml` file.
3. Edit the file to include the hooks from this repo that you want:

    ```yaml
    remotes:
      - git_url: <https://github.com/AjayKMehta/lefthook.git>
          configs:
            - hooks/pre-commit/<hook1>
            - hooks/pre-commit/<hook2>
            - hooks/pre-push/<hook1>
    ```

    > :bulb: All the hooks are located in `hooks/<hook-type>/<hook>`.

4. Install dependencies for any hooks of interest (see next section for details).
5. Run `lefthook install` to install these hooks in your repo. You can use `lefthook check-install` and `lefthook dump` to verify that everything is installed and configured correctly.

### Overriding default values

Some hooks have `timeout` and `args` specified which you may wish to change. In order to do so, create a `lefthook-local.yml` file in your repo and specify the necessary values. For more information, see [Local config](https://lefthook.dev/usage/features/local.html).

For example, if you want to change the minimum severity for [`analyze-csharp`](hooks\pre-commit\analyze-csharp.yml) to `warn` from `error`:

```yaml
# lefthook-local.yml
pre-commit:
  parallel: true
  jobs:
    - name: analyze-csharp
      # Original value:
      # args: --severity error --verbosity normal
      args: --severity warn --verbosity normal
```

## Available Hooks

### [commit-msg](https://git-scm.com/docs/githooks#_commit_msg)

- [run-commitlint.yml](hooks\commit-msg\run-commitlint.yml): Uses `npx` to run [commitlint](https://github.com/conventional-changelog/commitlint).
- [run-typos.yml](hooks\commit-msg\run-typos.yml): Uses [typos](https://github.com/crate-ci/typos) to spellcheck commit messages. To customize behavior, [please create a config file in your repo](https://github.com/crate-ci/typos/blob/master/docs/reference.md#configuration).

### [post-checkout](https://git-scm.com/docs/githooks#_post_checkout)

- [dotnet-clean.yml](hooks/post-checkout/dotnet-clean.yml): Run `dotnet clean` after checkout.
- [uv-sync.yml](hooks/post-checkout/uv-sync.yml): Run `uv sync` after checkout.

### [post-merge](https://git-scm.com/docs/githooks#_post_merge)

- [restore-nuget.yml](hooks/post-merge/restore-nuget.yml): Restore NuGet packages if any lock file changes, unless a lock file is dirty.
- [uv-sync.yml](hooks/post-merge/uv-sync.yml): Run `uv sync` if `uv.lock` file changes.

### [pre-commit](https://git-scm.com/docs/githooks#_pre_commit)

- [analyze-csharp.yml](hooks/pre-commit/analyze-csharp.yml): This uses `dotnet format` to run analyzers on staged C# files. You need to set `ANALYZE_DOTNET` environment variable to a non-zero value to run this.
- [format-csharp.yml](hooks/pre-commit/format-csharp.yml): This uses `dotnet format` to check formatting of staged C# files.
- [lint-actions.yml](hooks/pre-commit/lint-actions.yml): This requires [actionlint](https://github.com/rhysd/actionlint) and [zizmor](https://github.com/zizmorcore/zizmor) to be installed.
- [lint-docker.yml](hooks/pre-commit/lint-docker.yml): This requires [hadolint](https://github.com/hadolint/hadolint) to be installed.
- [lint-json.yml](/hooks/pre-commit/lint-json.yml): This uses `npx` to run [jsonlint](https://github.com/prantlf/jsonlint) to lint JSON files.
- [lint-markdown.yml](hooks/pre-commit/lint-markdown.yml): This uses `npx` to run [markdownlint-cli2](https://github.com/DavidAnson/markdownlint-cli2).
- [format-r.yml](hooks/pre-commit/format-r.yml): This requires [air](https://posit-dev.github.io/air/cli.html) to be installed.
- [lint-r.yml](hooks/pre-commit/lint-r.yml): This requires [jarl](https://jarl.etiennebacher.com/) to be installed.
- [run-lintr.yml](hooks/pre-commit/run-lintr.yml): This requires R and `lintr` R package to be installed.
- [lint-toml.yml](hooks/pre-commit/lint-toml.yml): This requires [taplo](https://github.com/tamasfe/taplo) to be installed.
- [lint-vscode.yml](/hooks/pre-commit/lint-vscode.yml): This uses `npx` to run [jsonlint](https://github.com/prantlf/jsonlint). It removes duplicate keys and sorts `settings.json`. It also lints `launch.json`.
- [lint-yaml.yml](hooks/pre-commit/lint-yaml.yml): This requires [yamllint](https://yamllint.readthedocs.io/en/stable/index.html) to be installed.
- [ruff.yml](hooks/pre-commit/ruff.yml): This requires [ruff](https://github.com/astral-sh/ruff) to be installed.
- [uv-audit](hooks/pre-commit/uv-audit.yml): This calls `uv audit` on staged files.
- [uv-lock](hooks/pre-commit/uv-lock.yml): This calls `uv lock --check` if any of `uv.lock`, `uv.toml` or `pyproject.toml` are modified.
- [detect-secrets.yml](hooks/pre-commit/detect-secrets.yml): This requires [betterleaks](https://betterleaks.com/) (v2.0+) to scan staged changes for secrets.

### [pre-push](https://git-scm.com/docs/githooks#_pre_push)

- [check-dotnet.yml](hooks/pre-push/check-dotnet.yml):
  - This ensures:
    - .NET code builds
    - *if enabled*[^enabled], analyzers run without errors
    - all tests run successfully[^skip]
  - You can override the default build configuration (`Release`) by adding this to your repo's `lefthook-local.yml`:

    ```yaml
    templates:
      build_config: <New value>
    ```

  > 👉 Assumes that there is a solution file at repo root.

[^skip]: To skip running tests, set `$SKIP_TESTS` to 1.
[^enabled]: Set `$ANALYZE_DOTNET` to non-zero value.
