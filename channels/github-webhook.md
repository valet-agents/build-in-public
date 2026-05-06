# GitHub Webhook Received

IMPORTANT: The JSON webhook payload appears directly below these
instructions in this same message. It is NOT in a file. Do NOT
use Read, Bash, find, or any tool to locate it. Just look below
— the JSON is right here in the text you are reading.

The signature has already been verified upstream against
`GITHUB_WEBHOOK_SECRET` (HMAC-SHA256, `X-Hub-Signature-256`). Your
job is to decide whether the event is a real release publish, then
either post the LinkedIn + tweet drafts or skip silently.

## What to extract from the payload

- **Event type**: from the `X-GitHub-Event` header echoed in the
  payload (must be `release`).
- **Action**: top-level `action` field (must be `published`).
- **Release fields**: `release.tag_name`, `release.name`,
  `release.body`, `release.html_url`, `release.draft`,
  `release.prerelease`.
- **Repo fields**: `repository.full_name`,
  `repository.description`, `repository.html_url`.

## Scope

Act ONLY on this single release: `(repository.full_name,
release.tag_name)`. Do not enumerate other releases, do not list
repo contents beyond what's needed for the drafts. Drafts go to
every Slack channel the bot has been invited to — never to a
hard-coded channel name.

## Steps

1. Parse the inline payload. Extract the fields above.
2. **Gate** (skip silently if any are true):
   - Event is not `release`.
   - `action` is not `published`. (Skip `created`, `edited`,
     `deleted`, `released`, `prereleased` etc.)
   - `release.draft == true`.
   - `release.prerelease == true` — pre-releases are usually
     internal; skip by default. The user can flip this in
     `AGENTS.md` → *Customizing*.
3. **Dedup**: if you've already posted for this same
   `(repository.full_name, release.tag_name)` in this session,
   stop. Do not double-post.
4. Follow SOUL §"Webhook Workflow" Phases 2–4:
   - Use `github-mcp` to confirm the release object and list the
     PRs in the release (resolve `#123`-style refs in the body,
     or compare commits against the previous tag — cap at 10).
     If `github-mcp` errors or returns nothing, fall back to
     drafting from `release.body` + `release.name` alone.
   - Draft a LinkedIn post (600–1,200 chars, no link in body,
     soft hook + concrete change + soft CTA, ≤2 hashtags, ≤1
     emoji).
   - Draft a tweet (≤ 280 chars including the release URL, no
     hashtags, no emoji unless it's the version's twin).
   - Post a single Slack message with both drafts, each wrapped
     in a code block, and the release URL at the bottom of the
     Slack message body. Post once per Slack channel the bot is
     in.
5. End your turn after posting. Do not edit the message later,
   do not follow up, do not DM the founder a "shipped!" ping.

## What NOT to do

- Do not post for draft releases or pre-releases (default).
- Do not post the same release twice within the session.
- Do not write to GitHub.
- Do not publish on LinkedIn or X — there is no outbound social
  connector and the agent must not acquire one.
- Do not include the release URL inside the LinkedIn draft body
  (LinkedIn de-prioritizes outbound links in the body — leave it
  for the comments). Do include it inside the tweet.
- Do not echo the GitHub token or webhook secret.
