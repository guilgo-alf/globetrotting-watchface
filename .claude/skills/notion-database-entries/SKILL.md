---
name: notion-database-entries
description: Conventions for creating and maintaining entries in my personal Notion databases—Books, People, Projects and Contacts. Each database has a canonical page icon that every entry must carry. Use when adding, importing or auditing pages in any of these databases so icons stay consistent.
---

# Notion database entries

Conventions for my four personal Notion databases. Every page in a database carries that database's canonical page icon—no exceptions, no look-alikes. When you create or import entries, set the icon at creation time; when you audit, match the exact codepoint, because several of these icons have near-identical twins.

## Canonical page icons

| Database | Page icon | Codepoint | Database page ID | Data source ID |
|---|---|---|---|---|
| Books | 📚 | U+1F4DA | 5aed4f2f-93cd-43e4-a2ba-d292c81c50d1 | collection://1a25d7f1-d2d2-4dfb-809d-4fdf80052a4c |
| People | 👥 | U+1F465 | 80fcf44c-f205-4e06-9680-1ffcdf4e41fe | collection://0d5a6230-480d-4937-a0f8-7144dbe7a29b |
| Projects | 🛠️ | U+1F6E0 | b3cd1fba-628f-4d6a-b41f-005544814e5f | collection://49ab55dd-dd66-4eef-b150-7a559c742c25 |
| Contacts | 📛 | U+1F4DB | b0b06b19-0b69-48b2-ac25-17751369dc02 | collection://afd29695-10ea-43b6-8723-75cb9500a711 |

## Look-alike cautions—match the exact codepoint

Several canonical icons have visually near-identical twins. When auditing, decode the codepoint—do not trust the glyph by eye.

- **Books**—📚 books (U+1F4DA) is canonical. The wrong twin is 📖 open book (U+1F4D6). They render differently but are easy to confuse in a picker.
- **Projects**—🛠️ hammer-and-wrench (U+1F6E0) is canonical. Beware two twins:
  - ⚒️ hammer-and-pick (U+2692)—WRONG. An earlier version of this skill recorded ⚒️ as the Projects icon; that was an error. The live database and every project page use 🛠️ (U+1F6E0). Never re-icon a project to ⚒️.
  - 🔨 hammer (U+1F528)—also WRONG.
  - A trailing variation selector (U+FE0F) on U+1F6E0 is still compliant; what matters is the base codepoint U+1F6E0.
- **People**—👥 two busts (U+1F465) is canonical. The twin is 👤 single bust (U+1F464).

## Notes

- **Contacts** is a separate database from People. People holds author/person records linked from Books (the "Authors" relation); Contacts holds personal contacts linked from Books via the "Recommendable for" / "Recommended by" relations. Both look like people lists, but they are distinct data sources with distinct icons (👥 vs 📛).
- Title property names: Books uses "Title"; People, Projects and Contacts use "Name".
- When setting an icon on an existing page via an update call, you must also pass the page's title in properties or the update fails validation. Setting the icon at creation time does not have this requirement.
