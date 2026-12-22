---
name: hindsight
description: Use when someone is planning, kicking off or reviewing a project tracked in Jira and Confluence and asks what could go wrong, what happened on similar past projects, who handled a problem before, or wants a pre-mortem. Calls the Hindsight MCP tools, which read the team's own Confluence retrospectives and Jira history, and answers only with cited evidence.
---

# Hindsight: pre-mortems from your team's own history

Hindsight is an Atlassian Forge app. Its MCP server reads the Confluence retrospectives and Jira work items the
signed-in user can already see, and returns risks with quotes and source links. It calls no LLM and stores nothing:
every claim in its output comes with a URL to the page or work item it came from.

## Setup (once)

1. A site admin installs Hindsight and turns on **admin.atlassian.com → Apps → Connected apps → Hindsight →
   "Expose tools to MCP-compatible apps"**.
2. Add `https://mcp.atlassian.com/forge/55a1a416-0e5e-49a8-8c85-74f7bbf02b07` to your MCP client as an HTTP
   (Streamable HTTP) server, then sign in with your Atlassian account.

Some clients show the tools with a prefix or an environment suffix (for example `get-lessons-for_development`).
They are the same three tools.

## Which tool to call

| The user asks | Call | Input |
|---|---|---|
| "What could go wrong with Project X?", "Run a pre-mortem on ABC-12" | `get-lessons-for` | `epicKey`: the Jira key, or the project name as the user said it |
| "Who handled vendor delays before?", "What went wrong with data migrations?" | `get-lessons-for` | `topic`: the topic in a few words |
| "Have we done anything like this before?", a free-text project description | `find-similar-past-work` | `query`: the description, or an epic key; `limit` up to 10 |
| "Write the pre-mortem up in Confluence" | `create-premortem` | `epicKey` |

Rules:

- Call a tool before answering. Do not answer from general project-management knowledge.
- Pass a project name straight through as `epicKey`; Hindsight resolves names to the newest matching epic. Ask
  which project only if the user named none.
- `create-premortem` writes a Confluence page and links it from the epic. Call it only when the user asks for the
  page. It is safe to repeat: an existing page with the same title is returned instead of a new one.

## What comes back

`get-lessons-for` with `epicKey` returns:

- `basedOn`: how many retrospectives and work items were read, and whether the Teamwork Graph linked people.
- `similarPastWork[]`: `name`, `similarity` (0–1), `why`, `url`.
- `risks[]`, most likely first: `risk`, `likelihood`, `impact`, `seenInPastProjects`, `triggersInThisProject`,
  `evidence[]` (`project`, `quote`, `sourceUrl`), `jiraEvidence[]` (`key`, `summary`, `flags`, `url`), `prevention`,
  `suggestedOwner`, `whatTheTeamPromisedLastTime[]` (`action`, `owner`, `project`).

`get-lessons-for` with `topic` returns `lessons[]`: `project`, `whatWentWrong`, `sourceUrl`, `actionsTaken[]`
(`action`, `owner`).

`find-similar-past-work` returns `project`, `epicKey`, `similarity`, `why`, `url`, `retrospective` (`title`, `url`,
`summary`) and `whatWentWrong[]`.

Any tool can return `{ "error": "..." }` instead. Explain it in plain words; the message says what to fix (no
retrospectives found, an epic the user cannot see, or no active licence on the site).

## How to answer

1. Lead with one sentence: the single most likely problem and why.
2. List at most five risks, most likely first. For each:
   - **Risk**: likelihood / impact
   - What happened before: a short quote, at most 25 words, copied from `quote` or `whatWentWrong`, with a markdown
     link to its `sourceUrl` or Jira `url`
   - Prevention: one concrete step, and `suggestedOwner` if there is one ("owned the fix last time")
3. For "who handled X", name the owner from `whatTheTeamPromisedLastTime` or `actionsTaken`, the project, and link
   the retrospective.
4. Never invent projects, people, quotes or links. If the tools return no evidence, say that nothing similar was
   found in the team's history.
5. Use the team's own words from the quotes. Keep it short.

## Example

> **Most likely problem: legal sign-off arrives late.** It happened on two of the three most similar launches.
>
> - **Late legal approval**: High / High. "Legal review started two weeks before launch and pushed the date by
>   nine days." ([Retrospective: Autumn Launch](https://example.atlassian.net/wiki/...)). Prevention: book legal
>   review at kickoff. Suggested owner: Sam Patel, who owned the fix last time.
