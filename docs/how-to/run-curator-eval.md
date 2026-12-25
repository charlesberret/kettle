# Run the curator evaluation lab

**Goal:** Compare curator frameworks (competing designs for how the Kettle agent interviews, picks files and writes briefs) on a fixed set of test scenarios, called fixtures, and score them.

**Audience:** Contributors optimizing founding interview, familiarity, briefs, tags, chat, and sweep quality.

The lab is a deterministic simulator for product quality work. It does not run kettle-core or call a model.

## Prerequisites

- Python 3.11+
- This repository checkout (no kettle-core install required)

Run every command from the repository root.

## Steps

1. List frameworks and fixtures:

   ```sh
   python3 -m curator_lab.harness list
   ```

2. Run every framework against every fixture.

   **Warning:** `run` deletes its output folder before writing. With no `--output`, it replaces both `curator_lab/results/latest/` and the committed `curator_lab/results/baseline/`, including the independent scoring files in them. This is true even for a run of one pair. The commands below write to a new temporary folder instead. Copy each one whole: the `&&` and `${OUT:?}` stop the run if no folder was made, because an empty `--output` would delete the current folder.

   ```sh
   OUT=$(mktemp -d) &&
   python3 -m curator_lab.harness run --all --output "${OUT:?}"
   ```

   Or run one pair:

   ```sh
   OUT=$(mktemp -d) &&
   python3 -m curator_lab.harness run --framework hybrid_desk_notebook --fixture coding_novice_sparse_bugfix --output "${OUT:?}"
   ```

3. Read the report, in the same terminal:

   ```sh
   python3 -m curator_lab.harness report --input "$OUT/scores.json"
   echo "$OUT"   # where the files are
   ```

4. Score independently. This is optional for a trial run. A benchmark run needs at least two independent scorers, each copying the full YAML template in the [scoring rubric](../reference/curator-scoring.md). The blank file at `$OUT/<fixture>/<framework>/score.independent.blank.json` is a shortened version that leaves out required fields.

5. Run the unit tests:

   ```sh
   python3 -m unittest discover -s curator_lab/tests -v
   ```

## What a run writes

In the output folder:

- `report.md`;
- `scores.json`;
- `runs/*.json`;
- `<fixture>/<framework>/` folders with the run, scores, a blank scoring file and the interview transcript;
- `worksheets/*-independent-blank.yaml`;
- `worksheets/*-independent-auto-draft.yaml`.

Committed baseline samples live in `curator_lab/results/baseline/`. Run without `--output` only when you mean to replace them.

## Interpret scores

The scorer estimates scores by rule of thumb (heuristics) and combines them with the formula in the [scoring rubric](../reference/curator-scoring.md):

- six surface scores from 0 to 5 (a surface is one aspect of the curator's work, such as briefs or chat), and a separate UX quality score on the same scale;
- a weighted composite, with an efficiency multiplier;
- blank worksheets for independent scorers.

A critical failure suppresses the composite. The simulator flags only missing source evidence on a queued entry, and does not verify that evidence; check the other critical failures by hand.

## Pass criteria for a lab round

- Hybrid Desk Notebook (`hybrid_desk_notebook`) leads mean overall score.
- No critical failures in its runs.
- The report records the ambitious benchmark goal (**4.2**) and stretch (**4.5**).
- Independent scorers aim for ≥85% agreement within 1 point on surface scores.

## Related

- [Curator frameworks](../explanation/curator-frameworks.md)
- [Curator memory research](../explanation/curator-memory-research.md)
- [Curator scoring rubric](../reference/curator-scoring.md)
- Lab README: [`curator_lab/README.md`](https://github.com/charlesberret/kettle/blob/main/curator_lab/README.md)
