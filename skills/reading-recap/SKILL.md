---
name: reading-recap
description: Write a recap of what a reader read in Shelfy over a week, a month or a year, with time, pages, finished books and their own notes. Use when they ask for a recap, a summary of their reading, or how their month went.
---

# Reading recap

1. Work out the dates from `today` in the answer of any library tool. It is the reader's own date.
2. Call `get_reading_sessions` for those dates, and `get_stats` for the streak and the yearly goal.
3. Call `get_books` with status `finished` and sort `recently_finished`, and keep the books finished in those dates.
4. Call `get_bookmarks` and keep the notes saved in those dates. Quote a note exactly as it is saved.
5. Write the recap: total time and pages, the day with the most reading, books finished with their ratings, the book they are reading now and how far they are, and one or two notes.

Use only numbers from the answers. When a session has no time saved, count its pages only. If there was no reading in those dates, say that plainly.
