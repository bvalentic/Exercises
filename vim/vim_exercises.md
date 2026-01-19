# vim Exercises

Four short weekend "sprints" to help complete `sample_original.js` while mastering Vim.

---

## Sprint 1: Search and "Clean"

**Goal:** Remove the placeholder `console.log` statements in the stub functions to make room for real code.

1. **Jump to the bottom:** Type `G`.
2. **Search backward for "Implement":** Type `?Implement` and hit `Enter`.
3. **Delete the console.log line:** Your cursor should be near the comment. Move down one line (`j`) and type `dd`.
4. **Repeat for the next one:** Type `N` (to find the next match moving upward) and then hit `.` (the dot command) to repeat the deletion.
5. **Finish:** Keep hitting `N` and `.` until all the "Not yet implemented" lines are gone.

---

## Sprint 2: Text Objects & Strings

**Goal:** Customize the error message in `createBook` using text objects.

1. **Navigate to the error:** Type `/cannot be empty` and hit `Enter`.
2. **Change inside quotes:** Type `ci"` (Change Inside Quotes).
3. **Type the new message:** "Whoops! We need a title for that book."
4. **Escape:** Hit `<Esc>` to go back to Normal mode.
5. **Go to the next string:** Move to the `console.log` on line 24. Instead of searching, use `f"` to jump "find" the first quote. Use `ci"` again to change it to "Book logged successfully!".

---

## Sprint 3: The "Yank and Put" (Copy/Paste)

**Goal:** Implement `getAllBooks()` by copying the structure of another log.

1. **Jump to line 24:** Type `:24` and hit `Enter`.
2. **Yank the line:** Type `yy`.
3. **Navigate to `getAllBooks`:** Use `?getAllBooks` to find the function.
4. **Put (Paste):** Move inside the curly braces and type `p`.
5. **Fix the logic:** Use `ci"` to change the string to `"Returning all books..."`, then use `o` to start a new line below and type `return books;`.

---

## Sprint 4: The "Change Inside" Challenge

**Goal:** Implement `deleteBook(id)` using a quick logic filter.

1. **Find the function:** Type `/deleteBook` and hit `Enter`.
2. **Enter the function:** Move the cursor inside the `{}`.
3. **Type the logic:** * Type `i` (Insert mode).
* Type `books = books.filter(b => b.id !== id);`
* Hit `<Esc>`.
4. **Indent correctly:** If the indentation looks messy, stay on that line and type `==` (Vim will auto-indent the line based on the file type).

---

### Weekend Tip: How to "Read" Your Keystrokes

When you are doing these exercises, try to say the "sentences" out loud. It helps your brain map the letters to actions:

* `diw` = "**D**elete **I**nside **W**ord"
* `ca(` = "**C**hange **A**round **P**arentheses"
* `yG` = "**Y**ank until the end of the **G**lobal file"

---


