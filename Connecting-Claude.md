This is optional. With the MCP connector on, you can use Dossier from Claude: in chats on claude.ai, in the Desktop and mobile apps, and in Claude's command-line app, on your own Claude plan. Other apps that speak MCP, such as n8n, can use it too (see [Other apps](#other-apps)). Ask things like "find product designer jobs in Berlin", "which of these fit me best?", "write an application for number 3" or "what's the status of my applications?".

Claude can:

- search for jobs on every portal switched on in Settings → Job search that lists jobs in the country, and show more of a search;
- score postings against your profile, requirement by requirement as Dossier does, and save the scores for Positions, once you've chosen the levels the profile is for;
- read your profile (without contact details, links or references), postings, and your applications with their resume and cover letter;
- save a resume and cover letter it wrote as a **Draft** application, checked like Dossier's own: only your profile's roles, projects, degrees and skills, your certifications and publications word for word, and with **Never invent experience** on, names and numbers your profile and the posting don't back marked "check this";
- change the resume, cover letter or match of a Draft it saved when you ask for changes, instead of saving a second one, checked the same way;
- have Dossier's own AI model draft an application, when one is set up;
- change an application's status, e.g. to Sent once you've applied;
- read what the job agent found, best fit first, with how much each posting covers and its fit estimate;
- save postings to Positions or dismiss them, by their number in a search or their ID, with a reason if you give one, as Positions' own buttons do; a dismissed posting's text is cleared, and **Bring back** on the Dismissed tab undoes it;
- add an application to keep track of, at any stage, without writing a resume or letter.

When it writes a resume or cover letter, it gets the guidance you set in Settings → Prompts, so it writes them the way you asked. It never sends an application or an email, and never deletes or archives anything. Drafts wait in Dossier for you to review, edit and download as PDFs.

## Turn it on

1. In **Settings → MCP connector**, turn on **Let apps connect**. The section shows the address to add, ending in `/api/mcp`.
2. In Claude, open **Settings → Connectors** and choose **Add custom connector**. Name it **Dossier**, paste the address, press **Add**, then **Connect**.
3. Claude opens Dossier's sign-in. Sign in if it asks, check what Claude may do, and press **Allow**. Allow it only when you've just added the connector yourself.

In Claude's command-line app, run `claude mcp add --transport http dossier https://<your Dossier address>/api/mcp`, then `/mcp` to sign in.

Claude on the web, Desktop and mobile reach Dossier from Anthropic's servers, so Dossier needs a public HTTPS address, as in the [server guides](Home#self-host-on-a-server). Claude's command-line app on the computer Dossier runs on can use `http://localhost:3000/api/mcp`, or `http://127.0.0.1:47318/api/mcp` with the [desktop app](Desktop-app) On this computer. There, when the page to allow it opens in your browser, choose **Help → Sign in my browser** in the app first. If your reverse proxy doesn't pass on the host and protocol, set `DOSSIER_PUBLIC_URL` (see [Environment variables](Environment-variables)).

## Other apps

An app other than Claude needs its callback address added first: after you press **Allow**, Dossier only sends you back to an address it knows. Claude's are known already.

1. Turn on the connector as above, and give the app the address ending in `/api/mcp`.
2. Copy the callback address the app shows you. n8n shows it as **OAuth Redirect URL** in its MCP credential.
3. In **Settings → MCP connector → Other apps**, paste it under **Callback address** and press **Add**. It has to match exactly, and be `https://`, or `http://` on this computer or a private network.
4. Connect from the app, sign in to Dossier if it asks, check the app's name, and press **Allow**.

The app gets the same tools as Claude, and whoever uses it can read and change your Dossier through it. Add only apps you run or trust. The addresses belong to this server: exports leave them out, and an import keeps this server's.

## Scripts and personal tokens

A script, or an app that can't sign in the way Claude does, uses a **personal token** instead (Dossier 1.16 and later).

1. In **Settings → MCP connector**, turn on **Let apps connect**.
2. Under **Personal tokens**, name the token after what will use it, choose **Read only** or **Read and write**, and when it expires: after 30, 90 (preselected) or 365 days, or never.
3. Press **Make a token** and copy it. It's shown once: Dossier keeps only a hash of it (SHA-256), so it can check the token but can't show it again.

The script sends the token with each request to the address ending in `/api/mcp`:

```sh
curl https://dossier.example.com/api/mcp \
  -H "Authorization: Bearer dossier_pat_…" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-06-18" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"list_applications","arguments":{}}}'
```

`tools/list` gives every tool the token can use. In Claude's command-line app, a token can stand in for the sign-in: `claude mcp add --transport http dossier https://dossier.example.com/api/mcp --header "Authorization: Bearer dossier_pat_…"`.

A **Read only** token gets only the tools that read: `get_profile`, `list_applications`, `get_application`, `get_posting`, `list_agent_candidates` and `check_draft`. A tool that writes isn't listed, and calling it fails. A **Read and write** token gets every tool Claude has. Whoever has a token can use Dossier as it allows, so keep it as you would a password.

The list in Settings shows each token's access, when it expires and when it was last used. A token stops working when it expires, when you press **Revoke**, on **Disconnect all apps**, and when `DOSSIER_PASSWORD` or `DOSSIER_SECRET` changes. While the connector is off, Dossier answers no one at `/api/mcp`, tokens included; they work again once it's on. Tokens are never in an export, an import keeps the ones you have, and **Delete everything** deletes them.

## Without an AI model of Dossier's own

With the connector on and no AI model chosen in Settings → AI provider, Dossier hands the work to Claude instead:

- **New application** shows **Write it with Claude**. It keeps the posting you pasted for 14 days and opens a new chat on claude.ai that asks Claude to read it and your profile, write the resume and cover letter, and save them. The application then shows up under Applications as a Draft.
- **Score** in Positions opens a chat that scores the posting and saves the score. Reload Positions to see it.

## Signing apps out

**Disconnect all apps** in Settings → MCP connector signs Claude and every other app out, and revokes every personal token; they have to connect again. Turning the connector off signs apps out too, and closes its addresses, which then answer as if they didn't exist. A new `DOSSIER_PASSWORD` or `DOSSIER_SECRET` signs them out as it does every browser, and revokes every personal token. To stop one app from connecting again, remove its callback address. For apps that sign in, Dossier keeps no tokens: they're signed with `DOSSIER_SECRET`. Of a personal token, it keeps only a hash.

## Privacy

What Claude reads through the connector goes to Anthropic under your Claude account and its terms, as anything you put in a chat does. What another app reads goes to whoever runs it. Your private notes and a letter's sender and signature stay out. [PRIVACY.md](https://github.com/AienTech/dossier/blob/main/PRIVACY.md#mcp-connector) has the details.
