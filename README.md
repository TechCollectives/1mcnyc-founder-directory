# 1MC NYC Founder Directory

A public directory of founders who presented at 1 Million Cups NYC, hosted by the Tech Incubator at Queens College. It celebrates their work and shares what the community is learning.

**Use it:** https://techcollectives.github.io/1mcnyc-founder-directory/

## What's on the page

- A card for each founder: venture, one-line description, sectors and a link to their website if they have one
- A search box and a sector filter
- "What our founders are learning," the patterns heard across sessions

## Add new presenters

Everything is in `index.html`, including the founder list. There's no database.

1. Find `const DATA=` in the script. Each founder is one entry, newest first.
2. Copy an existing entry, paste it at the top and change the details.
3. Update the number of weekly sessions in the header, and the months beside it. They're typed by hand. The founder count updates itself.
4. Open `index.html` in a browser. Search for the new founder and open their card.
5. Push to `main`. GitHub Pages updates the live page, usually within a few minutes.

### What each entry holds

| Field | What goes in it |
|---|---|
| `date` | Presentation date, such as `2026-11-11` |
| `datelabel` | The date people see, such as `Nov 2026` |
| `venture` | Short venture name |
| `venture_full` | Full name, or how it was presented |
| `presenter` | Name and role |
| `oneliner` | One sentence on what it does |
| `sectors` | Used by the filter. Reuse existing names so the filter stays short. |
| `topics` | Themes from the talk |
| `desc` | A short paragraph shown when someone opens the card |
| `web` | Website. Leave empty if there isn't one. |

To change the community patterns, edit `const TRENDS=`.

## Privacy

This page and this project are both public.

- Include only what founders share publicly: name, venture, description and website.
- Never add emails, phone numbers, application details or private notes.
- Founders can ask to have a listing changed or removed. Do it promptly. Earlier versions stay in GitHub's history, so check each entry before you publish.

## Known limits

- Updates are made by hand, so the directory is only as current as the last edit.
- Edit in one place, either on your computer or on GitHub's website. Doing both makes the two copies drift apart.
