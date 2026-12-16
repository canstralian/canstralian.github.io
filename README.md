# Stephen de Jager | Agent Engineering

A static portfolio for Stephen de Jager, a Brisbane-based developer working on AI agent systems, workflow automation and technical writing.

[Original portfolio](https://stephen-de-jager.canstralian.chatgpt.site) · [GitHub profile](https://github.com/canstralian)

## Selected work

- [Mandare](https://github.com/canstralian/mandare) explores policy checks, decision records and replay for agent actions.
- [RIF Runtime Architecture Review](https://marketplace.agentscli.com/items/canstralian-rif-runtime-architecture-review) is a reusable skill for reviewing architecture, contracts and dependencies.
- [S-Dreamer](https://huggingface.co/S-Dreamer/spaces) collects prototypes for local models, coding assistants and policy-aware AI tools.
- [WeekendNotes](https://www.weekendnotes.com/profile/122019/) contains Stephen’s published writing.

The site also describes the scope, pricing and turnaround for the Read-only Agent & MCP Security Audit.

## Files

| File | Purpose |
|---|---|
| `index.html` | Portfolio content and navigation |
| `style.css` | Layout, typography and responsive styles |
| `hero.webp` | Homepage hero image |
| `mark.svg` | Browser tab icon |
| `.nojekyll` | Serves the static files directly on GitHub Pages |

## Preview locally

Extract the ZIP and run this command from the folder containing `index.html`:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Open <http://127.0.0.1:8000/>. Press `Ctrl+C` to stop the server.

## Publish on GitHub Pages

1. Commit the extracted files to the repository root. Keep `index.html`, its assets and `.nojekyll` together.
2. Open the repository’s **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select `main` (or the branch containing the files) and **`/ (root)`**, then select **Save**.
5. Open the URL shown in **Settings → Pages** after deployment. Check that the hero image loads and that the **Work**, **Audit** and **About** links reach their sections.

[GitHub Pages publishing documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Hosting and access

This export is static and has no build or runtime dependencies. The GitHub Pages copy is a separate publication from the original portfolio. It does not include ChatGPT Sites sign-in, visitor-account integrations or an enquiry form.

Review the portfolio content, pricing and links before publishing. A public GitHub Pages deployment makes the page and its assets available to anyone.
