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
- The model proxy has not been set up.

## Schedule

The competition site gives January 5, 2027 as the end date. S1 confirms it.

One machine runs one task at a time. The 29 dev tasks can take up to 174 hours, which is just over
7 days. The pilot in B2 tells us the real time. Until then the schedule assumes the worst case.

| Phase | Target | Result |
|---|---|---|
| Setup | December 24 | `kit check` runs every stage up to `artifacts` |
| Baseline | December 25 | Pilot scores, run time and cost, and a chosen model |
| Improve | December 27 | The harness changes that help the pilot |
| Dev run | Start December 28 | `artifacts/` for all 29 tasks |
| Submit | January 4 | One day left for problems |

## Tasks

### Setup

- [ ] **S1 Read the Kaggle rules.** Join the competition. Write down the deadline, the number of
      submissions, the team rules and the licence terms. The official template says 3 scored
      submissions in total, but parts of it are out of date.
      Done when the answers are in this README.
- [ ] **S2 Set up Google Cloud.** Install `gcloud`, log in, pick a billed project, enable the
      models and set a budget alert.
      Done when the model proxy answers a prompt.
- [ ] **S3 Give Docker more memory.** It has 15.6 GiB and the largest dev task needs 16.25 GiB.
      Done when Docker reports at least 17 GiB.
- [ ] **S4 Pass the kit check.** Set our own `name` in `submission.yaml` and run
      `kit check --cancel-test`.
      Done when only the `artifacts` stage is left.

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

## Open questions

1. Which Google Cloud project pays for the model calls, and what is the budget?
2. Can this machine run without sleep for up to 7 days? If not, we need a cloud machine.
   This Mac also emulates `linux/amd64`, which can lower the score of timed checks.
3. Do we enter alone or as a team?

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
