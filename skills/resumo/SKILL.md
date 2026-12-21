---
name: resumo
description: Create a Daily Journal news briefing when the user asks for the latest news or a daily digest, optionally scoped to a subject or category.
---

Give the user a news briefing from Daily Journal. Read the bundled [daily-journal-api skill](../daily-journal-api/SKILL.md) for the tools and citation rules.

Scope: the subject or category requested by the user.

1. If the scope is empty, call `search_news` with no filters and `limit: 30`. If it
   names a category (`world`, `politics`, `economy`, `finance`, `business`, `agribusiness`,
   `technology`, `science`, `sports`, `entertainment`, `brazil`, or the Portuguese
   equivalent), pass it as `category`. Anything else goes in `search`, in Portuguese.
2. Keep what was published in the last 24 hours. If that leaves fewer than five
   stories, widen to 48 hours and say so.
3. Choose distinct developments relevant to the question. Give priority to
   recent decisions, new figures and changes that affect readers.
4. Read `get_news` for each selected story. Use its text and check the supporting
   primary source. Do not infer details from a headline or citation alone.
5. Give up to five items. Include a headline, what changed, the date, the
   Daily Journal link and the primary source link with its publisher. If few
   stories qualify, return only those available and state the period covered.

Reply in the user's language.
