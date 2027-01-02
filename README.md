# Atomised

Design physical products with the AI you already use. Start with an idea, sketch, manuscript, model or existing artwork. Plan one object or work through a whole set, down to the pieces that need to fit together.

[Start a project](https://atomised.ai/ideas) · [Product design skill](skills/atomised/SKILL.md) · [See examples](https://atomised.ai/agents)

## What could you make?

- [A travel game](https://atomised.ai/ideas#game) — scale the board, check pawn sizes and fit everything into one box.
- [A floating village](https://atomised.ai/mug-mockup#m1?front=harbour-day&back=harbour-night&size=large) — turn the mug from day to night and see the same illustration on a print and a notebook.
- [A club collection](https://atomised.ai/ideas#club) — adapt an emblem to shirts, stickers, mugs and prints.
- [A custom insert](https://atomised.ai/ideas#tray) — use measured dimensions to plan a fitted 3D part.
- [A miniature painting kit](https://atomised.ai/ideas#paint) — design the figure, brush holder and guide.
- [A keepsake](https://atomised.ai/ideas#trip) — turn a favourite route into a relief map or pendant.

The plugin gives your assistant a design skill for building a reusable project brief, checking dimensions and identifying what still needs a physical test. You can turn a story into an illustrated book and download a reading PDF. For a mug, the assistant can plan the right artwork format, show a preview and revise it with you. Agents with image and file tools can share a small generated artwork copy with permission for one hour. Physical orders are simulated.

> Turn my tabletop game into a pocket edition. Give me a parts list, show how the board folds and tell me which measurements would confirm that it fits.

[Make a book](https://atomised.ai/books) · [Choose your assistant](https://atomised.ai/connect) · [Privacy](https://atomised.ai/privacy) · [Terms](https://atomised.ai/terms)

## Try it without a connection

Open the [sample project](https://atomised.ai/sample.atomised.json) in Books or paste your own text. A compatible assistant can also create a file using the [skill](skills/atomised/SKILL.md) and [schema](book.schema.json). The browser editor keeps your draft local.

> Turn my story into an editable Atomised project. Preserve my wording and give me the file to open in Books.

## Try a connected book

Review the connection and refresh your tools. Ask for the book guide, then try this request.

> Use Atomised to preview the sample storybook. Show me the proof link and stop there.

> Make a fictional book about a lighthouse that gets lost. Use the preset scenes, show me the proof and stop before ordering.

> In that proof, give spread four a starlit sky and change its line to “For once, the lighthouse let the stars lead.” Show me the updated edition.

## Help and security

If the tools are missing, refresh the session, check that the plugin is enabled and check for a duplicate server. If an administrator has disabled remote tools, use the browser editor. Start from a saved project if a hosted link has expired.

Use [GitHub issues](https://github.com/Quolo-OU/atomised-agents/issues) for support. Report security issues [privately](https://github.com/Quolo-OU/atomised-agents/security/advisories/new). Keep any book references, private files and personal details out of reports.

## What to expect

The hosted pilot is for fictional, non-sensitive text only. Anyone with a proof link can read the book and simulate confirmation. Unconfirmed links last one hour and mock receipts last one day. **No payment or physical delivery.** Never include proof links or personal details in issues.

## Connect one way

For physical design, choose a plugin with the design skill or open the [agent guide](https://atomised.ai/agents). See [installation and checks](https://atomised.ai/install).

The remote book server is hosted at `https://mcp.atomised.ai/mcp` using Streamable HTTP. No API key or local server is needed. Check for an existing connection before adding one.

| Client | Setup |
| --- | --- |
| ChatGPT | [Add a custom server](https://atomised.ai/connect#chatgpt) where enabled |
| Claude and Claude Duet | [Set up a Claude connector](https://atomised.ai/connect#claude) |
| Cursor | [Open the installation link](https://atomised.ai/connect#cursor) |
| GitHub Copilot | [Open in VS Code](https://atomised.ai/connect#copilot) or [install with Copilot CLI](https://atomised.ai/install#copilot-cli) |
| Meta Muse Code | [Remote configuration](https://atomised.ai/connect#muse) |
| Gemini CLI | `gemini extensions install https://github.com/Quolo-OU/atomised-agents` on supported accounts |
| Google Antigravity | `agy plugin install https://github.com/Quolo-OU/atomised-agents` |
| Claude Code | `claude plugin marketplace add Quolo-OU/atomised-agents` then `claude plugin install atomised@atomised-tools` |
| Codex | `codex plugin marketplace add Quolo-OU/atomised-agents` then `codex plugin add atomised@atomised-tools` |

The plugins contain instructions and remote server definitions. There are no installation scripts or local processes. These are direct distribution options. Official directory availability varies by client.
