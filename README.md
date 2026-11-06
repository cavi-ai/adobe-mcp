# Cavi Adobe MCP

Local MCP servers for Adobe Photoshop, Illustrator, After Effects, Animate, Character
Animator and Dimension. Each server edits owned copies of documents inside one
workspace, records every native operation before it runs, and reports an uncertain
outcome as unknown instead of retrying it.

[Start with one Photoshop working copy](#first-task-inspect-a-photoshop-working-copy),
or choose the server for your application below. Requires macOS and your own
installed, licensed Adobe application.

- **Photoshop, Illustrator, After Effects and FFmpeg review movies:**
  `cavi-adobe-authoring-mcp`.
- **Animate:** `cavi-animate-mcp`.
- **Character Animator:** `cavi-character-animator-mcp`.
- **Dimension:** `cavi-dimension-mcp`.

Startup and tool discovery never launch an application. A tool reaches an application
only when it is called, and only an application that is already installed and licensed.

## Requirements

- macOS and [uv](https://docs.astral.sh/uv/). The [published 0.3.0 package](https://pypi.org/project/cavi-adobe-mcp/0.3.0/) requires Python 3.11+; the current source checkout requires Python 3.15+. These source docs may describe newer behavior.
- The Adobe applications you use, installed and signed in. No license or account is
  supplied by these servers.
- Automation access for the MCP host to control the application (Photoshop,
  Illustrator, Animate). The servers never request permissions; they report a denial.
- Animate and Character Animator also use a small native helper compiled on first use,
  which needs the Swift command-line compiler (`xcode-select --install`) and existing
  Accessibility access. Character Animator capture also needs Screen Recording access.
- `ffmpeg` on `PATH` for review movies.

## Install

```sh
uv tool install cavi-adobe-mcp
```

Register the servers you need in your MCP client and set the workspace:

```json
{
  "mcpServers": {
    "adobe-authoring": {
      "command": "cavi-adobe-authoring-mcp",
      "env": {"CAVI_ADOBE_WORKSPACE": "/Users/me/Art"}
    }
  }
}
```

## First task: inspect a Photoshop working copy

Use the `adobe-authoring` server above with your already running, licensed
Photoshop. Put a PSD you own at `input.psd` inside the configured workspace and
create a `copies` directory. Choose a destination that does not exist.

Call these MCP tools in order:

1. `adobe_status` with `{"application":"photoshop"}`. Check the reported app,
   version and `running` value. Status inspects installation and process state;
   it does not launch Photoshop or prove that a document is usable.
2. `adobe_open_copy` with
   `{"application":"photoshop","source":"input.psd","destination":"copies/review.psd"}`.
   Keep the returned `session_id` and document identity.
3. `adobe_inspect` with
   `{"application":"photoshop","session_id":"<returned-session-id>"}`.
   Check the actual document and layer identities before choosing an edit.
4. When finished, call `adobe_close_copy` with the same `application` and
   `session_id` to close only that owned copy. Closing does not save
   undispatched changes.

The result to check is an owned PSD copy with an inspectable document, while
the source PSD remains the input. Verify the returned copy in Photoshop
before editing. If an operation is `unknown`, inspect the application and
journal before another mutation.

## Configuration

| Variable | Meaning |
|---|---|
| `CAVI_ADOBE_WORKSPACE` | Absolute directory every tool path is relative to. Required. |
| `CAVI_ADOBE_DATA` | Private server state: native helper builds and Character Animator journals. Defaults to `~/.local/share/cavi-adobe-mcp`. |
| `CAVI_PHOTOSHOP_APP` | The Photoshop `.app` to use. |
| `CAVI_ILLUSTRATOR_APP` | The Illustrator `.app` to use. |
| `CAVI_ANIMATE_APP` | The Animate 2024 `.app` to use. |
| `CAVI_CHARACTER_ANIMATOR_APP` | The Character Animator `.app` to use. |

Without an override each server uses the newest installed version under `/Applications`
with the application's bundle identifier. An override is final: one that names another
application is refused with `APP_IDENTITY_MISMATCH`. Dimension is driven only at
`/Applications/Adobe Dimension/Adobe Dimension.app`.

Ownership records live inside the workspace (`.adobe-authoring/`, `.animate-authoring/`);
keep them private.

## Tools

- Authoring: `adobe_status`, `adobe_inspect`, `adobe_open_copy`, `adobe_create_canvas`,
  `adobe_edit_layers`, `adobe_resize_image`, `adobe_add_group`, `adobe_place_image`, `adobe_add_rectangle`,
  `adobe_add_path`, `adobe_add_text`, `adobe_apply_mask`, `adobe_fonts`, `adobe_export`,
  `adobe_close_copy`, `adobe_operation_control`, `after_effects_render`,
  `media_review_movie`.
- Animate: `animate_status`, `animate_inspect`, `animate_open_copy`,
  `animate_create_from_png`, `animate_set_stage_size_from_source`, `animate_edit_timeline`,
  `animate_export_frames`, `animate_close_copy`, `animate_operation_control`.
- Character Animator: `character_status`, `session_control`, `project_select`,
  `project_save_copy`, `inspect`, `capture`, `scene_action`, `scene_export`,
  `import_media`, `export_inspect`, `export_ingest`, `operation_control`.
- Dimension: `dimension_status`, `dimension_launch`, `dimension_inspect`,
  `dimension_render_start`, `dimension_render_inspect`.

`import_media` submits PSD puppets through the native Import chooser and hands WAV copies
to the already-running Character Animator app. A WAV handoff receipt is not import
confirmation; verify that the audio appears in the project's Audio rows before continuing.

For a closed Character Animator project, use `project_prepare_copy` to copy its saved
`.chproj` project and `Ch Data` tree into a new workspace destination. Pass the returned
`prepared_copy_id` to `project_open_prepared_copy`, inspect the actual
opened project root, then use `session_control(action="claim", prepared_copy_id=...)` to
establish ownership before editing. Open and claim operate on that exact prepared copy.

Every tool error returns one structured result (`code`, `outcome`, `next_action`) from
[`cavi-mcp-core`](https://github.com/cavi-ai/mcp-core). An `unknown` outcome means the
application may have changed: inspect it, or resolve the recorded operation with the
server's `operation_control` tool, before trying again.

When a pending Character Animator chooser is behind the app, the server activates the
app and rechecks the recorded process, project, and exact chooser before continuing.
For an unknown initial Save As whose app process has exited,
`operation_control(action="reconcile_copy_after_exit")` can record that the destination
is absent and no copy was verified; it does not report a successful save or a user cancellation.
For an unknown operation on a first-hand owned project, `operation_control(action="abandon_after_exit")`
archives the operation after two stable observations confirm that its original process and all Character Animator
instances have exited. The operation remains recorded as unknown; project and media files are preserved.

If Character Animator has exited and no operation is pending, release the original lease with
`session_control(action="release", lease_id=...)`. The server verifies stable process absence
and the unchanged owned project folder before removing the lease.

Interrupted native chooser calls retain bounded attempt diagnostics under `CAVI_ADOBE_DATA`.
These diagnostics do not establish completion or authorize a retry.

## Development

```sh
uv sync --locked --dev
uv run --locked python -m unittest discover -s tests
uv run --locked ruff check .
```

Tests that drive the real applications run only when their `CAVI_*_NATIVE` variable is
set; the rest use recorded responses and never launch an application.

## MCP evaluation

```sh
uv sync --locked --dev
npm install --no-audit --no-fund --package-lock=false
npm run eval
```

MCP Eval follows `cavi-ai/mcp-eval` on GitHub `main`. The protocol gate probes
the four production stdio entry points for discovery and token budgets,
pagination, declared surfaces, and protocol negotiation. The simulated gate
uses the production tool handlers with synthetic native adapters to check
status and inspection values, output schemas, and repeated read sequences.
The unit suite also checks that each simulated server rejects paths outside
the workspace and remains usable afterward.

Use `npm run eval:protocol` or `npm run eval:simulated` to run one gate.
Reports and evaluator version/source metadata are written under `.tmp/evals/`
and uploaded by CI. Set `MCPEVAL_EXECUTABLE` to use a separately built evaluator;
`MCPEVAL_SOURCE_REVISION` records its source revision when known. The npm wrapper
downloads the native release named in its distribution manifest; following
wrapper `main` alone does not build unreleased evaluator changes. These gates
do not open Adobe apps or establish installed application readiness.

## Help and contributions

Report a reproducible problem in [Issues](https://github.com/cavi-ai/adobe-mcp/issues)
with the package version, application version, tool, error and expected result.
Keep document contents, private paths and ownership journals out of public reports.
For changes, include the relevant development checks below your description.

## License

MIT. Adobe, Photoshop, Illustrator, After Effects, Animate, Character Animator and
Dimension are trademarks of Adobe Inc.; this project is not affiliated with Adobe.
