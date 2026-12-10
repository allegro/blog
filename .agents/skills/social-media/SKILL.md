---
name: social-media
description: >-
  Draft social media posts based on a single blog post, with platform-specific character limits and formatting.
  Use when asked to write or suggest social media posts, including during publication preparation.
---

# Social media posts

When asked to write or suggest social media posts, follow these instructions exactly.

## Input and style

- Work from a single blog post. If it is unclear which post to use, ask the user.
- The input is a Jekyll page with YAML front matter and Markdown text.
- Use the post title from the front matter. In the tweet, you may shorten it if necessary to meet the character limit.
- Follow the title with the production URL in parentheses. Use the local post URL path with `https://blog.allegro.tech` as the base URL.
- Avoid Markdown formatting within the suggested social media text; the headings introducing suggestions below still use Markdown.
  You may use emojis sparingly where appropriate.
- The audience is programmers, testers, and others working in IT. Assume basic understanding of IT and software engineering concepts.
- Make the text inviting to read and convincing to programmers and other geeks; avoid marketing style.
- Be direct, concise, and factual. Avoid exaggerations and excessive excitement.
- Add up to a few subject-appropriate hashtags, within the text where natural or at the end otherwise.

## Required output

First print a level-1 heading, “Social media post suggestions”, followed by this paragraph:

These are only suggestions. Treat them as raw drafts. Review them carefully, and adapt contents and style to match the post's contents and your personal taste.

Then provide:

- A short tweet suitable for Twitter/X:
  - Precede it with a level-2 heading, “Tweet suggestion”.
  - Stay within 240 characters.
- A somewhat longer text suitable for Facebook or Instagram:
  - Precede it with a level-2 heading, “FB post suggestion”.
  - Stay within 2000 characters.
