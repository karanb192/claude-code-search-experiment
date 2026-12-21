# Claude Code with and without web search

Sponsored by [SearchApi](https://www.searchapi.io/?utm_source=dev&utm_medium=ambassador&utm_campaign=karanbansal.in).

You can verify the results yourself by comparing the versions on PyPI. The script asks Claude to figure out the latest stable version of 5 libraries: Polars, DuckDB, Pillow, MCP, and OpenAI.

## Try it yourself

Python 3.10 or newer · Claude Code signed in with Opus access · [SearchApi key](https://www.searchapi.io/users/sign_up?utm_source=dev&utm_medium=ambassador&utm_campaign=karanbansal.in)

Review [try_search.py](try_search.py), then run this command from the repository folder and enter your key at the hidden prompt.

```sh
python3 try_search.py
```

| | Python demo | [Original experiment](methodology.md) |
| --- | --- | --- |
| Tasks | 1 | 9 |
| Attempts per task | 1 offline, 1 with search | 3 offline, 3 with search |
| Total attempts | 2 | 54 |
| Scoring | 5 of 5 versions matching PyPI in each text answer | 11/27 passes offline, 24/27 with search |
| SearchApi usage | Up to 10 Google searches | 118 lookups |

Claude usage is separate. [Demo limits](LIMITS.md) · [All nine prompts and search instructions](methodology.md)
