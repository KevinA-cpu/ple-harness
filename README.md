# ple-harness

An agent harness for the [Physical-Engineering's Last Exam competition](https://www.kaggle.com/competitions/physical-engineerings-last-exam).
It started as the `custom-openai` sample from [google-research/ple](https://github.com/google-research/ple).

The plan lives in this README on purpose. The kit compares the harness files with the ones that
produced `artifacts/`. A README change only gives a note, so tasks can be ticked off after the
dev run.

## Files

| File | Purpose |
|---|---|
| `serve.py` | Agent loop, tools, context compaction and deadline handling |
| `taskbridge.py` | Competition WebSocket protocol, kept the same as the sample |
| `submission.yaml` | Model, install command and serve command |
| `requirements.txt` | Pinned Python packages |
| `artifacts/` | Output of the dev run, written only by `eval/run.py` (does not exist yet) |

## Where we are

- The harness is still the unchanged sample on `gpt-oss-120b`. It has no score yet.
- The model cannot see images. `serve.py` only returns text from its tools.
- We enter as a team. Model access and the run machine have not been set up.

## Schedule

The competition site gives January 5, 2027 as the end date. S1 confirms it.

The 29 dev tasks can take up to 174 hours in total. The pilot in B2 tells us the real time. Until
then the schedule assumes the worst case, so the dev run needs a machine that runs several tasks at
once.

| Phase | Target | Result |
|---|---|---|
| Setup | December 24 | `kit check` runs every stage up to `artifacts` |
| Baseline | December 25 | Pilot scores, run time and cost, and a chosen model |
| Improve | December 27 | The harness changes that help the pilot |
| Dev run | Start December 28 | `artifacts/` for all 29 tasks |
| Submit | January 4 | One day left for problems |

## Tasks

### Setup

- [ ] **S1 Read the Kaggle rules.** Everyone joins the competition. Write down the deadline, the
      number of submissions, the team size, the last day to form a team and the licence terms. The
      official template says 3 scored submissions in total, but parts of it are out of date.
      Done when the answers are in this README.
- [ ] **S2 Form the team.** Create the team on Kaggle and add everyone to this repository. Everyone
      who works with the dev tasks accepts the dataset terms on Hugging Face with their own account.
      Done when the whole team is on Kaggle and GitHub.
- [ ] **S3 Set up model access.** Pick a route from the table below and set a spending limit.
      Done when the model proxy answers a prompt.
- [ ] **S4 Set up the run machine.** Use a homelab server or a cloud VM. See the sizes below.
      Done when the pilot tasks can start on it.
- [ ] **S5 Pass the kit check.** Set our own `name` in `submission.yaml` and run
      `kit check --cancel-test`.
      Done when only the `artifacts` stage is left.

#### Model access

The entry must use a `google-cloud/<id>` model. In the real evaluation the organisers provide the
model and the key. For our own runs we need a proxy that serves the same model names.

| Route | Needs | Good for |
|---|---|---|
| The kit's model proxy | A billed Google Cloud project | Comparing all the sponsored models |
| Our own LiteLLM proxy | A key from the model's provider | Running one model without Google Cloud |
| Our own LiteLLM proxy and a GPU server | Enough GPU memory for an open model | `gpt-oss-120b` and other open models |

The judge needs Claude Opus 5.5 to match the leaderboard, whichever model the harness uses.

#### Run machine

Use Linux on x86-64. Each parallel task needs 6 CPUs and 16.25 GiB of memory. Plan for about 200 GB
of free disk. The times are the worst case and leave out image builds and grading.

| Parallel tasks | CPUs | Memory | 29 tasks at most |
|---|---|---|---|
| 1 | 6 | 17 GiB | 174 hours |
| 2 | 12 | 33 GiB | 90 hours |
| 4 | 24 | 65 GiB | 48 hours |

### Baseline

- [ ] **B1 Add image input.** Add a tool that shows an image or a rendered PDF page to the model.
      Several tasks start from drawings.
      Done when a model that accepts images can describe a test drawing.
- [ ] **B2 Run the pilot.** Run the four tasks below with `--no-export`. Record score, time and
      cost in the results table.
      Done when all four have a score.
- [ ] **B3 Choose the model.** Compare at most three sponsored models on the pilot. Set
      `COMPACT_AT_TOKENS` and `REASONING_EFFORT` for the winner.
      Done when `submission.yaml` names the model.

| Pilot task | Graded by | What it tests |
|---|---|---|
| `data-center-site-model` | Checks | Building an IFC model |
| `data-hall-device-takeoff` | Checks | Reading drawings |
| `lv-cable-sizing` | Checks and judge | Calculations and a design basis |
| `backfeed-energization-reply` | Judge | Project apps over MCP |

### Improve

Do these in order. Keep a change only if it helps the pilot. Scores vary between runs, so repeat a
run before trusting a small gain.

- [ ] **I1 Requirements checklist.** The agent lists every requirement before it starts and ticks
      them off before it finishes.
- [ ] **I2 Deliverable check.** Before finishing, the agent opens each deliverable and compares
      names, sheets, columns, units and sections with the task text.
- [ ] **I3 Document index.** A first pass lists the files, extracts text and marks revisions and
      superseded documents.
- [ ] **I4 Early first version.** The agent writes a complete first version early, so a timeout
      still leaves something to grade.
- [ ] **I5 Calculation check.** The agent repeats any worked example in the documents before it
      trusts its own code.

### Dev run and submission

- [ ] **D1 Freeze the harness.** Merge the last change. From here only this README may change.
- [ ] **D2 Run all 29 dev tasks.** Rerun tasks that failed because of the machine or the network.
      Done when `artifacts/` has a folder for every task.
- [ ] **D3 Check the entry.** Run `kit artifacts`, `kit check` and `eval/run.py --artifacts`.
      Done when `kit check` prints `ready to submit`.
- [ ] **D4 Submit the commit on Kaggle.**

## Results

| Date | Commit | Model | Tasks | Mean score | Time | Cost |
|---|---|---|---|---|---|---|

## Team decisions

These are open and need a team discussion. Write the answer in the last column once we agree. T1 to
T3 block the pilot, so we should settle them first.

| # | Question | Options | Suggestion | Blocks | Decision |
|---|---|---|---|---|---|
| T1 | How do we reach the models? | Google Cloud project, provider key, own GPU server | Anthropic key with Claude Opus 5.5, since one key covers the harness and the judge | S3 | Open |
| T2 | What is the budget and who pays? | | Set a small limit for the pilot, then use its cost to set the full budget | S3 | Open |
| T3 | Where do we run the tasks? | Homelab server, cloud VM | 24 CPUs, at least 65 GiB of memory and 200 GB of free disk | S4 | Open |
| T4 | Who does which tasks? | | One owner for each task in this README | All | Open |
| T5 | Does this repository stay public? | Public, private with the PLE-submission app | Decide before we push harness improvements, since other teams can read them | I1 | Open |

For T3, anyone with a homelab server can share its CPU, memory, free disk and GPU with the team.

## Rules we follow

- The harness never contains task answers and never checks which task it is running.
- The harness never reads graders, reference files or `artifacts/`.
- Nobody edits `artifacts/` by hand.
- Dataset files and notes about their contents stay out of this repository. The dataset terms do
  not allow reposting. Local notes go in `notes/`, which git ignores.
- Keys stay outside this repository, in an env file passed with `--env-file`.

## Commands

Run these from a clone of `google-research/ple` that sits next to this repository.

```bash
export VERTEXAI_PROJECT=<your-gcp-project>
export MODEL_PROXY_KEY=$(openssl rand -hex 24)
export MODEL_PROXY_URL=http://localhost:4000
kit/model_proxy/start.sh &

uv run python -m kit check ../my-harness --cancel-test
uv run python eval/run.py ../my-harness --no-export --tasks data-center-site-model
uv run python eval/run.py ../my-harness
```

## License

Apache 2.0. See [LICENSE](LICENSE).
