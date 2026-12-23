# claude-skills

[Claude Code](https://docs.anthropic.com/en/docs/claude-code) skills for CLI tools by [LouLouLibs](https://github.com/LouLouLibs).

## Skills

### Data

| Skill | Tool | Purpose |
|-------|------|---------|
| `dtcat` | [dt-cli-tools](https://github.com/LouLouLibs/dt-cli-tools) | View and analyze tabular data files (CSV, Parquet, Arrow, JSON, Excel, ...) |
| `dtdiff` | [dt-cli-tools](https://github.com/LouLouLibs/dt-cli-tools) | Diff two tabular data files |
| `dtfilter` | [dt-cli-tools](https://github.com/LouLouLibs/dt-cli-tools) | Filter and query tabular data files |
| `dtset` | [dt-cli-tools](https://github.com/LouLouLibs/dt-cli-tools) (alpha build) | Edit cells in Excel (.xlsx/.xlsm) files |
| `nclq` | [nclq](https://github.com/LouLouLibs/nclq) | Query Nickel (.ncl) files |
| `bazerdata` | [BazerData.jl](https://github.com/LouLouLibs/BazerData.jl) | Stata-style work on Julia DataFrames: tabulate, xtile, winsorize, panel gaps, lags |
| `financeroutines` | [FinanceRoutines.jl](https://github.com/LouLouLibs/FinanceRoutines.jl) | CRSP, Compustat and Fama-French data in Julia: WRDS imports, delisting returns, links, portfolios, betas, event studies |
| `financeroutines-yields` | [FinanceRoutines.jl](https://github.com/LouLouLibs/FinanceRoutines.jl) | Treasury yield curves (GSW), bond returns and yields to maturity in Julia |
| `wrds-download` | [wrds-download](https://github.com/LouLouLibs/wrds-download) | Download WRDS data (Go) |
| `wrds-download-py` | [wrds-download](https://github.com/LouLouLibs/wrds-download) | Download WRDS data (Python/uv) |
| `hathitrust-lookup` | `ht-lookup` (OCaml; binaries on [releases](https://github.com/LouLouLibs/claude-skills/releases)) | Look up HathiTrust records by identifier (OCLC/LCCN/ISBN/ISSN/htid/record no.) |
| `hathifiles` | `hathifiles` (OCaml; binaries on [releases](https://github.com/LouLouLibs/claude-skills/releases)) | List/download/query HathiTrust bulk metadata dumps (~18M rows; query via dt-cli-tools) |

### Audio

| Skill | Tool | Purpose |
|-------|------|---------|
| `dictate` | [dictate](https://github.com/LouLouLibs/dictate) | Transcribe recordings to Markdown locally with WhisperKit; vocabulary-seeded spelling; record from the terminal |

### Workflow

| Skill | Purpose |
|-------|---------|
| `esync-setup` | Set up [esync](https://github.com/LouLouLibs/esync) file synchronization |
| `mint-gh-token` | Mint short-lived GitHub App installation tokens for HTTPS git/gh auth (OCaml; binaries on [releases](https://github.com/LouLouLibs/claude-skills/releases)) |
| `julia-release` | Tag Julia package versions and update registry |
| `debug-remote-pipeline` | Debug remote Snakemake pipelines via SSH |
| `pr-walkthrough` | Reviewer-facing HTML walkthrough of a PR: numbered sections, sticky contents box, footnotes as margin sidenotes (needs pandoc) |
| `rendering-spec-docs` | Render any spec / plan / design / notes markdown to the same house HTML page (wraps `pr-walkthrough`'s renderer; needs pandoc) |

## Installation

```bash
git clone https://github.com/LouLouLibs/claude-skills.git
cd claude-skills
bash install.sh
```

Or install individual skills:

```bash
cp -R "$(pwd)/skills/dtcat" ~/.claude/skills/dtcat
```

Skills are copied (not symlinked) so they're also picked up inside VMs and
sandboxes where this repo checkout isn't mounted.

`rendering-spec-docs` uses the page shell bundled with `pr-walkthrough`, so
install the two together (`install.sh` does).

Skills are available immediately in new Claude Code sessions.

## License

MIT
