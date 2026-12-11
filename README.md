# ToDesktop Upload Action

Uploads prebuilt desktop apps from GitHub Actions to ToDesktop for code signing,
notarization, packaging, smoke testing, and release. Every job in a workflow run
contributes to the same build, so matrix and per-platform jobs work out of the
box.

```yaml
permissions:
  id-token: write # lets ToDesktop verify this job's identity
  contents: read

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - run: ./build.sh # your unsigned build; ToDesktop signs it
      - uses: ToDesktop/upload-action@v1
        with:
          # Use the tag name (e.g. v1.2.3) as the version; other runs fall back to todesktop.config.ts.
          version: ${{ github.ref_type == 'tag' && github.ref_name || '' }}
```

The action reads `todesktop.config.ts` (or `todesktop.config.json`) from the
working directory, validates each configured app present on the runner, runs the
`prepareApp` hook on a copy, and uploads it. Authentication uses GitHub OIDC, so
no secrets are required—just connect your repository in the ToDesktop dashboard
and trust the branches or tags allowed to upload.

## Waiting for build results

By default, the upload step finishes as soon as the apps are uploaded while
ToDesktop signs, packages, and smoke-tests the build asynchronously. To report
the final result directly in the workflow run, add a final job with
`wait: only`. It uploads nothing, needs no checkout, and authenticates with the
job's OIDC token:

```yaml
report: # waits for the test build result and fails with the reason if it does not pass
  needs: release # all jobs that upload
  if: ${{ github.ref == 'refs/heads/todesktop-test' }}
  runs-on: ubuntu-latest
  permissions:
    id-token: write
    pull-requests: write # allows posting the result as a pull request comment
  steps:
    - uses: ToDesktop/upload-action@v1
      with:
        wait: only
        app: your-app-id
```

The `if` condition limits reporting to test builds (`test: true`) pushed to
`todesktop-test`. Remove it to wait on every workflow run.

The job logs status updates as they change (uploads, platform builds, smoke test
machines) and writes the final result to the job log and summary:

| Result                                   | Job outcome                                          |
| ---------------------------------------- | ---------------------------------------------------- |
| Build passed its smoke test              | Passes                                               |
| Build or smoke test failed               | Fails with the error annotated on the run            |
| Built, but no smoke test ran             | Passes with a warning explaining why                 |
| Timed out after `wait-timeout` minutes   | Fails; build is still running (re-run job to resume) |
| Server does not support result reporting | Passes with a warning                                |

Anyone who can read the workflow run can see the result—so coding agents with
repository access don't need a ToDesktop sign-in to diagnose a failed test
build.

A failed smoke test report includes the failing step, which version was running,
and the tail of the app's output. Because public repository logs are public, app
output is printed by default only in private repositories (controlled by
`details`).

If your workflow uploads everything from a single job, you can use `wait: true`
on the upload step instead of adding a separate job.

### Pull request comments

When a build reaches a final state, the job also posts a summary comment on any
open pull request whose head commit matches the workflow run. The comment shows
the build status, a per-machine smoke test table, failure details, and links to
the build in ToDesktop and the workflow log. Each app maintains a single comment
that is updated automatically on subsequent runs. Runs whose commit is not the
head of an open pull request do not post a comment.

Posting comments uses the job's GitHub token (`github-token`), which requires:

```yaml
permissions:
  id-token: write
  pull-requests: write
```

Comment failures never affect the job's exit code. If the permission is missing,
no open pull request matches the commit, or the pull request comes from a fork,
the action logs a single line explaining why the comment was skipped. Timed-out
waits never post a comment. Set `comment: false` to disable pull request
comments.

App-generated text (failure messages and app output) is always wrapped in code
blocks so GitHub does not trigger `@mentions`, render HTML, or auto-link URLs.
App output is included only when `details` allows it in the log.

## Inputs

| Input          | Default                              | Description                                                                                                                                      |
| -------------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `version`      | config value, or macOS app version   | Release version; a leading `v` is stripped automatically.                                                                                        |
| `test`         | `false`                              | Set to `true` for a test build (built, signed, and smoke-tested, never released). Must match across all jobs in a run. Defaults to `0.0.0-test`. |
| `config`       | `todesktop.config.ts` in working dir | Path to the config file.                                                                                                                         |
| `wait`         | `false`                              | `true` uploads then waits for the build result. `only` skips uploading and waits for this workflow run's build result.                           |
| `wait-timeout` | `90`                                 | Maximum minutes to wait. Timing out fails the job while the build continues; re-run the job to resume waiting.                                   |
| `app`          | read from config                     | App ID, used with `wait: only` in jobs without a checkout.                                                                                       |
| `details`      | `auto`                               | Whether to print failed app output: `auto` (private repos only), `true`, or `false`.                                                             |
| `comment`      | `true`                               | When waiting, set to `false` to disable posting results as a pull request comment. Requires `pull-requests: write`.                              |
| `github-token` | `${{ github.token }}`                | Token used to post pull request comments. Not used for anything else, and unused when `wait` is `false`.                                         |
| `url`          | `https://updates.todesktop.com`      | Upload host URL. Leave unset unless instructed otherwise by ToDesktop.                                                                           |

`@v1` tracks the latest 1.x release. Pin a specific tag (`v1.2.3`) or commit SHA
if you prefer immutable versions.
