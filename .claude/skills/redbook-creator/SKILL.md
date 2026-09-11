---
name: redbook-creator
description: >
  Generate Xiaohongshu (小红书/RedNote) post titles and content from any article URL. Use this skill whenever the user wants to create social media content for Xiaohongshu, write RedNote/小红书 posts, convert articles or blog posts into Xiaohongshu format, or mentions "小红书", "redbook", "rednote", or "种草文案". Also trigger when the user pastes an article link and asks for social media copy, marketing content, or content repurposing for Chinese platforms.
---

# Redbook Creator — 小红书文案生成器

Turn any article into a Xiaohongshu post with 5 candidate titles and a well-structured body.

## Critical: Xiaohongshu is PLAIN TEXT

Xiaohongshu does not render any markup. The post body must be pure plain text that the user can directly copy-paste into the app. This means:

- NO markdown: no `**bold**`, no `##` headings, no `>` quotes, no `[links](url)`, no backticks
- NO HTML tags of any kind
- Line breaks and blank lines are your only formatting tools
- Emoji: use sparingly (2-4 total in the entire post, not one per paragraph). A well-placed emoji can add personality; a wall of emoji looks like spam

## Workflow

### Step 1: Fetch and Understand the Article

Use the `WebFetch` tool to retrieve the article content. Read it carefully and extract:

- Core thesis: What is the article's central argument or insight?
- 3-5 key takeaways a reader would walk away with
- Target audience: Who would find this interesting?
- What makes this surprising, useful, or worth sharing?
- Original language (Chinese, English, etc.)

### Step 2: Generate 5 Candidate Titles

Titles determine whether someone taps your post. Each title should be under 20 Chinese characters.

Generate 5 titles, each with a different angle:

1. Curiosity gap — Hint at something surprising without revealing it
2. Listicle / number — Use a specific number to promise structure
3. Pain point — Address a frustration the audience recognizes
4. Identity / aspiration — Speak to who the reader wants to be
5. Hot take / opinion — A bold, slightly provocative framing

Title rules:
- Always Chinese, regardless of article language
- Emoji in titles: 0-1, only when it genuinely adds something. Most good titles have zero emoji
- No clickbait the article can't deliver on

### Step 3: Write the Post Body

The body should follow a clear logical structure: 是什么 → 为什么 → 怎么做 (What → Why → How). This gives readers a coherent understanding rather than a scattered list of fun facts.

Structure:

```
[Hook: 1-2 sentences — a question, bold claim, or surprising fact that stops the scroll]

[是什么: Explain the core concept/finding in plain language. What is this about? What did the article discover or argue?]

[为什么: Why does this matter? Why should the reader care? What problem does it solve or what insight does it unlock?]

[怎么做: What's actionable here? What can the reader take away, try, or think differently about?]

[Closing: A question to drive comments, or a one-liner takeaway]

[Tags]
```

This is a logical skeleton, not a rigid template. Don't literally write "是什么" as a heading — weave the structure naturally into flowing paragraphs. The reader should feel like they're following a clear thread of thought, not reading a form.

Guidelines:

Language:
- Chinese articles → write entirely in Chinese
- English/other articles → write in Chinese but keep technical terms and proper nouns in English (Agent, Claude, LLM, etc.). Forced translations of well-known terms feel awkward on tech 小红书
- Tone: a knowledgeable friend explaining something interesting. Not a textbook, not a hype influencer

Formatting:
- Short paragraphs (2-3 sentences). Long blocks of text die on mobile
- Use blank lines between paragraphs for breathing room
- Emoji: 2-4 in the entire post. Place them where they naturally fit (e.g., end of a punchy sentence), NOT as bullet markers at the start of every paragraph
- Total length: 300-500 Chinese characters (excluding tags)

Tags:
- 5-8 tags at the bottom
- Mix: 2-3 broad (#AI #科技), 2-3 medium (#AI应用 #技术趋势), 1-2 niche

### Step 4: Present the Output

Present three sections. The section headers are for the user's convenience (they won't copy those). The post body itself must be pure plain text, ready to paste.

---
标题方案

1. [Title] — [angle]
2. [Title] — [angle]
3. [Title] — [angle]
4. [Title] — [angle]
5. [Title] — [angle]

正文（可直接复制粘贴）

[The full post body — PLAIN TEXT ONLY, no markdown, minimal emoji]

发布建议

[1-2 sentences: recommended title, posting time, category]
---

### Edge Cases

- Paywalled articles: Ask the user to paste the article text directly
- Very long articles (>5000 words): Focus on the 3-4 most 小红书-worthy insights
- Non-text content (videos, podcasts): Ask for a summary or transcript
- Multiple URLs: Process each one separately
