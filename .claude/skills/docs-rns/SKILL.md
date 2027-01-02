---
name: docs-rns
description: Reviews and edits release note pull requests. Sorts ticketed items to the top of each section in ascending order, aligns text with previously published release notes for the same ticket, removes modal verbs, and checks style guide compliance without changing meaning. Use when the user asks to review or edit release notes or a release note pull request.
user-invocable: true
disable-model-invocation: false
---

Review the selected release note files changed in the pull request (or the open file or selection) and review them in place according to the rules below. Release notes are in `content/en/docs/releasenotes/`.

Priority order for determining scope:
1. If the user has selected text in a file (check for `ide_selection` tags), only work on the selected text.
2. If the user names a pull request, work on the release note files it changes (for example, with `git diff --name-only development...HEAD` limited to `content/en/docs/releasenotes/`).
3. If there's one open file (check for `ide_opened_file` tags), work on the entire file.
4. Otherwise, ask which file or pull request to process.

## Rules

### 1. Keep Items in Their Original Section

* Never move a release note to a different section (for example, from **Fixes** to **Improvements**).
* Never add, remove, or rename sections.

### 2. Order Items Within Each Section

* Within each section, items with ticket numbers go at the top, in ascending order by ticket number.
* For items with multiple ticket numbers (for example, "Tickets 256004, 260822"), sort by the lowest ticket number.
* The sort key is the first (or lowest) number in the ticket reference in parentheses. Ignore a "#" prefix, so `#292299` sorts as 292299.
* Sort strictly by ticket number. Do not leave an item out of the sort or reorder it because its number looks wrong, too low, too high, or like a possible typo. Sort first, then flag the number (see "Flagged for your review").
* Items without ticket numbers follow, group release note items by content type (for example, all items about Mendix Portal together, all items about Maia together, etc.).
* Sort only within a section. Do not change the order of sections.

### 3. Align With Previously Published Release Notes

* For each item with a ticket number, search the other release note files for the same ticket number (for example, `grep -rn "Ticket 253896" content/en/docs/releasenotes/`). Also search for the number inside multi-ticket lists, such as "Tickets 253896, 260822".
* If the ticket was documented in a different release, align the wording of the new item with the earlier release note. Reuse the earlier text unless the new item describes a different change. Keep the new item's release-specific facts.
* Do not change the meaning. If the two notes seem to describe different behavior, do not align them. Flag the difference instead.
* Apply rules 4 and 5 to the aligned text. If the earlier note uses a modal verb, do not copy it.

### 4. Do Not Use Modal Verbs

* Remove modal verbs (can, could, may, might, should, would, must, shall, will) and use the past simple or present simple instead.
* Release notes are written as "We fixed an issue where..." or "We improved...". Describe what happened or what is true now.
* Examples:
    * "could lead to an error" becomes "led to an error" (for a fixed issue) or "leads to an error" (for current behavior).
    * "users can now configure" becomes "users configure" or "you configure", or rephrase minimally, for example "We added the ability to configure...". Do not change the meaning.
* If removing a modal verb would change the meaning (for example, a real obligation or possibility), keep the meaning, rephrase minimally, and flag it in your summary.
* Do not change text in code formatting or quoted UI and error messages.

### 5. Check the Style Guide

Review all release notes against the Mendix style guide files in `content/en/docs/community-tools/contribute-to-mendix-docs/style-guide/` (`grammar-formatting.md`, `terminology.md`, `product-naming-guide.md`), and the Microsoft Writing Style Guide as a fallback.

Follow the scope and approach of the `docs-proofread` skill:

* Fix spelling, grammar, punctuation, capitalization, and terminology.
* Fix broken Markdown syntax. Bullet lists use asterisks.
* Make sure the required front matter fields (`title`, `url`, `description`) are present.
* Apply product naming and terminology rules (for example, Studio Pro, Mendix Portal, "microflow", "nanoflow").
* Do not use "e.g." or "i.e.".
* Release notes may use first-person plural ("we"). Do not change it.
* Wrap literal code, filenames, paths, and command-line input in code font. Do not modify existing code-formatted text.
* Keep ticket references in the existing format, for example `(Ticket 253896)` or `(Tickets 256004, 260822)`. Fix "Ticket" and "Tickets" to match the number of tickets.
* Do not add product claims, technical behavior, ticket numbers, or release facts.
* Do not rewrite sentences for style beyond what's needed. Never change or alter the meaning of a release note.
* Do not remove Markdown comments.

Do not delete items or substantial content. If something looks wrong (for example, a duplicate item or a missing ticket number), flag it instead.

## After Completing Edits

* Verify the ordering. For each section, list the ticket numbers in their final order and confirm they are ascending, with all ticketed items before items without ticket numbers. Do this with a command (for example, grep), not by eye.
* Report what changed in a concise summary, grouped by rule: reordering, alignment with earlier release notes (name the file each came from), modal verbs removed, and style fixes.
* Under the heading "Flagged for your review", list anything you didn't change but that needs the writer's attention, with a one-line reason for each. This includes conflicts with earlier release notes, modal verbs that carry meaning, duplicate tickets, suspicious ticket numbers, and unclear wording. A suspicious ticket number is flagged only. It never changes where the item sits in the order.
