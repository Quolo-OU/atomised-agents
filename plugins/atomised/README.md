# Atomised Books

Turn an idea or manuscript into a page-turning illustrated storybook. Edit 15 spreads and download a free A5 reading PDF with two covers and 32 interior pages.

[Make a book](https://atomised.ai/books) · [Choose your assistant](https://atomised.ai/connect) · [Installation](https://atomised.ai/install) · [Privacy](https://atomised.ai/privacy)

## Try it without a connection

Open the [sample project](https://atomised.ai/sample.atomised.json) in Books or paste your own text. A compatible assistant can also create a file using the [skill](skills/atomised/SKILL.md) and [schema](https://atomised.ai/book.schema.json). The browser editor keeps your draft local.

> Turn my story into an editable Atomised project. Preserve my wording and give me the file to open in Books.

## Connect one way

The remote server is hosted at `https://mcp.atomised.ai/mcp` using Streamable HTTP. No API key or local server is needed. Check for an existing connection before adding one.

| Client | Setup |
| --- | --- |
| ChatGPT | [Add a custom server](https://atomised.ai/connect#chatgpt) where enabled |
| Claude and Claude Duet | [Set up a Claude connector](https://atomised.ai/connect#claude) |
| Cursor | [Open the installation link](https://atomised.ai/connect#cursor) |
| GitHub Copilot | [Open in VS Code](https://atomised.ai/connect#copilot) |
| Meta Muse Code | [Remote configuration](https://atomised.ai/connect#muse) |
| Gemini CLI | `gemini extensions install https://github.com/Quolo-OU/atomised-agents` on supported accounts |
| Google Antigravity | `agy plugin install https://github.com/Quolo-OU/atomised-agents` |
| Claude Code | `claude plugin marketplace add Quolo-OU/atomised-agents` then `claude plugin install atomised@atomised-tools` |
| Codex | `codex plugin marketplace add Quolo-OU/atomised-agents` then `codex plugin add atomised@atomised-tools` |

Review the connection and refresh your tools. Ask for the book guide, then try this request.

> Use Atomised to preview the sample storybook. Show me the proof link and stop there.

> Make a fictional book about a lighthouse that gets lost. Use the preset scenes, show me the proof and stop before ordering.

> In that proof, give spread four a starlit sky and change its line to “For once, the lighthouse let the stars lead.” Show me the updated edition.

## Help and security

If the tools are missing, refresh the session, check that the plugin is enabled and check for a duplicate server. If an administrator has disabled remote tools, use the browser editor. Start from a saved project if a hosted link has expired.

Use [GitHub issues](https://github.com/Quolo-OU/atomised-agents/issues) for support. Report security issues [privately](https://github.com/Quolo-OU/atomised-agents/security/advisories/new). Keep any book references, private files and personal details out of reports.

## What to expect

The hosted pilot is for fictional, non-sensitive text only. Anyone with a proof link can read the book and simulate confirmation. Unconfirmed links last one hour and mock receipts last one day. **No payment or physical delivery.** Never include proof links or personal details in issues.

The plugins contain instructions and remote server definitions. There are no installation scripts or local processes. These are direct distribution options. Official directory availability varies by client.
