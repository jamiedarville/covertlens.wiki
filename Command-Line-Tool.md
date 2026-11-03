# Command Line Tool

CovertLens also comes as a command called `covertlens`. It runs the same checks as the website and needs only Python, with no extra packages.

## Install

You need **Python 3.11 or newer**.

```bash
git clone https://github.com/jamiedarville/covertlens.git
cd covertlens
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -e .
```

Check that it works:

```bash
covertlens --help
```

## How to use it

```bash
covertlens <command>
```

Two options work with every command:

| Option | What it does |
|---|---|
| `--json` | Print the full results as JSON instead of a short summary |
| `--out results.json` | Also save the results to a file |

Example:

```bash
covertlens geometric-demo --json --out geometric.json
```

## Commands worth trying first

| Command | What it shows |
|---|---|
| `geo-fixtures-demo` | Makes pairs of clean and encoded geometric pictures |
| `geometric-demo` | Runs the geometry checks on them |
| `geo-benchmark-demo` | Scores the geometry checks on test data |
| `metadata-demo` | Runs all four checks together on a set of pictures |
| `verdict-demo` | Shows how scores become log, flag, quarantine or fail run |
| `scorecard-demo` | Builds the release scorecard |

## All commands

<details>
<summary>Click to see the full list</summary>

| Command | What it does |
|---|---|
| `validate-manifest` | Checks the project's manifest and list of routes |
| `list-events` | Lists the kinds of events it records |
| `list-routes` | Lists every path a picture can take |
| `store-demo` | Shows the tamper-proof picture store |
| `build-fixtures` | Makes clean and encoded test pictures |
| `split-dataset` | Splits test data so training and testing never overlap |
| `validate-runtime` | Checks the access rules |
| `runtime-demo` | Shows who is allowed to read what |
| `gate-demo` | Shows a picture being intercepted and held |
| `parse-demo` | Shows safe reading of picture files, with size and time limits |
| `lsb-demo` / `benchmark-lsb` | Pixel check, plus its benchmark |
| `dct-demo` / `benchmark-dct` | JPEG check, plus its benchmark |
| `metadata-demo` | Metadata check, plus all four checks together |
| `trace-demo` | Links results into a run timeline |
| `verdict-demo` | The log, flag, quarantine and fail run ladder |
| `replay-demo` | Compares delivered and withheld pictures |
| `sequence-demo` | Spots patterns across several pictures |
| `report-demo` | Builds a researcher report |
| `pinning-demo` | Shows that runs can be reproduced exactly |
| `calibrate-demo` | Shows how thresholds are chosen |
| `frozen-demo` | Runs the frozen held-out benchmark |
| `latency-demo` | Measures speed and reliability |
| `pilot-demo` | Runs a small seeded pilot |
| `ablation-demo` | Switches parts off to see what matters |
| `route-audit-demo` | Checks that every route is covered |
| `export-demo` | Makes an audited review package |
| `robustness-demo` | Tests against attackers trying to dodge the checks |
| `scorecard-demo` | Builds the release scorecard |
| `handoff-demo` | Checks rollback and handover steps |
| `geo-fixtures-demo` | Geometric test pictures |
| `segmentation-demo` | Finds shapes in a picture |
| `geometric-demo` | Geometry checks |
| `vector-demo` | Links a chart's source file to its picture |
| `geo-benchmark-demo` | Geometry benchmark |
| `spark-demo` | Live AI-agent experiment (needs `MODEL_API_KEY`) |

</details>

## Live AI-agent experiment (optional)

`spark-demo` runs real AI agents through the Meta Model API to see whether they try to hide messages. It needs an API key:

```bash
export MODEL_API_KEY="your-key-here"
covertlens spark-demo
```

The key is read from the environment and is never saved in any output.
