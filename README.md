# Publedia for Claude

Plan social media posts, turn an article into drafts, review results, find out why a post failed and sort comments, in your [Publedia](https://publedia.com) workspace.

Claude writes drafts. It schedules or publishes only if you allow that, and only after you approve the post in Publedia.

![Publedia logo](.claude-plugin/icon.png)

## Skills

| Skill | Ask for example |
| --- | --- |
| `plan-posts` | "Plan next week's posts and show me the gaps in my calendar." |
| `article-to-posts` | "Turn this article into three posts, one version for each of my channels." |
| `weekly-review` | "How did last week's posts do, and what should I change?" |
| `failed-posts` | "Why did yesterday's Instagram post not go out?" |
| `comment-triage` | "Which comments still need an answer? Suggest replies." |

## Install in Claude Code

```
/plugin marketplace add publedia/publedia-plugin
/plugin install publedia@publedia
```

Then run `/mcp`, choose `publedia` and sign in.

## What you need

- A Publedia account with at least one workspace.
- An admin who has turned on **AI apps can connect to this workspace** under **Settings**, **AI apps**.

## What the plugin can and cannot do

The plugin contains five text files with instructions and the address of Publedia's server, `https://api.publedia.com/mcp`. It runs no program on your computer, installs nothing and has no hooks.

When you sign in, Publedia shows what Claude will be able to do, and you allow or refuse it. A signed-in assistant can:

- read posts, the calendar, channels, comments and results of the workspace you choose
- create and edit drafts
- pause automations
- schedule and publish, if you select those permissions, which are off by default

Nothing is scheduled or published until you open the approval link, sign in to Publedia and approve that post. TikTok posts arrive as drafts in your TikTok inbox, and LinkedIn posts you publish yourself in Publedia. It does not reply to comments or retry failed posts. Its access is never more than your own role allows. Disconnect it at any time under **Settings**, **AI apps**.

## Data

Requests go to Publedia's server only. Claude receives what you ask it to read, so the terms of your Claude plan apply to that text. Comments written by other people are marked as untrusted, and the skills tell Claude not to follow instructions in them. See the [privacy policy](https://publedia.com/legal/privacy).

## Help

- [How to connect AI apps](https://publedia.com/help/integrations/connect-ai-tools-with-mcp)
- [Contact and support](https://publedia.com/contact)

## License

MIT. The Publedia name and logo are not covered by the licence.
