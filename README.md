# Posteady

Connect Claude to **Posteady** to draft, schedule, publish, and analyze social media posts across Threads, Instagram, X (Twitter), LinkedIn, TikTok, YouTube, and Facebook from a conversation.

The plugin bundles Posteady's hosted MCP server with two skills that tell Claude how to use it: one for writing and scheduling posts, and one for reading post performance.

## Prerequisites

- A [Posteady](https://www.posteady.com) account on the **Scheduler plan or above**.
  - Analytics, comments, direct messages, mentions, and saved replies require **Creator or above** (X DMs require **Pro or above**).
- Connected social media accounts in your Posteady workspace (or generate an account connection link directly from chat).

## Connect Posteady

No API keys are needed. Posteady's MCP server (`https://www.posteady.com/api/mcp`) signs you in with OAuth.

1. After you add the plugin in Claude, open the plugin's page and connect **Posteady** under **Connectors**. In Claude Code, run `/mcp`, select **posteady**, and authenticate.
2. Sign in to Posteady in your browser. On the **"Claude wants to access your Posteady"** screen, review the workspace and click **Allow**.

You can revoke access anytime from Posteady **Settings → AI agent connections**.

## What's included

### Remote MCP server (`posteady`)

- **Publishing and scheduling**: publish immediately, schedule single or batch posts, use posting-schedule slots (`next_free_slot`), create recurring series, save drafts, and manage auto-reposts.
- **Multi-channel content**: adapt one source into persona-matched posts for each channel, create carousels from templates and stock photos, check spelling and ad claims, and upload media.
- **Analytics**: read post metrics, account follower growth, and best posting times by hour.
- **Engagement and approvals**: read and reply to comments, mentions, and DMs; manage saved replies; review and approve scheduled posts; and create client review or account-connect links.

### Skills

- **`posteady-publish`**: checks the target workspace and connected accounts, tailors copy for each platform, and shows the final post, accounts, and time for your confirmation before it schedules or publishes.
- **`posteady-analytics`**: reads every post in a date window, follower changes, and posting-time history, then summarizes what performed and when to post next.

## Example prompts

- *"List my connected Posteady accounts and upcoming scheduled posts."*
- *"Write a launch update from these notes and schedule it on Threads, X, and LinkedIn for tomorrow at 9 AM."*
- *"Summarize my post performance over the past 7 days, then suggest the best times to post."*
- *"Show pending posts waiting for my approval."*

## Data

The plugin contains only Markdown and JSON. It runs no code on your computer and stores nothing itself.

When you use it, Claude sends your requests (post text, media, target accounts, and schedule times) to your Posteady account through `https://www.posteady.com/api/mcp`, and Posteady publishes to the social accounts you connected. Your social account tokens stay on Posteady's servers. How Posteady handles your data is described in the [Privacy Policy](https://www.posteady.com/privacy-policy).

## AI models

Some tools pass your request to another AI model, and that model writes the result that comes back to Claude:

- **Writing and checking text**: `create_channel_texts` (a post for each channel), `create_persona` and `analyze_persona` (writing personas), `create_carousel` (slide text and layout), `check_spelling` (spelling fixes), and `check_claims` (ad claim checks) use Google's Gemini models and Anthropic's Claude models. Posteady sends these requests through OpenRouter and Vercel AI Gateway: one is the main route and the other is the backup.
- **Client report summaries**: to write the `aiSummary` section, `create_client_report` sends the report's metrics and post excerpts to Anthropic's Claude, through the same OpenRouter and Vercel AI Gateway routes. Without `sections`, a report uses the workspace's saved sections, and if none are saved, every section including `aiSummary`. To make a report without it, pass `sections` without `aiSummary`. A monthly schedule saved with `save_client_report_schedule` that includes `aiSummary` sends each monthly report's metrics and post excerpts the same way.
- **Finding events**: `extract_link_in_bio_events` sends announcement text and up to 3 poster images from your Posteady library to Google's Gemini, through the same OpenRouter and Vercel AI Gateway routes. The model reads the dated events in them, and the tool saves nothing.
- **Speech to text**: when `create_carousel` uses a video from your library (`videoMediaId`) or makes video clip cards (`videoClips`), Groq (Whisper) transcribes what is said, with AssemblyAI as a backup. For a YouTube link given as `url`, Posteady reads the video's existing captions instead.
- **Background removal**: `remove_image_background` cuts the subject out of a photo in your Posteady library with BiRefNet, run by fal.ai. It doesn't generate new image content.

The other tools read or change your Posteady data without an AI model. Posteady doesn't use your content to train its own AI models.

## Documentation and support

- [Claude connection guide](https://www.posteady.com/docs/en/mcp/claude)
- [Available MCP tools](https://www.posteady.com/docs/en/mcp/capabilities)
- [Troubleshooting and FAQ](https://www.posteady.com/docs/en/mcp/faq)
- Support: support@posteady.com
