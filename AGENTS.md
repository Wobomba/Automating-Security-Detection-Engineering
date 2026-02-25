# AGENTS.md

## Cursor Cloud specific instructions

### Repository overview

This is the companion code repository for the Packt book **"Automating Security Detection Engineering"** by Dennis Chow. It contains independent lab exercises across 10 chapters (no unified application, no CI/CD in-repo, no Makefile, no package.json). Each chapter/lab is standalone with its own `requirements.txt`.

### Python environment

- Python 3.9+ is required; the VM ships with Python 3.12.
- A virtual environment is located at `/workspace/.venv`. Activate it with `source /workspace/.venv/bin/activate`.
- Dependencies for **all** labs are consolidated into this single venv. If a new lab adds a `requirements.txt`, install it into this venv.
- The `chapter-02/lab-2.1/requirements.txt` contains macOS-specific `file://` paths (`altgraph`, `future`, `macholib`, `six`) that will fail on Linux. Those packages are either unnecessary or installable normally via pip; skip the `file://` lines when installing on Linux.

### Running scripts locally (without external API keys)

Several lab scripts can run locally for validation without SaaS credentials:

| Script | Command | What it does |
|---|---|---|
| `chapter-05/lab-5.1/helloWorld-sysargv-example.py` | `python3 helloWorld-sysargv-example.py "arg"` | Basic argument/env-var demo |
| `chapter-05/lab-5.1/linter-custom-ioa.py` | `cd chapter-05/lab-5.1 && python3 linter-custom-ioa.py` | Validates `test-rule-import.json` against CrowdStrike IOA schema |
| `chapter-06/lab-6.3/linter-custom-ioa.py` | `cd chapter-06/lab-6.3 && python3 linter-custom-ioa.py` | Same linter, different lab |
| `chapter-07/lab-7.2/linter-custom-ioa.py` | Has no local `test-rule-import.json` | Needs the JSON file to work |
| `chapter-05/lab-5.3/snort2panos-test.py` | `cd chapter-05/lab-5.3 && python3 snort2panos-test.py -dir rules` | Validates Snort rules for PAN-OS compliance |
| `chapter-02/lab-2.1/cisa-stix2json-ioc-extract.py` | Needs a URL; serve local JSON via `python3 -m http.server 8888` then pass `http://localhost:8888/snatchransomware.json` | Extracts IOCs from STIX2 JSON feeds |

### Scripts that require external credentials

Most scripts require paid SaaS API keys (CrowdStrike, AWS, Splunk, Datadog, Google Chronicle, etc.). See the README for the full list of external services. These scripts will fail with authentication errors unless the relevant credentials are configured as environment variables.

### Linting and testing

There is no project-wide linter or test framework configured. Individual scripts can be syntax-checked with `python3 -m py_compile <script.py>`. The linter scripts (`linter-custom-ioa.py`) serve as the repo's local validation tests.
