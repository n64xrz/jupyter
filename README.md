# Scheduler

The scheduler plans and runs multi-step workflows using HTTP functions registered
in Neo4j and approved Bash code. Its API is served under
`/scheduler/v1` (for example, `http://localhost:6482/scheduler/v1`).

## Concepts

- **Function**: An HTTP operation registered in the Neo4j function catalog.
- **Review**: A Bash script awaiting human review. Review checks do not execute
  the script and do not establish that it is safe.
- **Code**: An approved Bash script. Only active Code nodes can be run.
- **Script**: A saved plan, or a plain graph entity when created through the
  graph API.
- **Job**: A background execution of a plan, with its status and result stored
  in Neo4j.

## Configuration and authentication

Neo4j operations require `NEO4J_URI`, `NEO4J_DATABASE`, `NEO4J_USERNAME`, and
`NEO4J_PASSWORD`. Command API routes require `TOOL_INDEXER_API_TOKEN`; send it
as a bearer token:

```bash
export SCHEDULER_URL="http://localhost:6482/scheduler/v1"
export TOOL_INDEXER_API_TOKEN="..."

curl -H "Authorization: Bearer $TOOL_INDEXER_API_TOKEN" \
  "$SCHEDULER_URL/neo4j/approved/list"
```

The HTTP function executor uses the service URLs configured in
[`routes/context.py`](./routes/context.py). Override individual service
endpoints with `ANALYTICS_URL`, `DATA_URL`, `CRAWLER_URL`, `NETS_URL`,
`SCHEDULER_URL`, and `AGENT_URL` as needed.

## Plan format

Plans contain an ordered `tasks` array and a `missing_information` array. Each
task uses exactly one of `command_name` (a catalog Function) or `code_uuid` (an
active Code node), and includes a description, argument object, and dependency
list:

```json
{
  "tasks": [
    {
      "code_uuid": "first-code-uuid",
      "description": "Produce some text",
      "args": {"text": "example"},
      "depends_on": []
    },
    {
      "code_uuid": "approved-code-uuid",
      "description": "Print the transformed result",
      "args": {"data": {"$task": 1, "path": ["stdout"]}},
      "depends_on": [1]
    }
  ],
  "missing_information": []
}
```

Dependencies use one-based task numbers. A `{"$task": N, "path": [...]}` value
can refer to a declared dependency's output; for Bash tasks, common output
paths include `stdout`, `stderr`, and `exit_code`. Bash task arguments are
exported as `ARG_<NAME>` environment variables; non-string values are JSON
encoded. The legacy `arguments` field is also accepted in place of `args`, but
do not include both.

## Review and approve Bash code

Submit a script for review. The script must be under 16 KiB, and `source` must
be `llm_generated` or `user_provided`.

```bash
curl -X POST "$SCHEDULER_URL/neo4j/update_pending" \
  -H "Authorization: Bearer $TOOL_INDEXER_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Print a greeting",
    "script": "#!/bin/bash\necho \"Hello $ARG_MESSAGE\"",
    "capability": "Print a greeting",
    "source": "user_provided"
  }'
```

The response contains a `uuid` and review results. Inspect the script and
results yourself, then approve it:

```bash
curl -X POST "$SCHEDULER_URL/neo4j/approve_pending" \
  -H "Authorization: Bearer $TOOL_INDEXER_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"pending_uuid": "review-uuid", "approved_by": "reviewer"}'
```

Approval changes the Review node into an active Code node; the response's
`code_uuid` is the UUID to use in a plan. Generated proposals always require
human approval, even when automatic checks report a perfect score. After
approval, submit a new prompt with the missing inputs: the planner can select
active Code with an argument schema. The original prompt job is not resumed.
The planner considers up to 50 of the most recently created eligible Code
nodes; selection is not guaranteed and the generated plan still needs review.

