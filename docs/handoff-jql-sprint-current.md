# Handoff: Add JQL-backed sprint discovery to `jira sprint current`

## Context

Repo: `/Users/henrique/me/oss/jira-genie`

Current behavior:

- `jira sprint current --board 42` requires a board id.
- Implementation is in:
  - `src/jira_genie/cli.py`
  - `src/jira_genie/client.py`
  - `src/jira_genie/formatters.py`
- Current client method `SprintSubClient.current(board_id)` calls:

```text
GET rest/agile/1.0/board/{board_id}/sprint?state=active
```

Problem:

- Jira board/sprint Agile APIs can return `403` even when the user can query issues.
- The existing skill docs already recommend JQL for automation:

```bash
jira search "project = DEV AND sprint in openSprints() ORDER BY updated DESC" \
  --fields key,summary,status,assignee,sprint
```

Goal:

- Make `jira sprint current` usable without board permissions by adding project-based JQL discovery.

## Desired CLI behavior

Keep existing board behavior:

```bash
jira sprint current --board 42
```

Add JQL-backed behavior:

```bash
jira sprint current --project DEV
```

Allow both for fallback:

```bash
jira sprint current --board 42 --project DEV
```

Behavior rules:

1. If `--board` is provided, try the existing board API first.
2. If the board API returns `403` and `--project` is also provided, fall back to JQL.
3. If only `--project` is provided, use JQL directly.
4. If neither `--board` nor `--project` is provided, fail clearly with JSON error.
5. Do not replace `sprint list` or `sprint issues`; keep them board/API-based for now.

## JQL implementation

Use:

```jql
project = DEV AND sprint in openSprints() ORDER BY updated DESC
```

Fetch only the Sprint field.

Resolve the sprint field id from schema instead of hardcoding `customfield_10008`.

Expected schema shape from `jira fields sync`:

```json
{
  "sprint": {
    "id": "customfield_10008",
    "type": "array",
    "name": "Sprint"
  }
}
```

If the sprint field is missing from schema, fail with a helpful message:

```text
Sprint field not found in schema. Run `jira fields sync` and retry.
```

From returned issues, inspect:

```python
issue["fields"][sprint_field_id]
```

That should be an array of sprint objects. Deduplicate by sprint id and prefer active sprints. Since `sprint current` returns one sprint today, return the first active sprint found from the most recently updated issue order.

## Suggested implementation locations

Minimal approach:

- `src/jira_genie/cli.py`
  - Make `--board` optional for `sprint current`.
  - Add `--project`.
  - Add handler logic for board-first / JQL fallback.
  - Load schema via existing `_load_schema(args.instance)`.
- `src/jira_genie/client.py`
  - Add a small method for JQL sprint discovery, likely on `SprintSubClient`, for example:

```python
def current_for_project(self, project_key, sprint_field_id):
    ...
```

  - Or keep the search call in CLI if that is simpler. Prefer minimal change.
- `src/jira_genie/formatters.py`
  - Existing `format_sprint(raw)` can likely be reused if raw JQL sprint objects have `id`, `name`, `state`, `startDate`, `endDate`.

Avoid broad refactors. Existing code uses underscored handlers despite newer conventions; do not rename unrelated functions.

## Tests to add/update

Existing tests:

- `tests/test_cli.py`
- `tests/test_client.py`
- `tests/test_formatters.py`

Add parse tests:

```python
parse(["sprint", "current", "--project", "DEV"])
parse(["sprint", "current", "--board", "42", "--project", "DEV"])
```

Keep the existing board parse test passing.

Add client/handler tests for:

1. `current_for_project` sends JQL:

```text
project = DEV AND sprint in openSprints() ORDER BY updated DESC
```

2. It sends `fields=<sprint_field_id>`.
3. It extracts the active sprint from returned issues.
4. It returns `None` when no issues/sprints are found.
5. Board `403` falls back to JQL when `--project` is provided.
6. Missing sprint field in schema raises a helpful error.

Use the repo’s existing HTTP testing pattern with `responses`.

## Docs to update

Search for sprint docs and update examples as needed:

```bash
rg "sprint current|openSprints|sprint" README.md docs skills
```

At minimum update the Jira Genie skill / docs to mention:

```bash
jira sprint current --project DEV
```

and note that board commands still exist for board-specific operations.

## Verification

Run:

```bash
uv run pytest
uv run ruff check src/ tests/
```

## Success criteria

- `jira sprint current --board 42` still works.
- `jira sprint current --project DEV` works without board permissions.
- Board `403` can fall back to JQL if `--project` is supplied.
- Sprint field id is resolved from schema, not hardcoded.
- Tests and ruff pass.
