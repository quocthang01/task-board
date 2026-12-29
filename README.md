# Task board

A task board for design and BIM projects: Board, Timeline, Projects, People and Reports.

Open it at https://quocthang01.github.io/task-board/

- **Your data stays in your browser.** The page sends nothing anywhere. Each browser and each computer has its own data.
- **Back up often.** Download backup, in the ⋯ menu, saves a file. Open a backup loads it, also on another computer. Clearing browsing data deletes everything that is not backed up.
- **The look is the same everywhere**: dark, whatever the computer or phone is set to. Light mode is in the ⋯ menu.
- **New versions** appear when you refresh the page. Your data is kept.
- **This repository is public.** It holds the app and made-up sample data only. Do not add backups, or real project, client or staff names.

## Questions

`questions.html` is a separate page for questions to engineers, each with screenshots: https://quocthang01.github.io/task-board/questions.html

- Ctrl+V adds a question with the screenshot, or adds the picture to the row being edited.
- Tick a question, Ctrl+C, then Ctrl+V makes a new question from it (or press Duplicate). The copy is open, dated today and has no answer.
- Ctrl+Z steps back through up to 50 actions, Ctrl+Y goes forward again. Both start afresh when the page is reloaded.
- Each question shows its English. The VI button opens a small box for the Vietnamese, which is only for you.
- Questions can be written in Vietnamese. The translator built into the browser (Chrome 138, Edge 148 or newer) writes the English on the computer itself. Only the English goes out.
- The ⋯ menu holds Undo, Sync, translation, backup, samples and light mode. Export holds Outlook, Excel, Word and Text style.
- Translation terms holds a construction glossary, Vietnamese = English, that the translation is checked against. "Translate with Copilot" copies a request for the company Copilot and takes its answer back by paste; the page itself contacts nobody.
- Several pictures in one question sit in a grid, two in a row, numbered Fig. 1, Fig. 2, on the page and in every export.
- "Add sample questions" shows made-up questions with drawings, marked Sample. "Remove the samples" takes only those away. The link questions.html#sample adds them on opening.
- "Text style" sets the font, size, bold, italic and colour of the heading row and the text, for Outlook, Excel and Word alike. It is remembered in the browser.
- Filter opens the filters: project, task, code, location, engineer, date. Locations that share the part before the first comma, such as "Level 3", can also be picked together. When it is closed, only those in use show. "Sync from Task board" copies projects, tasks, codes and people from the board in the same browser, only when pressed.
- The list goes out as a table for Outlook, an Excel file or a Word file, with the pictures inside and no link to this site.
- Questions and pictures stay in the browser (IndexedDB), and the page is not allowed to connect to any server. It has its own backup file.

Each page is one file, `index.html` and `questions.html`, with no build step. They include [ExcelJS](https://github.com/exceljs/exceljs) (MIT) for the Excel export, and the Nunito and Lora fonts (SIL Open Font License).