Generated proposals include an `args_schema` object with required and optional
input properties. Each property has a lowercase snake-case name, a description,
and type `string`, `integer`, `number`, or `boolean`. Required names appear in
`required`; other properties are optional. The corresponding script reads
`ARG_<UPPERCASE_NAME>`, and must handle omitted optional values itself. Code
arguments are checked at job submission and again after task references are
resolved. A schema and syntax checks cannot prove the code is correct, safe,
or free of hard-coded values: review and test it before approval.

`POST /neo4j/update_pending` also accepts an optional `args_schema` for a
manually submitted script. For example:

```json
{
  "type": "object",
  "properties": {
    "csv_path": {"type": "string", "description": "Path to the CSV file"},
    "column": {"type": "string", "description": "Optional column name"}
  },
  "required": ["csv_path"],
  "additionalProperties": false
}
```

The script must reference both `ARG_CSV_PATH` and `ARG_COLUMN`, with a default
or other handling for the optional column. Approved legacy Code without a
schema remains usable in explicitly constructed plans, but the planner cannot
discover it as reusable code. Earlier `auto_approved` nodes are not active;
inspect them and, if appropriate, submit a reviewed, parameterized version with
a schema rather than assuming they are safe.

To inspect Code linked to an earlier prompt job, run this read-only query in
the configured Neo4j database, supplying its UUID as `$job_uuid`:

```cypher
MATCH (j:Job {uuid: $job_uuid})-[:EXECUTES]->(c:Code)
RETURN c.uuid, c.capability, c.status, c.script, c.review
```

`POST /neo4j/create_code` also creates
a Code node directly without a Review step. It is intended only for trusted,
already-vetted code; the endpoint does not enforce a separate administrator
role. It also accepts an optional `args_schema`.

## Generate and execute plans

- `POST /functions/generate` proposes a plan from `{"prompt": "..."}`.
- `POST /functions/from-prompt` creates or resumes a tracked prompt workflow. Depending on
  the result, it can return `awaiting_review`, `awaiting_input`, `ready`, or
  `incomplete`. `awaiting_review` may include missing-input requirements and
  `plan_complete: false`; `incomplete` means no executable tasks were generated.
  Set `auto_execute` to `true` only when automatic execution is intended on a
  new request; resumed planning never executes.
- `POST /functions/execute` runs a supplied script plan synchronously, or
  generates one from a prompt.
- `POST /functions/jobs` starts a reviewed plan in the background. Its request
  body is `{"script": <plan>}`; the plan must have no unresolved
  `missing_information`.

To resume planning, send multiple requests to the same `from-prompt` endpoint:

```json
{"prompt": "Extract email addresses from a CSV file"}
```

For an interactive notebook or Python client, install `requests` and configure
`SCHEDULER_BASE_URL` (the host and port, without `/scheduler/v1`) and
`TOOL_INDEXER_API_TOKEN` in the environment. The URL defaults to
`http://localhost:6482`. The client requires a non-empty token and sends it as
a bearer token; it reports missing configuration before making a request.
Use the shared `get` and `post` helpers for HTTP requests. The interactive
helpers use `post` by default, or accept a compatible function. A wildcard
import also exposes the standard-library `json` module for notebook examples.

```python
import sys

sys.path.insert(0, "/path/to/src/scheduler")
from scheduler_client import plan_interactively, review_and_resume, submit_reviewed_plan

result = plan_interactively("Extract email addresses from a CSV file")
# If you stop before the job is ready, continue using the returned result:
result = review_and_resume(result)
# Review the displayed plan and explicitly confirm before execution:
job = submit_reviewed_plan(result)
```

The helper displays each proposal and its input schema before asking for
approval. It creates a new job on each `plan_interactively` call and does not
execute the resulting plan. Replace the example path with the actual scheduler
directory.
`submit_reviewed_plan` returns `None` if confirmation is declined; it rejects
plans that are not ready, have no tasks, or have unresolved information.

To plot a Neo4j query in a notebook, install `neo4j` and
`plotly` in its kernel and configure `NEO4J_URI`, `NEO4J_DATABASE`,
`NEO4J_USERNAME`, and `NEO4J_PASSWORD`. Set `ANALYTICS_URL` to the analytics
API root, including `/analytics/v1`; it defaults to
`http://localhost:6489/analytics/v1`.

