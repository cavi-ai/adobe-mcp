# Cavi Adobe MCP

## Keep the magic editable.

![A paper theatre with a fox arranging a whale and stars](https://cavi-ai.xyz/docs-assets/adobe-mcp/8f15764d07de378f274e8f8135fbdc855d847074/media/adobe-mcp-hero.png)

[![PyPI weekly downloads](https://img.shields.io/pypi/dw/cavi-adobe-mcp?label=PyPI%20downloads%2Fweek)](https://pypi.org/project/cavi-adobe-mcp/)

Tell your assistant what to change. Keep the Photoshop layers, Illustrator paths and Animate timeline.

Cavi Adobe MCP connects your MCP client to native Adobe projects through application-specific local servers, with editable working copies and supported animation and render handoffs.

Ask for outcomes in your own words:

- “Make a working copy of this illustration, add editable text and export a preview.”
- “Build an Animate timeline from this artwork, then export its frames.”
- “Export the Animate frames and make a review movie.”

Four local servers cover different jobs: Photoshop authoring; Illustrator authoring; Animate timeline authoring and review movies; and Dimension inspection and rendering. Their capabilities differ by application.

[Start with one Photoshop working copy](#first-task-inspect-a-photoshop-working-copy).

## The Adobe suite

Each larger application has its own package. Install the ones you use.

| Applications | Package | Install |
|---|---|---|
| Photoshop, Illustrator, Animate, Dimension | Cavi Adobe MCP (this repository) | `uv tool install cavi-adobe-mcp` |
| Character Animator | [Cavi Character Animator MCP](https://cavi-ai.xyz/products/character-animator-mcp/) | `uv tool install cavi-character-animator-mcp` |
| After Effects | [Cavi After Effects MCP](https://cavi-ai.xyz/products/after-effects-mcp/) | `uv tool install cavi-after-effects-mcp` |
| Premiere Pro | [Cavi Premiere MCP](https://cavi-ai.xyz/products/premiere-mcp/) | `uv tool install cavi-premiere-mcp` |
| Substance 3D Painter, Designer, Sampler | [Cavi Substance MCP](https://cavi-ai.xyz/products/substance-mcp/) | `uv tool install cavi-substance-mcp` |

## Requirements

- macOS, Python 3.15+ and [uv](https://docs.astral.sh/uv/).
- The licensed Adobe applications you use, installed and signed in.
- Automation access for the MCP host to control the application (Photoshop,
  Illustrator, Animate).
- Animate also uses a small native helper compiled on first use,
  which needs the Swift command-line compiler (`xcode-select --install`) and existing
  Accessibility access.
- Dimension also uses a Swift helper compiled on first use, which needs the same compiler and existing
  Accessibility, Screen Recording and input-event access.
- `ffmpeg` and `ffprobe` on `PATH` or in Homebrew's directory for review movies.

## Install

```sh
uv tool install cavi-adobe-mcp
```

The package installs four commands:

| Command | Application |
|---|---|
| `cavi-photoshop-mcp` | Photoshop |
| `cavi-illustrator-mcp` | Illustrator |
| `cavi-animate-mcp` | Animate and review movies |
| `cavi-dimension-mcp` | Dimension |

Register the servers you need in your MCP client and set the workspace:

```json
{
  "mcpServers": {
    "adobe-photoshop": {
      "command": "cavi-photoshop-mcp",
      "env": {"CAVI_ADOBE_WORKSPACE": "/Users/me/Art"}
    },
    "adobe-illustrator": {
      "command": "cavi-illustrator-mcp",
      "env": {"CAVI_ADOBE_WORKSPACE": "/Users/me/Art"}
    }
  }
}
```

## First task: inspect a Photoshop working copy

Use the `adobe-photoshop` server above with your already running, licensed
Photoshop. Put a PSD you own at `input.psd` inside the configured workspace and
create a `copies` directory. Choose a destination that does not exist.

Call these MCP tools in order:

1. `photoshop_status` with `{}`. Check the reported app and version, and make
   sure `running` is `true`. Start Photoshop manually if needed.
2. `photoshop_open_copy` with
   `{"source":"input.psd","destination":"copies/review.psd"}`.
   Keep the returned `session_id` and document identity.
3. `photoshop_inspect` with `{"session_id":"<returned-session-id>"}`.
   Verify the document and layer identities in Photoshop before editing.
4. `photoshop_close_copy` with the same `session_id` to close the owned
   document without another save.

The saved copy remains at `copies/review.psd`, and `input.psd` stays unchanged.
If an operation reports an unknown outcome, inspect Photoshop and the ownership
journal before another mutation.

## Configuration

| Variable | Meaning |
|---|---|
| `CAVI_ADOBE_WORKSPACE` | Absolute directory every tool path is relative to. Required. |
| `CAVI_PHOTOSHOP_APP` | The Photoshop `.app` to use. |
| `CAVI_ILLUSTRATOR_APP` | The Illustrator `.app` to use. |
| `CAVI_ANIMATE_APP` | The Animate 2024 `.app` to use. |

Without an override each server uses the newest installed version under `/Applications`
with the application's bundle identifier. An override is final: one that names another
application is refused with `APP_IDENTITY_MISMATCH`. Dimension is driven only at
`/Applications/Adobe Dimension/Adobe Dimension.app`.

Ownership records live inside the workspace (`.adobe-authoring/`, `.animate-authoring/`,
`.dimension-authoring/`); keep them private.

<details>
<summary>Application reference</summary>

Photoshop supports inspection, owned copies, canvas and layer edits, text, paths, masks and PNG export, and runs Generative Fill from a prompt, Remove Background and Generative Upscale; Generative Fill and Generative Upscale use the signed-in Creative Cloud account and spend generative credits, and Photoshop's one-time Generative Credits notice must be acknowledged in the application first. Illustrator supports inspection, owned copies, layer edits, text, paths, masks and SVG or PNG export. Animate supports editable timelines, frame export and review movies made with FFmpeg. Dimension supports inspection and rendering.

Keep workspace ownership records private. Each native operation is recorded before it runs. If an operation reports an unknown outcome, inspect the application and outputs or reconcile the recorded operation before trying again.

</details>

## Development

```sh
uv sync --locked --dev
uv run --locked python -m unittest discover -s tests
uv run --locked ruff check .
```

Evaluation configuration is in [evals](evals/).

## Documentation

Product documentation is in [docs/adobe-mcp/source](docs/adobe-mcp/source/). Build and verify it with
`uv run --locked python -m scripts.docs.build` and `uv run --locked python -m scripts.docs.verify`.

## Help and contributions

Report a reproducible problem in [Issues](https://github.com/cavi-ai/adobe-mcp/issues)
with the package version, application version, tool, error and expected result.
Keep document contents, private paths and ownership journals out of public reports.
For changes, include the relevant development checks below your description.

## License

MIT. Adobe, Photoshop, Illustrator, After Effects, Premiere Pro, Substance 3D, Animate, Character Animator and Dimension are trademarks of Adobe Inc.; this project is not affiliated with Adobe.
