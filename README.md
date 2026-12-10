# Perplexity Computer for Navide

Unofficial Navide plugin that shows https://www.perplexity.ai/computer in a Navide view. Display only: no automation and no agent tools.
Not affiliated with or endorsed by the site's operator. Built on `@nt-neil/navide-cloud-agent-kit`.

## What it does

- Adds a **Perplexity Computer** tab to the row of tabs at the top of Navide's left sidebar. Click the tab, then
  **Open**: the site loads only after that.
- You sign in yourself, inside the view, with your own account. The plugin never sees, stores or types your credentials.
- The sign-in is kept on this computer in this plugin's own Navide browser partition, separate from every other
  Navide plugin, and is removed when you remove the plugin.
- **Sign out and clear** wipes this plugin's cookies, sign-ins and cached site data.
- It never hands the page to agents, never runs script in the page and never reads the page's content; it only
  shows the page's address and sign-in state, which Navide reports for every view.

## Permissions

- `web` (risk high): open and browse websites in Navide views. Navide shows this permission and its risk before you
  install and asks you to confirm it a second time.

## Terms of service

You use the site with your own account and are responsible for following its terms. The plugin only displays the
site; it does not automate or scrape it.

## Known limitations

- The view is a plugin view, not a CLI pane: it cannot be split or dragged into the pane grid, and `cli_send` cannot target it.
- Some sign-in pages (for example "Continue with Google") may refuse embedded browsers; use another sign-in method if so.
- Bot checks (such as Cloudflare) are left to you to complete in the view.
