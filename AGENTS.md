This folder contains the source for a Skilled Agent originally built for the Valet runtime. Changes should follow the Skilled Agent open standard.

## Setup

### Connectors

- **github-mcp**: The GitHub MCP server, authenticated with a Personal Access Token. The agent uses it to fetch release metadata, list PRs in a release, and pull repo context (description, README) for richer drafts. Read-only by design — the agent never writes to GitHub.

### Channels

- **slack** (slack): The agent's per-agent Slack bot. Listens for @mentions and replies in-thread with drafts. Slack writes use the auto-injected outbound Slack connector.
- **github-webhook** (github-webhook): Receives GitHub webhook events for releases. The agent acts only on `release` events with `action == "published"`. Drafts and pre-releases are skipped by default.

### Secrets

- **GITHUB_PERSONAL_ACCESS_TOKEN**: Create at https://github.com/settings/tokens. A fine-grained PAT scoped to the specific repo(s) you ship from is preferred — grant read-only access to Contents, Metadata, and Pull Requests. A classic PAT with the `repo` scope also works. Paste it as a slot value when you connect the `github-mcp` connector during deploy.
- **GITHUB_WEBHOOK_SECRET**: A shared secret you generate and paste into both the agent (during deploy) and your GitHub repo's Settings → Webhooks page. The agent verifies the `X-Hub-Signature-256` header on every delivery and rejects any payload that doesn't match.

### External Setup

1. Mint a GitHub Personal Access Token (fine-grained, read-only on Contents / Metadata / Pull Requests for the repo you ship from). Paste it into the `GITHUB_PERSONAL_ACCESS_TOKEN` slot during deploy.
2. Generate a webhook secret (any random high-entropy string) and paste it into the `GITHUB_WEBHOOK_SECRET` slot during deploy.
3. After deploy, copy the agent's webhook URL from the dashboard. In your GitHub repo, go to **Settings → Webhooks → Add webhook**:
   - **Payload URL**: the agent's webhook URL.
   - **Content type**: `application/json`.
   - **Secret**: the same value you pasted into `GITHUB_WEBHOOK_SECRET`.
   - **Events**: select **Let me select individual events**, check only **Releases**.
4. Install the agent's Slack bot and invite it to whichever channel you want release drafts to land in (a `#marketing`, `#founder-posts`, or `#ship-log` channel works well).
5. Smoke-test: publish a release in your repo (any tag, any notes). Within seconds you should see a Slack message with a LinkedIn draft and a tweet draft. If the bot is not yet in any channel, the drafts arrive as a DM to the workspace install user with a one-line nudge to invite the bot somewhere.

## Customizing

- **Change the founder voice**: edit the *Personality* section in `SOUL.md`. The default voice is direct, first-person, concrete, no marketing-pop language. Replace with examples of your own posts (paste 3–5 of your highest-signal LinkedIn or X posts directly into Personality) for sharper voice matching.
- **Post on pre-releases too**: the default is to skip `release.prerelease == true`. To include pre-releases (e.g. `v1.0-rc1`), edit the Phase 1 gate in `SOUL.md` (*Webhook Workflow*) and remove the pre-release skip rule. Also remove it from `channels/github-webhook.md`.
- **Change the LinkedIn shape**: edit the *LinkedIn draft* bullet under *Phase 3: Draft* in `SOUL.md` — character target, hook style, CTA preference, hashtag rule. The agent follows whatever's written there exactly.
- **Change the tweet shape**: same idea, edit the *Tweet draft* bullet. Default is ≤ 280 chars, link at the end, no hashtags, no emoji.
- **Add more events later**: this template is intentionally release-only. To handle PR-merged or push events too, add them to the webhook subscription, add a workflow phase in `SOUL.md`, and add a parsing branch in `channels/github-webhook.md`. Keep one event class per workflow — don't muddle release drafts with PR drafts in the same code path.
