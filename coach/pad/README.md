# Job Coach · Match & apply with Power Automate Desktop

This adds a **🎯 Match & apply** tab to Job Coach and a free Power Automate Desktop (PAD) flow:

1. **Curate.** Set your criteria (job roles, categories, skills, job type, work model, experience level, location, minimum pay, work authorization, industry, companies) and tick the job sites you want. These are the same 21 sites and filters as OptimHire's *Edit Preferences*.
2. **Bring in openings** in any of four ways: per-site search links built from your criteria, pasting an OptimHire results list, the **📥 Send to Job Coach** bookmark on any posting, or the free-AI search prompt.
3. **Queue** the matches you want, then download `apply-queue.json`.
4. **Run the PAD flow.** For each queued job it saves a tailored résumé (.docx and .pdf) and a cover note, opens the posting in Edge, fills the application form when you say so, and **stops for you to review and click Submit**.
5. **Load `apply-results.csv`** back into Job Coach to move submitted jobs to *Applied*.

Everything is free. Your data stays in your browser and in the files you download.

## One-time setup (about 10 minutes)

1. **Power Automate Desktop** comes with Windows 11. On Windows 10, install it free from the Microsoft Store ("Power Automate").
2. **Browser extension.** In PAD, go to *Tools → Browser extensions → Microsoft Edge* and turn the extension on in Edge. The flow uses your normal Edge profile, so the job sites you're signed in to stay signed in.
3. **Word** (desktop) is used to turn each tailored résumé into .docx and .pdf.
4. **Make the résumé folder** you named in *Match & apply → Step 4*, for example `C:\Users\you\Documents\JobCoach\Apply`.
5. **Create the flow.** In PAD, click *New flow*, name it **Job Coach Apply**, open [apply-assistant-flow.txt](apply-assistant-flow.txt), copy everything, click in the empty designer, and press **Ctrl+V**. Save.

If PAD flags an action in red after pasting (action names differ a little between PAD versions), double-click it and pick the matching option from the table below.

| # | PAD action | What to set |
|---|---|---|
| 1 | Display select file dialog | Filter `*.json` → `%QueueFile%` |
| 2 | Read text from file | `%QueueFile%`, UTF-8 → `%QueueText%` |
| 3 | Convert JSON to custom object | `%QueueText%` → `%Queue%` |
| 4 | Set variable | `%OutFolder%` = `%Queue['folder']%` |
| 5 | For each | `%Job%` in `%Queue['jobs']%` |
| 6 | Write text to file | `%Job['resumeHtml']%` to `%OutFolder%\%Job['fileBase']%.html` |
| 7 | Write text to file | `%Job['coverText']%` to `…_cover.txt` |
| 8 | Launch Word | open the .html file, not visible → `%WordInstance%` |
| 9 | Save Word document (Save as) | format *From extension*, `….docx`; again for `….pdf` |
| 10 | Close Word | without saving |
| 11 | Launch new Microsoft Edge | URL `%Job['url']%` → `%Browser%` |
| 12 | Set clipboard text | the .docx path |
| 13 | Display message (Yes / No / Cancel) | "Click Apply… Yes = fill this page" |
| 14 | Run JavaScript function on web page | `%Job['fillJs']%` → `%FillResult%` |
| 15 | Display message | "review, attach (Ctrl+V the path), Submit yourself" |
| 16 | Write text to file (append) | `%Job['id']%,%Status%,%Now%,…` to `apply-results.csv` |

## Each run

1. In Job Coach, open **🎯 Match & apply**, tick *queue* on the jobs you want (or *Queue the top 10*), check the Step 4 answers, and click **Download apply queue**.
2. In PAD, run **Job Coach Apply** and pick `apply-queue.json`.
3. For each job, Edge opens the posting. Click *Apply* and sign in until you see the form, then click **Yes** in the Job Coach box. Fields it recognizes are filled and outlined in green.
4. Attach the résumé: click the form's *Upload* button, press **Ctrl+V** in the file window (the path is already on your clipboard), and press Enter.
5. Check every answer, then **click Submit yourself**. Click **No** in the Job Coach box and say whether you submitted.
6. When the run ends, load `apply-results.csv` in *Match & apply → After a run*.

## What it fills

First, last and full name; email; phone; LinkedIn; website; city, state, ZIP and location; current title and employer; desired pay; notice period; years of experience; the cover note (in cover-letter text boxes); "Are you authorized to work in the US?" and "Will you need sponsorship?" (from your Work authorization choice); country (United States). It skips fields that already have a value, password and file fields, and anything it doesn't recognize, such as EEO and custom screening questions. Those are yours to answer.

## Ground rules

- **It never submits.** The flow has no click on any Submit button. You submit every application.
- **LinkedIn and Indeed** don't allow bots on their own apply flows, so the queue turns autofill off for them. The flow still opens the posting and saves your tailored résumé, and you apply by hand.
- **Résumé content** comes only from your master résumé. Without AI polish, each résumé is Rose's reordered draft. For reworded versions, use *Top 10 → Step 3* (free Copilot) before you download the queue.
- **Embedded forms.** Some sites put the form in a frame from another domain (for example, a Greenhouse form inside a company site). If nothing fills, open the form's own page (often an "Apply" link that opens a new tab) and click Yes again.
- **OptimHire** is the source list. Its *Apply now* button sends you on to the site the job lives on (Dice, Workday, the employer…). Open the job there and use **📥 Send to Job Coach** to bring in the full description and the real apply link.

## No Power Automate?

Use the **✍️ Fill application (Job Coach)** bookmark from Step 4. It runs the same form filler in any browser. Re-drag it after you change your answers.
