---
name: my-skill
description: Use this skill whenever building or updating pages for PlainSpeak, a web tool that strips AI giveaways from text and rewrites it to sound naturally human.
---

1. Brand name is **PlainSpeak**, with the tagline "Write like a person, not a prompt." Use a sharp, direct, editorial tone of voice.
2. Colour palette: background `#F8F7F4`, surface cards `#FFFFFF`, primary ink `#1A1A1A`, accent `#2D5A27`, and highlight `#E8F0E6`.
3. Typography: use `Newsreader` (serif) for headings and `Inter` (sans-serif) for UI, body text, and text areas, loaded from Google Fonts.
4. Every page must include a top navigation bar with the PlainSpeak wordmark, links to Home (`index.html`) and Rules (`rules.html`), and a minimal footer.
5. The main tool must include a side-by-side input and output text area, a "Humanise Text" button, a "Copy Result" button, and a live word count.
6. The client-side JavaScript parser must strip em dashes (`—`), replace overused AI words (e.g., "delve," "tapestry," "testament," "crucial," "moreover," "underscore"), and vary repetitive sentence openers while preserving original meaning.
7. Write all numbers and stats as numerals with comma separators (e.g., `1,250 words`, `4 flags removed`) and dates as `DD Mon YYYY`.
8. Display a clean summary badge list below the output showing exactly which AI giveaways were caught and replaced.
9. Keep the layout spacious and responsive with `1px solid #E2E0D8` borders and `8px` corner radii.
10. Never rely on external API keys that break offline, and never use em dashes (`—`) anywhere in the website's own copy.