```python
from scheduler_client import plot

plot("MATCH p=()-[:KNOWS]->() RETURN p LIMIT 50")
```

The query must return Neo4j paths, nodes, or relationships; include a limit to
bound the result. `plot(query, parameters={...})` supports Cypher parameters.
The client uses `EXPLAIN` to reject queries not classified as read-only, then
executes the query locally and sends node IDs, names, labels, and relationships
to analytics' `/vertical_tree` endpoint. **Use a Neo4j account restricted to read-only
access**: query classification and read routing are not authorization
boundaries, especially for procedures. The network view uses a force-directed
layout, arrows, and a color-coded legend for relationship types. It supports
cycles, parallel edges, self-loops and isolated nodes; Plotly supports zoom and pan but not dragging
individual nodes. Nodes display their `name` property or element ID. Update or
rebuild and restart the analytics service, then restart the notebook kernel to
load the updated client.
`plot_neo4j_knows()` remains available.

Inspect every proposed script and its `args_schema` before approving it. Then
send the returned `job_uuid`, only the UUIDs you explicitly approve, and any
answers:

```json
{
  "job_uuid": "the-returned-job-uuid",
  "proposal_uuids": ["a-reviewed-proposal-uuid"],
  "approved_by": "reviewer",
  "answers": [{"question": "Which file?", "answer": "/data/contacts.csv"}]
}
```

Approvals and answers are optional and can be supplied across multiple requests.
The original prompt and answers are stored in Neo4j; a later answer for the
same question replaces the earlier one. Remaining proposals are returned for
review before planning continues. The reviewer name is an audit field, not
separate authentication. A concurrent resume returns HTTP 409; an interrupted
request's planning lease expires after 15 minutes. Retrying the same approvals
does not approve them twice. Existing jobs created before this feature cannot
recover answers that were not previously stored.

When the response is `ready`, inspect its `script` and submit it explicitly to
`POST /functions/jobs` to execute. The planning request itself is synchronous;
the submitted execution job runs in the background.

For example, after review and approval, start a background job with:

```bash
curl -X POST "$SCHEDULER_URL/functions/jobs" \
  -H "Authorization: Bearer $TOOL_INDEXER_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "script": {
      "tasks": [{
        "code_uuid": "approved-code-uuid",
        "description": "Print a greeting",
        "args": {"message": "Hello"},
        "depends_on": []
      }],
      "missing_information": []
    }
  }'
```

The endpoint returns HTTP 202 and a job `uuid`. Poll
`GET /functions/jobs/<uuid>` for its status and result. A failed job caused by
an ambiguous graph entity can be continued with
`POST /functions/jobs/<uuid>/resume` with either
`{"uuid": "<candidate UUID>"}` or `{"create_distinct": true}`.
Each worker accepts up to four concurrent script jobs. Completed and failed
jobs are eligible for cleanup after 24 hours; cleanup runs periodically from
the Gunicorn worker configuration in [`gunicorn_conf.py`](./gunicorn_conf.py).
Bash Code runs with a 300-second timeout.

## Saved plans

Use the singular `/script` routes to save and retrieve reusable plans:

- `POST /script` with `name`, `description`, and `plan`
- `GET /script` to list plans (`kind=script`, `plain`, or `all`)
- `GET /script/<uuid>` to retrieve a saved plan

The separate `POST /neo4j/create_script` route creates a plain Script graph
entity; it does not save an executable plan.

## API reference

