# Repository instructions

Follow the repository conventions and content guidance in [README.md](README.md).

## Content preview and publication

The agreed workflow is **Cloudflare Pages online preview → user confirmation of
that version → GitHub Pages production deployment**. Apply it in ordinary chats
as well as bridge-managed website review chats.

Before handling a content preview, read the existing
[RPL website review skill](../../infra/slack_agent_bridge/lab_workspace/.agents/skills/rpl-website-review/SKILL.md).
Use the existing Cloudflare Pages preview workflow and return its verified,
immutable URL for the affected page. HTML attachments and localhost URLs do not
fulfill the online preview step. If the preview cannot be generated, explain
the actual blocker and preserve the draft for retry.

Publish only after the user confirms the delivered version. A request to commit
or push alone does not approve production deployment. Explicit user instructions
take precedence; do not ask for approval again when the current session already
authorizes the reviewed version's release. After deployment, verify the public
revision and requested changes, then return the production page URL.

For an authorized push or GitHub Pages release, deployment troubleshooting, or
changes to the build workflow or Ruby toolchain, read and follow
[rpl-pages-release](.agents/skills/rpl-pages-release/SKILL.md).
Apply only the stages relevant to the user's request; a local edit alone does
not authorize a push or deployment.
