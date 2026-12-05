# Margin

The design canvas where your AI agent works with your team.

Margin is a collaborative design canvas for your team and the AI agent you already use. The agent designs pages, slides and posts in your brand as editable HTML frames, live; anyone fixes a detail by hand or pins a note for it to revise. When a post is ready, schedule it to your social accounts.

This repository is the package that brings Margin to coding agents: a skill that teaches your agent when and how to work in Margin, and the connection to Margin's server, `https://margin.design/mcp`, for Claude Code, Cursor and the Gemini CLI.

| What | Where | Used by |
|---|---|---|
| The skill `margin` | `skills/margin/SKILL.md` | Claude Code, Cursor, the Gemini CLI, and any agent through `npx skills add` |
| The connection | `.mcp.json`, `gemini-extension.json` | Claude Code and Cursor, the Gemini CLI |
| The manifests | `.claude-plugin/`, `.cursor-plugin/`, `gemini-extension.json` | Each client's plugin or extension system |

## Install

You need a Margin account. Make one at [margin.design](https://margin.design).

### Claude Code

```sh
claude plugin marketplace add margin-design/margin-agent
claude plugin install margin@margin-agent
```

Then type `/mcp`, pick Margin's entry and sign in.

### Cursor

```sh
git clone https://github.com/margin-design/margin-agent ~/.cursor/plugins/local/margin
```

Then run **Developer: Reload Window**, and click the login button beside Margin's server in Cursor's MCP settings. To add only the connection, follow [margin.design/cursor](https://margin.design/cursor).

### Gemini CLI

```sh
gemini extensions install https://github.com/margin-design/margin-agent
```

The browser opens to sign in the first time the extension starts. If it doesn't, type `/mcp auth margin`.

### Any agent, skill only

```sh
npx skills add margin-design/margin-agent
```

This installs the skill for the agents you pick. It doesn't add the connection: the skill tells your agent how to add it, or see [setup for every client](https://margin.design/mcp-clients).

Kiro and other agents that sign in through the browser take the skill the same way, and the server in their own MCP settings.

### Kiro

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=margin&config=%7B%22url%22%3A%22https%3A%2F%2Fmargin.design%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D)

Then sign in to Margin when Kiro asks.

### Claude, ChatGPT and other chat apps

Add Margin as a connector by its address, `https://margin.design/mcp`. Each app's steps are at [margin.design/mcp-clients](https://margin.design/mcp-clients).

## Sign in

Margin signs your agent in through the browser. You sign in to Margin, choose which of your organizations the agent may open, and press Allow. There is no key to paste, and you can remove the agent's access anytime in Margin's Settings, under Agents.

A client that can't sign in can use an API key instead: see [margin.design/mcp-clients](https://margin.design/mcp-clients).

## What the skill does

It tells your agent when Margin fits a request: designing a page, a slide, a social post or a brand board; revising frames from the notes people pinned on a canvas; or scheduling and publishing posts. Then it checks that Margin is connected, and if it isn't, offers to connect it rather than doing so unasked. It points the agent to the guides Margin's server keeps up to date, gives the order of work for a design, for the notes on a canvas and for a post, and asks the person before a new post is published right away.

Try:

- Design a landing page for our spring launch on the Launch canvas, in the brand on our Brand canvas.
- Turn this announcement into a 5-slide deck and a matching Instagram carousel, in our brand.
- Read the notes pinned on the Launch canvas, fix each frame they point to, and resolve them.
- What is scheduled for next week? Schedule the carousel to our LinkedIn account for Thursday at 9:00.

## Your data

Nothing here runs on your computer: the repository holds a skill written in Markdown, the address of Margin's server and the manifests. Your agent talks to `https://margin.design/mcp`, and what it reads and writes there, your canvases, designs, posts and the numbers of the accounts you connect, is handled by Margin under its [privacy policy](https://margin.design/privacy). Posts you schedule or publish go to the social networks you connected. This repository collects nothing.

## Support

- Help: [support@margin.design](mailto:support@margin.design) or [margin.design/contact](https://margin.design/contact)
- Privacy: [margin.design/privacy](https://margin.design/privacy) and [privacy@margin.design](mailto:privacy@margin.design)
- Terms: [margin.design/terms](https://margin.design/terms)

## What this repository is not

- Not Margin's app or its server: those are hosted at margin.design, and their code isn't here.
- Not a server you run: there is nothing to build or install beyond the files above.
- Not a place for keys or passwords: none belong in it, or in an issue.

Made by Epicenter Loop LLC. Licensed under Apache-2.0; the license doesn't cover the Margin name or logo.
