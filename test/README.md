# Saci tests Saci

The plans in [`plans/`](plans/) are Saci test plans for Saci itself: one
Saci runs them, with a real model, against a second Saci.

| Plan | Checks | Needs the Saci under test |
| --- | --- | --- |
| [`cli-authoring.md`](plans/cli-authoring.md) | `saci --version` and `--help`, `saci new test-plan`, and the plan validation `saci run` does before contacting a backend. | No |
| [`backend-api.md`](plans/backend-api.md) | The REST API with `curl`: health, error bodies, the environment and policy catalog, query and plan validation, idempotent submission, a passing run's events, plan and report, and cancellation. | Yes |
| [`cli-runs.md`](plans/cli-runs.md) | The command line against a backend: passing, failing and cancelled runs, reports, statuses, idempotency and the documented exit codes. | Yes |

The plans run in the Saci worker image, which has `saci`, `curl` and
`jq`, so they test the `saci` built into that image. Each plan works in its
own temporary directory and removes it at the end.

## The Saci under test

[`start-under-test.sh`](start-under-test.sh) starts a backend on
`127.0.0.1:18080` with the walkthrough's scripted model and orders service
([examples/walkthrough](../examples/walkthrough)), so its runs behave the
same way every time and need no API key:

```sh
cargo build --package saci-cli --package saci-testkit
make image
test/start-under-test.sh
```

It stays in the foreground until Ctrl-C. Its workers use the host network,
so it needs Linux.

## Running the plans

In another terminal, start the Saci that runs the plans with
[`saci.yaml`](saci.yaml) (set `llm.model` first) and submit them to its
`saci-under-test` environment:

```sh
export PATH=$PWD/target/debug:$PATH
export SACI_LLM_API_KEY=...        # your model provider's key
(cd test && saci backend start --config saci.yaml) &
saci run test/plans/cli-authoring.md --environment saci-under-test --follow
saci run test/plans/backend-api.md --environment saci-under-test --follow
saci run test/plans/cli-runs.md --environment saci-under-test --follow
```

A coding agent can do these steps with the `saci-run-test-plan` skill
([command line](../docs/reference/cli.md#saci-skill)). Tell it to start the backend
from `test/` with `saci.yaml`, and to use the `saci-under-test`
environment. Start the Saci under test yourself first.

`saci.yaml`'s default policy continues after a failed test, so one failure
does not hide the others. Run the plans one at a time: `backend-api.md`
and `cli-runs.md` both submit runs to the Saci under test and look at its
newest runs.

## Authentication

The plans send a client token when the environment gives them the secret
`UNDER_TEST_TOKEN`. `backend-api.md` sends it with `curl`, and
`cli-runs.md` copies it to `SACI_TOKEN` for `saci`. Without
`UNDER_TEST_TOKEN`, the plans send no token, which is correct for a
backend without `backend.auth`, such as the one `start-under-test.sh`
starts.

To test a backend that sets `backend.auth`, add the secret to the
`saci-under-test` environment of [`saci.yaml`](saci.yaml). For example,
to let one backend run the plans and also be the backend under test:

```yaml
backend:
  listen: 127.0.0.1:8080
  worker_url: http://127.0.0.1:8080
  auth:
    token_env: SACI_TOKEN

environments:
  saci-under-test:
    parameters:
      UNDER_TEST_URL: http://127.0.0.1:8080
      UNDER_TEST_ENVIRONMENT: saci-under-test
      SERVICE_URL: http://127.0.0.1:18081
    secrets:
      UNDER_TEST_TOKEN: { env: SACI_TOKEN }

policies:
  # The runs that the plans submit stop at their first failure, as the
  # walkthrough's default policy does. cli-runs.md test 2.2 checks this.
  default:
    on_failure: stop
  # The plans themselves continue after a failed test.
  keep-going:
    on_failure: continue
```

Then set `SACI_TOKEN` before you start the backend. `saci run` on the
host reads the same variable. Run each plan with `--policy keep-going`,
for example
`saci run test/plans/cli-runs.md --environment saci-under-test --policy keep-going --follow`.
The runs that the plans submit use the `default` policy. They also use
the `saci-under-test` environment, so they need `SERVICE_URL`. Start the
walkthrough orders service on `127.0.0.1:18081` (`start-under-test.sh`
starts it).

## Running every plan with one command

[`run-self-tests.sh`](run-self-tests.sh) does all the steps above: it
starts the Saci under test and the Saci that runs the plans, runs each
plan in turn and writes the reports. It exits 0 when every plan passed and
1 otherwise.

```sh
cargo build --package saci-cli --package saci-testkit
make image
export TYPESAFE_API_KEY=...        # the TypeSafe judge
export SACI_LLM_API_KEY=...        # optional: your model provider's key
test/run-self-tests.sh
```

Every command in the plans is a `run` block. When `TYPESAFE_API_KEY` is
set, the script adds a TypeSafe
[judge](../docs/reference/configuration.md#judge), which can pass a unit
without a model request. What happens to a unit that the judge does not
pass depends on `SACI_LLM_API_KEY`:

- When `SACI_LLM_API_KEY` is set, the model in [`saci.yaml`](saci.yaml)
  assesses the unit. To use a different model, set `SACI_LLM_BASE_URL` and
  `SACI_LLM_MODEL`.
- When `SACI_LLM_API_KEY` is not set (judge only), the script points
  `llm` at a scripted model that has no answers. The unit ends `error`,
  and its reason says that the playbook has no entry for the unit.

The script prints the folder with the reports (`reports/`) and the logs.
For a plan that does not pass, it also prints the output of each unit
that did not pass and the judge lines of the worker log, which give the
probabilities of the judge.
For the other settings, see the comment at the start of the script.

## Running the plans in CI

The [`Self-test`](../.github/workflows/self-test.yml) workflow runs
`run-self-tests.sh` on each pull request and on each push to `main`. You
can also start it by hand (`workflow_dispatch`). It builds the worker
image, runs every plan and uploads the reports and logs as the
`self-test-reports` artifact.

It reads these repository settings:

| Setting | Kind | Meaning |
| --- | --- | --- |
| `TYPESAFE_API_KEY` | Secret, required | The TypeSafe judge's key. |
| `SACI_LLM_API_KEY` | Secret, optional | A model provider's key. Without it, the job runs judge only. |
| `SACI_LLM_BASE_URL` | Variable, optional | Replaces `llm.base_url` of `saci.yaml`. |
| `SACI_LLM_MODEL` | Variable, optional | Replaces `llm.model` of `saci.yaml`. |
| `SACI_JUDGE_THRESHOLD` | Variable, optional | The judge's `threshold_percent`. The workflow uses 80 when it is not set. |

GitHub does not give secrets to pull requests from forks or from
Dependabot, so the workflow skips its job for them. When
`TYPESAFE_API_KEY` is not set, the job fails at its first step.

`cargo test` checks that every plan here stays valid
(`crates/saci-cli/tests/self_test_plans.rs`); it does not run them. The
`Self-test` workflow runs them.

After you change a plan, validate it without running it:

```sh
saci check --strict test/plans/backend-api.md
```
