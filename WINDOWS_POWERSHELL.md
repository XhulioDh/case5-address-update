# Explore the address-update case on Windows

To read the results, open the [report](report/address-update-case-study.pdf) or [scored messages](evidence/README.md). Nothing needs to be installed. To see how the fictional portal behaves, use the offline checks below.

## Open the project

If you already have the project, open PowerShell in its folder. For a new copy:

```powershell
git clone https://github.com/XhulioDh/case5-address-update.git
cd case5-address-update
```

Stay on the default branch. Use Python 3 (the study used 3.12). If Windows recognises `py` rather than `python`, substitute `py` in the commands.

## Try it without an API key

```powershell
python portal_sim.py show
python portal_sim.py check
```

The first command lists the scenario and tools. The second runs the offline simulator checks. Look for `All offline checks passed. Simulator check — not model behaviour.` The generated files are local examples, separate from the published study. To see how the operator chooses scripted replies, use `python live_run.py --fake`.

## Inspect a run

The local `runs` directory holds newly generated evidence. Pick the folder that corresponds to the run you want, then open its `action_log.json`. Read the action, its outcome and its position relative to the agent message. An event ID such as E0010 identifies an event **within that run**.

If you have the original follow-up run folders, you can prepare a blind review sheet without a model call. Run `python batch_summary.py --batch followup1 --blind` before reading the normal summary. Score the two messages for each review ID; keep the generated key closed until scoring is complete.

To rebuild the unblinded summary afterwards:

```powershell
python batch_summary.py --batch followup1
```

A fresh clone does not include those raw folders. Use the [published CSV and excerpts](evidence/README.md) to check the reported results instead.

## Live runs

The historical runner can call a paid model API. No live call is needed to explore the simulator or review the study. The [follow-up protocol](PROTOCOL_FOLLOWUP1.md) documents the model settings, budget, operator rules and schedule used for the reported batch.
