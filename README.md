# Local Paperless-ngx MCP

A local [FastMCP](https://gofastmcp.com/) server for the
[Paperless-ngx REST API](https://docs.paperless-ngx.com/api/). It connects
MCP-capable clients to your own Paperless-ngx instance over `stdio`.

## Features

- Check connectivity, Paperless version, and API version.
- Search documents by simple query, title, Paperless advanced syntax, or
  similarity.
- Combine text or similarity search with dates, tags, correspondents, document
  types, storage paths, and custom field values.
- Retrieve document metadata, OCR text, and optional file checksums.
- Save document previews and downloads locally, or upload one selected file and
  check its import result.
- List tags, correspondents, document types, storage paths, custom fields,
  mail rules, saved views, and workflows with compact pagination.
- Compare Paperless classifier and AI suggestions without applying them.
- Inspect compact task-queue aggregates and native archive statistics.
- Assess organization quality across the archive and find missing metadata.
- Create, rename, and configure organization objects.
- Assign correspondents, document types, and storage paths in batches.
- Add or remove tags without replacing unrelated tags.
- Set or remove selected custom field values in batches.
- Update selected document metadata and create document notes.
- Configure and verify a default intake workflow for new documents.

## Requirements

- Python 3.11 or later
- [`uv`](https://docs.astral.sh/uv/)
- A reachable Paperless-ngx instance with an API token

Create the token in Paperless-ngx under **Profile → API Token**.

## Install from GitHub Releases

Install the desired release wheel as a local `uv` tool. Replace the version in
the URL when installing a newer release:

```bash
uv tool install "https://github.com/frankherchet/local-paperless-ngx-mcp/releases/download/v0.12.0/local_paperless_ngx_mcp-0.12.0-py3-none-any.whl"
paperless-ngx-mcp setup
```

The setup wizard asks for the URL and API token without echoing the token,
validates the connection, and saves the configuration only after validation.
Write tools are enabled by default; use `paperless-ngx-mcp setup --read-only`
to keep the server in read-only mode.

See [CHANGELOG.md](CHANGELOG.md) for release details and upgrade-relevant changes.

New configurations use REST API v10 by default. Persist another version during
setup when needed:

```bash
paperless-ngx-mcp setup --api-version 10
```

Moving documents to the trash and queuing OCR reprocessing use dedicated
endpoints available in Paperless-ngx 3.x.

The local JSON configuration file is not encrypted. On macOS and Linux the
server enforces `0600` file permissions; on Windows it is placed in the user's
AppData directory. Show its location and a masked configuration with:

```bash
paperless-ngx-mcp config show
```

To migrate an existing configuration once without changing the source file:

```bash
paperless-ngx-mcp setup --from-env /absolute/path/to/.env
```

To upgrade, install a newer release wheel with `--force`. Before uninstalling,
run `paperless-ngx-mcp config reset` if you also want to remove local
credentials.

## Check the connection

```bash
paperless-ngx-mcp doctor
```

The command uses the same saved configuration and environment overrides as the
MCP server. It makes one authenticated, read-only request and prints the
Paperless version, requested and server-maximum REST API versions, visible
document count, and MCP read-only mode. It does not start the MCP server,
change the configuration, or print the token or remote error bodies.

Exit codes: `0` for a verified connection, `1` for a connection or API failure,
and `2` for missing or invalid local configuration.

## Run the server

After setup, start a stdio MCP server with:

```bash
paperless-ngx-mcp
```

When launched interactively without configuration, the command opens the setup
wizard and exits afterward. When a non-interactive MCP client such as Codex
starts it without configuration, it exits with a clear setup hint instead:
stdin and stdout are reserved for the MCP protocol.

## Develop from the repository

For development rather than installing a release:

```bash
git clone https://github.com/frankherchet/local-paperless-ngx-mcp.git
cd local-paperless-ngx-mcp
uv sync --extra dev
uv run paperless-ngx-mcp setup
uv run fastmcp run fastmcp.json
```

## Configure an MCP client

For a local MCP client such as the Codex app, launch the pinned release through
the `uv` executable. `uv` then owns the Python runtime and recreates the isolated
tool environment if the previous interpreter disappears. Use `which uv` on
macOS/Linux or `where uv` on Windows to find the absolute executable path.

```json
{
  "mcpServers": {
    "paperless-ngx": {
      "command": "<UV-BIN>/uv",
      "args": [
        "tool",
        "run",
        "--python",
        "3.13",
        "--managed-python",
        "--from",
        "https://github.com/frankherchet/local-paperless-ngx-mcp/releases/download/v0.12.0/local_paperless_ngx_mcp-0.12.0-py3-none-any.whl",
        "paperless-ngx-mcp"
      ]
    }
  }
}
```

Do not point an MCP client at a repository-local `.venv`: its launcher embeds
the interpreter path used when the environment was created. Update the pinned
wheel URL when upgrading Paperless-MCP.

### Install the plugin in Codex, Claude Code, or OMP

Complete the MCP setup above, then install the plugin from GitHub. In Codex:

```bash
codex plugin marketplace add frankherchet/local-paperless-ngx-mcp --ref main
codex plugin add paperless-ngx@local-paperless-ngx-mcp
```

In Claude Code, run these slash commands:

```text
/plugin marketplace add frankherchet/local-paperless-ngx-mcp
/plugin install paperless-ngx@local-paperless-ngx-mcp
```

In OMP, run:

```bash
omp plugin marketplace add frankherchet/local-paperless-ngx-mcp
omp plugin install paperless-ngx@local-paperless-ngx-mcp
```

Restart the OMP session or run `/reload-plugins` to load the installed skill and
MCP server.

The plugin bundles the resilient MCP launch and a `paperless-inbox` skill that
teaches agents how to handle requests such as "Sort my Paperless inbox" without
authorizing document deletion or unrelated archive cleanup. It derives the inbox
from the `Standard-Eingang – neue Dokumente` workflow and asks the user to choose
a storage path when that workflow is not configured unambiguously. Update the
marketplace and reinstall the plugin to pick up later plugin versions.
The inbox skill checks queued metadata writes with `get_task` before moving
each affected document out of the inbox, and confirms the move before reporting
it as complete.

The server never reads `.env` files automatically. For CI, containers, or
headless environments, pass `PAPERLESS_URL` and `PAPERLESS_TOKEN` explicitly
as process environment variables. They must always be supplied together and
override the local configuration file. `PAPERLESS_API_VERSION`,
`PAPERLESS_REQUEST_TIMEOUT_MS`, `PAPERLESS_READ_ONLY`, and
`PAPERLESS_TRANSFER_DIR` can also be overridden explicitly.

## Available tools

| Tool | Purpose | Writes to Paperless |
| --- | --- | --- |
| `paperless_status` | Check connectivity, versions, and document count | No |
| `search_documents` | Combine text or similarity search with metadata and custom field filters | No |
| `get_document` | Retrieve document metadata, OCR text, and optional file checksums | No |
| `preview_document` / `download_document` | Save a preview or download to the local transfer folder | No (creates a local file) |
| `import_document` | Upload one selected file, returning the task ID and confirmed document ID when available | Yes |
| `get_document_import_status` | Check an existing import task without re-uploading | No |
| `get_document_history` | Retrieve compact, paginated audit history; full changes are opt-in | No |
| `get_document_suggestions` | Read classifier and optional AI suggestions | No |
| `get_task` | Retrieve one Paperless background task by ID | No |
| `list_active_tasks` | List pending and running background tasks | No |
| `get_task_overview` | Return task status counts, recent aggregates, and active tasks | No |
| `get_archive_statistics` | Return native Paperless archive statistics | No |
| `list_metadata` | List compact organization objects, mail rules, and workflows; full detail is opt-in | No |
| `list_workflows` / `get_workflow` | Paginate or retrieve nested workflows | No |
| `create_workflow` / `update_workflow` | Create or patch nested Paperless workflows | Yes |
| `delete_workflow` | Preview or, after approval, delete a workflow | Optional |
| `configure_default_intake` | Configure the default intake for new documents only | Optional |
| `verify_default_intake` | Validate the default intake configuration without writing | No |
| `get_organization_overview` | Summarize usage, duplicates, and metadata gaps | No |
| `find_documents_missing_metadata` | Find documents missing selected metadata | No |
| `find_documents_by_metadata` | Find documents linked to an organization object | No |
| `create_organization_item` | Create an organization object | Yes |
| `update_organization_item` | Rename or configure an organization object | Yes |
| `bulk_edit_objects` | Use `/api/bulk_edit_objects/` with a preview and safety checks | Optional |
| `set_document_metadata_field` | Set or clear a correspondent, type, or storage path | Yes |
| `modify_document_tags` | Add or remove tags | Yes |
| `modify_document_custom_fields` | Set or remove selected custom field values on multiple documents | Yes |
| `list_trashed_documents` | List recoverable trash contents | No |
| `move_documents_to_trash` | Move documents to recoverable trash | Yes |
| `restore_documents_from_trash` | Restore documents from trash | Yes |
| `reprocess_documents` | Queue document reprocessing with Paperless' configured OCR mode | Yes |
| `update_document` | Change supported document fields through REST PATCH | Optional |
| `document_notes` | List or create document notes | Optional |

`update_document` and other write tools require
`PAPERLESS_READ_ONLY=false`. The setup wizard enables this by default; use
`setup --read-only` or a process environment override to force read-only mode.

On Paperless-ngx 3.5+, document bulk writes can return `result: "OK"` and
`task_id`. This means the job was queued, not completed. Check `get_task` for
`SUCCESS` before relying on the change. For OCR reprocessing, a successful
dispatch task can still have separate OCR tasks running.

Even when writes are enabled, the MCP cannot permanently delete documents:

- It does not register a document-delete tool.
- The API client blocks HTTP `DELETE` requests for documents.
- Emptying Paperless trash is explicitly blocked.
- Unsupported bulk methods such as `merge` and `delete_pages` are rejected.
- `move_documents_to_trash` uses only Paperless' recoverable trash.
- `reprocess_documents` never changes the server-wide OCR configuration. Set
  `PAPERLESS_OCR_MODE=redo` or `force` in Paperless itself, then use the tool
  to queue the selected documents.

Workflow objects can be deleted only through `delete_workflow`, which defaults
to `dry_run=true`. This never affects existing documents or trash.

### Combined document search

Pass `created_from` and `created_to` as inclusive `YYYY-MM-DD` dates. `tag_ids`
requires all listed tags; `exclude_tag_ids` excludes documents with any of the
listed tags. Add `correspondent_id`, `document_type_id`, `storage_path_id`,
or `custom_field_query` as needed. These filters combine with each other, with
all search modes, and with pagination. Leave the text query empty for a
filter-only search.

### Local file transfers

Set `PAPERLESS_TRANSFER_DIR` in the MCP process environment (or import it
with `setup --from-env`). Use the absolute, canonical path of an existing
private folder dedicated to transfers. On macOS and Linux, use mode `0700`
and trusted parent directories. On Windows, use a private ACL on a local drive,
for example in a dedicated subfolder of your user profile. The server verifies
permissions before each transfer. Do not use a shared, synced, or symlinked
directory, or use a folder containing unrelated files.

`preview_document` and `download_document` save a new file and return
`document_id`, `version_id`, `file_path` (absolute), `file_name`, `mime_type`,
and `size_bytes`; they do not open it or place its bytes in the chat. The file
is stored byte for byte as Paperless serves it. Use `original=true` when the
uploaded resolution matters, such as for large drawings: OCR processing can
alter the images in the archive copy.

The MCP client must be able to reach the same folder. A client with a
filesystem sandbox needs it as a writable root; for Codex:

```toml
[sandbox_workspace_write]
writable_roots = ["/absolute/path/to/transfer-folder"]
```

If the server runs in a container, mount the folder at the same absolute path
inside and outside (`-v /srv/paperless-transfer:/srv/paperless-transfer`) and
run the server with the folder owner's user ID. Otherwise the returned
`file_path` does not exist for the client, or the permission check fails.
Paperless uses the archive copy when available unless `original=true`.
Pass `version_id` to select a particular file version on servers that
support document versions. These tools work in read-only mode because they
do not change Paperless, but they still write a local file. Delete saved copies
locally when no longer needed.

To import, put only the file you want to send into the folder and pass its exact
`filename` to `import_document`. The tool requires write access and never
removes the local file. Paperless applies its normal intake workflow. Only
`state: imported` confirms a new `document_id`. If the response is pending or
not found, keep the `task_id` and call `get_document_import_status` instead of
uploading again. Duplicates and jobs that finish without reporting a new
document are not reported as imports. `wait_seconds` is `0` (one status check)
to `60` seconds; import defaults to 10 seconds, status checks default to zero.

### Custom fields

Pass a [Paperless filter array](https://github.com/paperless-ngx/paperless-ngx/blob/v3.5.1/docs/api.md#filtering-by-custom-fields)
as `search_documents.custom_field_query`, for example `["paid", "exact", false]`.
Paperless-ngx 3.4+ also supports relative dates, such as
`["due", "range", ["today", "in 30 days"]]`.

Use `list_metadata(object_type="custom_fields")` to find field IDs. For example,
`modify_document_custom_fields(document_ids=[42, 43], set_values={"7": false}, remove_field_ids=[9])`
sets field 7 and removes field 9 on both documents. Use `null` to assign an
empty value instead of removing the field. Unlisted fields on the selected
documents are unchanged. On Paperless-ngx 3.5.1, replacing or clearing a
document-link value can leave stale reciprocal links. Remove the field first,
confirm that job with `get_task`, then assign new links if needed.

### Default intake for new documents

`configure_default_intake(storage_path_id=18, dry_run=true)` plans an
MCP-owned workflow for all newly added documents. The workflow deliberately has
the stable name `Standard-Eingang – neue Dokumente`; keeping this existing name
prevents upgrades from creating a second intake workflow. It uses the
`Document Added` trigger and assigns the selected storage path. Existing
documents are never changed.

The function is idempotent: it creates only this workflow, or updates only this
workflow when its definition differs from the intended configuration. It leaves
all other workflows unchanged and orders itself after existing storage-path
assignments. Inspect the dry run first, then repeat with `dry_run=false` to
apply it. `verify_default_intake()` checks the name, enabled state, trigger,
storage path, and absence of filters without writing.

### Safe cleanup of organization objects

Unused tags, correspondents, document types, and storage paths can be removed
with the REST-oriented `bulk_edit_objects` tool. It represents
`POST /api/bulk_edit_objects/` using the API fields `objects`, `object_type`,
and `operation`, and applies central safety checks:

1. The default `dry_run=true` checks `document_count`, workflow triggers, and
   workflow actions. For tags, child tags are also treated as references.
2. Show the preview to the user and obtain explicit approval.
3. Repeat the same request with `dry_run=false`; reference checks run again
   immediately before deletion, and the complete request fails if an entry is
   used or no longer exists.

The MCP marks this bulk tool as destructive. For `operation=delete`, it allows
only the four organization-object types above. It cannot delete documents,
custom fields, saved views, or other object types.

`list_metadata(object_type="workflows", detail="full")` returns full triggers
and actions for manual review. The deletion guard repeats the same
workflow-reference checks on the server. If workflows cannot be read, the check
fails and nothing is deleted. Mail rules are exposed read-only and compactly;
mail accounts are intentionally unavailable because their REST records can
contain credentials.

For safe duplicate checking, call `get_document` with
`include_file_metadata=true`. Its `file_metadata` response includes
`original_checksum` and `archive_checksum`. `document_notes` represents GET and
POST operations for `/api/documents/{id}/notes/`; deleting notes is unavailable
because of the global HTTP-`DELETE` safeguard.

### AI-assisted organization review

The analysis tools do not load OCR content. A useful first prompt in an
MCP-capable chat is:

> Review my Paperless organization using `get_organization_overview`. Assess
> tags, correspondents, document types, storage paths, custom fields, and saved
> views. Treat unused entries only as review candidates; do not propose deletions
> yet.

For detailed review, the model can paginate through each object type using
`list_metadata`. `find_documents_missing_metadata` provides compact document
metadata for missing assignments without sending OCR text.

MCP responses favor structured, compact data. Lists omit Paperless pagination
URLs and its potentially large `all` ID collection. Metadata defaults to
`detail="compact"`; use `detail="full"` only for a record that needs exact REST
fields. Document history defaults to ten entries per page and replaces OCR text
changes with before/after character counts. The structured result is not
duplicated as JSON in the MCP text block, so clients must support standard MCP
`structuredContent` responses.

Recommended workflow:

1. Create an analysis and cleanup plan in read-only mode.
2. Have the user approve the proposed target structure.
3. Enable write mode with `paperless-ngx-mcp setup` if needed, then restart the
   MCP server.
4. Apply changes in small batches and verify each one.
5. Preview unused organization-object removal with
   `bulk_edit_objects(dry_run=true)`, obtain confirmation, and repeat the same
   call with `dry_run=false`.

## Development

```bash
uv run ruff format .
uv run ruff check .
uv run mypy
uv run pytest
```

Run every check at once:

```bash
uv run ruff format --check . \
  && uv run ruff check . \
  && uv run mypy \
  && uv run pytest
```

## Security

The server uses `stdio` only, and search results omit full OCR text. See
[SECURITY.md](SECURITY.md) for credential storage, mutation guarantees, and
vulnerability reporting.
