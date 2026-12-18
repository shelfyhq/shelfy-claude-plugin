---
name: next-read
description: Help a reader choose the next book from their own Want to Read list in Shelfy. Use when they ask what to read next, which book to start, or which of their unread books fits a mood, a length or a genre.
---

# Choose the next book

1. Call `get_books` with status `want_to_read` to see the books they saved. Call it again with status `finished` and sort `rating` to see what they loved.
2. If they gave a mood, a length or a genre, keep only the books that fit. `pages`, `genres` and `series` are in the answer.
3. For a book in a series, check that they finished the earlier ones.
4. Offer up to three books. For each one, say in one sentence why it fits this reader, with a fact from their library, such as a book they rated 5 by the same author.
5. When they pick one, call `book_info` for it, so they see its cover.

If nothing on the list fits, say so, then use `get_recs` for books they do not have yet. Add a book with `add_book` only when they ask for it.
