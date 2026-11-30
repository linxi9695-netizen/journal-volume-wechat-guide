---
name: journal-volume-wechat-guide
description: Create date-stamped, copy-ready WeChat public account articles from the latest publisher issue of a journal, with Volume/Issue labels, batched paper guides, a typographic cover, and self-contained HTML. Use when a user asks to整理期刊每卷每期论文题目、做公众号论文导读、或把大一期刊拆成多篇发布。
metadata:
  short-description: 把期刊卷期论文整理成可粘贴公众号文章
---

# Journal Volume WeChat Guide

Create a review article for a formal journal issue that a user can paste into the WeChat public account editor.

Read [references/workflow.md](references/workflow.md) before doing a new issue. It contains the source-checking and output rules that are easy to miss.

## Required outcome

Produce these user-facing files in the requested output directory:

- A self-contained HTML article with the title, cover, table of contents, and paper guides.
- A separate PNG cover for the WeChat cover slot.
- A short handoff that states the checked date, publisher issue, batch range, and source page.

The HTML must work when opened locally. Put styles inline in article elements, embed the cover image as a `data:image/png;base64,...` URL, and keep the copy controls outside the copied article. Include buttons for copying the title and the complete article body when a browser is available.

## Default publishing shape

- Use the newest formally assigned Volume and Issue shown by the publisher. Treat Online First or Latest Articles as separate from a formal issue unless the user asks for them.
- Use the publisher's issue page as the article order. For each selected paper, read its publisher page and public abstract.
- Split a large issue into batches of 10 papers by default. Label each article with the exact Volume, Issue, and part number, such as `Volume 59, Issue 9 (1)`.
- Put the current整理 date in the title and cover. Keep the issue month separate from the online publication date.
- For every paper, include the original English title, an accurate Chinese title, authors as displayed by the source, pages when assigned, online publication date, DOI, and these six short fields: 研究主题、研究方法、关键创新点、核心结论、实验／案例类型、学术启发。
- Preserve numerical results, thresholds, sample counts, and boundary conditions from the abstract. Do not invent details that are not supported by the public source.

## Visual and copyright defaults

- Use a clean, single-column, flat layout that survives WeChat HTML sanitization. Avoid card borders, nested boxes, ordered-list indentation, and decorative figures unless the user asks for them.
- Make the cover with typography and CSS geometry only: journal name, Volume/Issue, part range, issue month, and整理 date. Do not use AI-generated illustrations. Do not copy paper figures into the article unless the user supplies them and asks to use them.
- Summarize and translate public abstracts. Do not reproduce full papers, paywalled text, or long passages. Link each paper to its DOI and include the publisher issue page in the source note.

## Browser and external actions

Use browser automation for visual QA, clipboard testing, or opening the WeChat editor only when the needed browser skill is available. The normal endpoint is a local HTML file for the user to copy manually. Do not log in, request credentials, submit an article, or publish externally unless the user explicitly asks for that action and the session is already authorized.

If the user asks to put this Skill on GitHub, first make a GitHub-ready folder with `SKILL.md`, `agents/openai.yaml`, `references/`, and `README.md`. Push only after a concrete repository remote and usable authentication are available; never invent a repository URL.
