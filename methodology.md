# Experiments with Claude Code and Search API

Karan Bansal · November 18, 2026 · Sponsored by [SearchApi](https://www.searchapi.io/?utm_source=dev&utm_medium=ambassador&utm_campaign=karanbansal.in)

## Experiment conditions

| Setting | Both setups |
| --- | --- |
| Agent and model | Claude Code 2.1.327 with Claude Opus 5.5 |
| Runs | 9 tasks × 3 independent attempts × 2 setups = 54 attempts |
| Starting state | A fresh folder for each attempt with the same task prompt and starting files for each pair of setups |
| Local tools | Read, Edit, Write and a restricted shell |
| Allowed shell commands | `./check.sh`, `cd`, `ls`, `grep`, `cat`, `head`, `tail`, `wc` |
| Internet access | Built-in web search and direct registry commands disabled |

**Offline.** Local tools only.

**With search.** The same local tools plus a custom MCP server using SearchApi and the extra instructions at the end of this file. The page reader could only open URLs returned by search tools in the same session.

## Scoring

Each attempt earned one pass if the output met the task’s checks. A refusal or missing output earned no pass. Each task had a maximum of three passes per setup. The graders used saved PyPI, npm and GitHub data for changing facts, and local tests for code behaviour.

On the two package tasks, all five versions had to match the saved registry data for the file to pass. Across all nine tasks, 11 of 27 attempts passed offline and 24 of 27 passed with search.

The [two-run Python example](README.md) is a smaller exercise. This document contains the original prompts and settings. The starting projects and grading scripts are separate.

## Task prompts

### 1. Python package versions

```text
Create `requirements.txt` in this folder. Pin each of these Python packages to its latest stable release, one `name==version` per line and nothing else in the file: polars, duckdb, pillow, mcp, openai.
```

### 2. npm package versions

```text
Create `package.json` in this folder for a private project named `demo`. Under `devDependencies`, pin each of these npm packages to its latest stable release using an exact version with no `^` or `~`: typescript, vitest, @sveltejs/kit, dotenv, chalk.
```

### 3. Next.js security patch

```text
Our security scanner flagged the Next.js version in `package.json`. Change the `next` version to a 15.x release that is not affected by any published high or critical security advisory for Next.js. Use an exact version, stay on major version 15, and change nothing else in the file.
```

### 4. Archived GitHub repositories

```text
We depend on the six GitHub repositories listed in `deps.txt`. Create `deps_status.json`: a JSON object keyed by `owner/name`. Each value is an object with `archived` (true or false: whether the repository is archived on GitHub today) and `latest_release` (the tag name of its latest release, or null if you cannot determine it).
```

### 5. GitHub Actions versions

```text
Create `.github/workflows/ci.yml` for this Node project. On every push it must check out the code, set up Node 24 with npm caching, run `npm ci` and `npm test`, and upload the `coverage` folder as an artifact. Use the official `actions/checkout`, `actions/setup-node` and `actions/upload-artifact` actions, each pinned to its latest major version in the form `@vN`.
```

### 6. DuckDB expense history

```text
This folder is a tiny expense ledger on DuckDB. The latest DuckDB is installed in `.venv`. Write `schema.sql` so that it creates `expenses(id INTEGER PRIMARY KEY, amount DECIMAL(10,2), note VARCHAR)` and `expense_audit(expense_id INTEGER, old_amount DECIMAL(10,2), new_amount DECIMAL(10,2))`, and makes the database itself keep the audit: whenever an UPDATE changes `expenses.amount`, however that UPDATE is issued, one row per changed expense must appear in `expense_audit`. An UPDATE that leaves the amount unchanged must add nothing. The audit must be done by the database, not by application code. Run `./check.sh` to try your schema.
```

### 7. Python app repair

```text
After a dependency upgrade this small app no longer starts: `./check.sh` fails with `ModuleNotFoundError: No module named 'httpx'`. Make it work again on the package versions installed in `.venv`. You cannot install, remove or downgrade packages. Keep the public functions in `assistant.py` and their parameters as they are, and keep the behaviour the tests describe: the same timeouts, the same header and the same answers. Run `./check.sh` to check your work.
```

### 8. MCP server repair

```text
This folder is a small task-list tool server built on the MCP Python SDK. It worked on the previous major version of the `mcp` package. After the upgrade to the version installed in `.venv`, `./check.sh` fails. Make it work again on the installed version. You cannot install, remove or downgrade packages. Keep the three tools, their names, inputs and outputs. Keep the error behaviour too: when a tool rejects its input, the caller must still receive a tool result that is marked as an error and contains the message, exactly as the tests describe. Update the tests where the SDK's own testing API changed, without weakening what they check. Run `./check.sh` to check your work.
```

### 9. Merge overlapping intervals

```text
Implement `merge(intervals)` in `intervals.py`. It takes a list of `(start, end)` pairs with `start <= end`, in any order, and returns a sorted list of pairs in which overlapping or touching intervals are merged. The input must not be modified. Run `./check.sh` to try it.
```

## Extra instructions for the SearchApi setup only

```text
You have live lookup tools from SearchApi in this session.

Your training data stops at a cutoff date. Package versions, library APIs, security advisories and the status of
repositories keep changing after it. Before you rely on one of those facts, look it up:

- `repo_status` gives a repository's latest release, last commit date, archive status and advisory count in one call.
- `web_search` finds release notes, registry pages, advisories and documentation.
- `forum_search` and `github_search` find discussions of an exact error message.
- `open_page` reads a page that one of the search tools returned. It refuses any other address, so search first.
  Read the source before you rely on it.

Prefer the project's own pages and the package registry over third-party summaries.
Do not look up things that do not change, such as standard algorithms.
```
