# tutorials

Sample code from Datalab blog posts and guides. It isn't a package: each folder is one example,
with its own README and dependencies. User documentation: the README and each example's README.

## Layout

| Path | What it is |
| --- | --- |
| `<example>/` | One example: `README.md`, `pyproject.toml`, `uv.lock`, scripts and data |
| `nvidia-extraction-sample/` | An extraction benchmark on one earnings release, scored with omni-extract-bench |
| `assets/` | Images for the README |

## Run an example

Each example runs from its own folder with uv. Most need a Datalab API key in
`DATALAB_API_KEY`; the README says how to get one. For example:

```bash
cd nvidia-extraction-sample
uv sync
uv run python create_manifest.py      # writes data/manifest.parquet
uv run oeb check --dataset data       # checks the dataset; no API key
uv run python run.py                  # calls the Datalab API; needs DATALAB_API_KEY
```

## Rules

- Follow the [org guide](https://github.com/datalab-to/.github/blob/main/CONTRIBUTING.md). Write
  PR descriptions with the headings in the PR template.
- Title PRs as Conventional Commits, `<type>(<scope>): <description>`; the guide lists the types.
  Add a scope naming the part of the repo you changed, usually a package or top-level folder
  (`fix(cli): ...`); leave it out only when no single part fits. PRs are squash-merged, so the
  title becomes the commit message.
- Keep each PR to one change, usually one example. Don't reformat unrelated files.
- A new example gets its own folder with a README, a `pyproject.toml` and a `uv.lock`, and a row in
  the Examples table in the top-level README.
- Keep an example's code and README in step: the commands in the README must run as written.
- Read API keys from the environment. Never commit a key or a `.env` file.
- Don't commit generated output, such as `runs/` or `data/manifest.parquet`.
- Don't commit documents you don't have the rights to share.