Paths below are relative to `/scheduler/v1`.

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/function_indexer/run` | Generate function metadata; optionally sync the Neo4j catalog |
| `POST` | `/neo4j/create_function` | Register a function |
| `POST` | `/neo4j/create_function_edge` | Create an allowed graph relationship |
| `GET` | `/neo4j/approved/list` | List Code nodes |
| `POST` | `/neo4j/update_pending` | Submit a Bash script for review |
| `POST` | `/neo4j/approve_pending` | Approve a Review and activate it as Code |
| `POST` | `/neo4j/create_code` | Create Code directly, bypassing review |
| `POST` | `/functions/generate` | Generate a plan from a prompt |
| `POST` | `/functions/generate-debug` | Inspect function matching for a prompt |
| `POST` | `/functions/execute` | Execute a plan or generate and execute from a prompt |
| `POST` | `/functions/job` | Decompose a prompt into matched and pending steps |
| `POST` | `/functions/jobs` | Start a background plan |
| `GET` | `/functions/jobs/<job_id>` | Get a background job's status and result |
| `POST` | `/functions/jobs/<job_id>/resume` | Resume an eligible failed job |
| `POST` | `/functions/job/<job_id>/update-approval` | Update a prompt job after approval |
| `POST` | `/functions/from-prompt` | Run the tracked prompt workflow |
| `POST` | `/functions/approve-and-execute` | Approve proposals, regenerate, optionally execute |
| `GET` / `POST` | `/script` | List or save scripts/plans |
| `GET` | `/script/<uuid>` | Retrieve a saved plan |
| `POST` | `/tools/proposals/check` | Check a tool proposal |
| `POST` | `/tools/proposals/approve/<uuid>` | Approve a tool proposal |
| `GET` | `/tools/proposals/<uuid>` | Retrieve a tool proposal |
| `POST` | `/neo4j/create_script` | Create a plain Script graph entity |
| `POST` | `/neo4j/has_script` | Link a person to a Script |
| `POST` | `/neo4j/create_person` | Create or resolve a Person |
| `POST` | `/neo4j/create_organization` | Create or resolve an Organization |
| `POST` | `/neo4j/create_document` | Create or resolve a Document |
| `POST` | `/neo4j/create_location` | Create or resolve a Location |
| `POST` | `/neo4j/create_event` | Create or resolve an Event |
| `POST` | `/neo4j/knows` | Create a KNOWS relationship |
| `POST` | `/neo4j/worked_for` | Create a WORKED_FOR relationship |
| `POST` | `/neo4j/lives_in` | Create a LIVES_IN relationship |
| `POST` | `/minio/upload_file` | Upload a local file to object storage |
| `POST` | `/minio/download_file` | Download an object to a local file |
| `POST` | `/minio/delete_file` | Delete an object |
| `POST` | `/minio/delete_prefix` | Delete objects under a prefix |
| `POST` | `/minio/list_files` | List objects under a prefix |
| `POST` | `/minio/list_prefix` | List prefix contents with details |
| `POST` | `/sleep` | Sleep utility endpoint |
| `GET` | `/machine/state` | Get machine state |

Both proposal approval endpoints require an `approved_by` identifier. The
`/tools/proposals/approve/<uuid>` endpoint now returns a `code_uuid` rather
than creating a generated HTTP wrapper. For `/functions/approve-and-execute`,
include `approved_by` when supplying `proposal_uuids`; approval errors are
reported rather than silently skipped. This endpoint defaults to executing the
regenerated plan; set `auto_execute` to `false` to inspect it first.

## Code layout

- [`api.py`](./api.py) initializes the Flask application and imports route
  handlers.
- [`routes/`](./routes/) contains endpoint modules: `functions.py`, `scripts.py`,
  `graph.py`, `storage.py`, `system.py`, and shared `context.py`.
- [`functions/`](./functions/) contains plan generation, task execution,
  arguments, job handling, indexing, Bash review, and proposal logic.
- [`storage/`](./storage/) contains Neo4j and MinIO storage implementations and
  handlers.
- [`utils/`](./utils/) contains API, environment, debug, and performance
  helpers.
- [`tests/`](./tests/) contains the current automated tests. JSON fixtures for
  graph and saved-script tests are under [`tests/plan_examples/`](./tests/plan_examples/).
  Generated approved-function exports use `tests/generated_function_examples/`.

Run the scheduler tests from the source root (the directory containing
`scheduler/`):

```bash
python -m pytest scheduler/tests -q
```
