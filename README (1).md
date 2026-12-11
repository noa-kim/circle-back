# Circle Back

**Your year in meetings, played back.**

Circle Back turns an export of your work calendar into a story-style recap of how your time went: total hours, who you met with most, the meetings that ate your weeks, the outliers, your busiest seasons, and a playful meeting persona. Think of it as a year-end recap for meeting culture.

It runs entirely in your browser. Your calendar file is never uploaded, stored or sent anywhere.

👉 **Try it:** `https://<your-username>.github.io/circle-back/`
(Click **Try it with sample data** to explore with a made-up calendar before using your own.)

![Circle Back recap made with sample data](docs/screenshot.png)

---

## Contents

- [How it works](#how-it-works)
- [What you'll see](#what-youll-see)
- [Getting your calendar out](#getting-your-calendar-out)
- [Privacy: how your data is handled](#privacy-how-your-data-is-handled)
- [Before you start: safety tips](#before-you-start-safety-tips)
- [When you're done: delete your export](#when-youre-done-delete-your-export)
- [Sharing your recap safely](#sharing-your-recap-safely)
- [Supported files](#supported-files)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [Disclaimer](#disclaimer)
- [License](#license)

---

## How it works

1. **Export your calendar** as a CSV or .ics file (see [Getting your calendar out](#getting-your-calendar-out)).
2. **Open Circle Back** and drop the file in.
3. **Check what we found.** Circle Back shows a plain-language summary ("We found 932 meetings, about 846 hours…") and what it left out (solo focus blocks, cancellations, all-day events). It may also suggest items that look personal, which you can skip with one tap.
4. **Press Play** and tap through your recap. Tap the right side of the screen to go forward, the left side to go back, or use the arrow keys.
5. **Press Clear my data** when you're finished, then [delete your export file](#when-youre-done-delete-your-export).

Every card has a **How we counted this** note that explains the math. If something shows up that isn't really a meeting, tap **Not a meeting** and every card updates.

## What you'll see

| Card | What it shows |
|---|---|
| Time in meetings | Total hours, workdays and weekly average |
| In other words | Your hours as Jurassic Park viewings, Detroit–Chicago drives and space station orbits |
| Your rhythm | Busiest month, heaviest and lightest weekdays, biggest week |
| When it happens | Heatmap of meeting time by weekday and hour |
| Your people | Who you met with most, top 1:1, rising and fading collaborators |
| On repeat | Most frequent meetings and where the hours went |
| Who's in the room | Meetings you organized vs. were invited to, room sizes, video vs. in person |
| The art of no | Meetings declined and hours handed back |
| Worth a second look | Recurring meetings you often skip (just for you, never on the summary) |
| Pace | Back-to-backs, 2-hour focus windows and your longest open stretch |
| The outliers | Longest meeting, busiest day, earliest start, latest finish, biggest room |
| Themes and chapters | What your meetings were about, and which project led each quarter |
| The trend | Hours per week across the year |
| Your persona | Your top two meeting personas, like The Connector or The Deep Worker |
| Summary | A shareable card, with names hidden by default |

Some cards only appear when your file has the data behind them. For example, declines need RSVP information, and the people cards need attendees.

## Getting your calendar out

**Google Calendar**
Settings → **Import & export** → **Export**. You'll get a .zip file. Unzip it and use the .ics file for your main calendar. Google's export includes your RSVPs, so declines work.

**Outlook (classic, Windows)**
File → **Open & Export** → **Import/Export** → **Export to a file** → **Comma Separated Values** → choose your **Calendar** → pick a date range. This CSV doesn't include RSVPs, so the declines card won't appear.

**Apple Calendar (Mac)**
Select the calendar, then File → **Export** → **Export…** to save an .ics file.

**Other tools**
Any CSV with a title, a start, and an end or duration works. Attendees, organizer, a "My response" column (Accepted / Declined / Tentative), Show As (Free/Busy), Categories and Location unlock more cards.

> Export only the date range you need, such as this year, rather than your whole calendar history.

## Privacy: how your data is handled

Circle Back is built so your calendar never leaves your device.

- **Nothing is uploaded.** The file is read by your browser, in that tab, and nowhere else. There's no server, account, database or analytics.
- **Nothing is stored.** No cookies, no local storage. Closing the tab or pressing **Clear my data** erases everything Circle Back loaded.
- **The page can't phone home.** A built-in security rule (a Content Security Policy) blocks the page from making network connections. Fonts are embedded, so it doesn't even load anything from Google Fonts.
- **Sensitive events are masked.** Events marked Private or Confidential in your calendar appear only as "Private event." Things that look personal (appointments, flights, errands) appear as "Personal event," and neither is ever spotlighted as an outlier.
- **Descriptions are never shown.** If your file includes meeting descriptions, they're only scanned for focus-work keywords.

**Don't take our word for it. Check it yourself:**

1. Open Circle Back, then open your browser's developer tools (F12, or Cmd + Option + I on a Mac) and go to the **Network** tab.
2. Load your calendar and play the recap.
3. You'll see no network requests carrying your data. You can also disconnect from the internet after the page loads, or download `index.html` and open it offline. It works the same.

The whole app is one file, [`index.html`](index.html), so anyone can read the code.

## Before you start: safety tips

- **Check your employer's rules first.** Many organizations don't allow work data on personal devices or personal accounts. If yours doesn't, only use Circle Back on a work-approved device, and never move an export to a personal email, cloud drive or USB stick to get it there.
- **Remember what's in a calendar.** Meeting titles can include colleagues' names, project codes, HR matters, customer names and, in healthcare, sometimes patient information. Treat the export like any other confidential work file.
- **Save the export somewhere you'll remember,** like your Downloads folder, so you can find it and delete it afterward. Avoid folders that sync to the cloud (OneDrive, iCloud Drive, Google Drive, Dropbox) if you can.
- **Don't email or message the file to yourself.** That creates copies on servers you can't easily clean up.
- **Use a device you trust,** not a shared or public computer.
- **Only use the official link.** Circle Back never asks you to sign in, enter a password or connect your calendar account. If a copy of this tool asks for any of those, don't use it.

## When you're done: delete your export

After your recap, press **Clear my data**, close the tab, then delete the export file itself.

**Windows**
1. Open File Explorer and go to where you saved the export (usually **Downloads**).
2. Look for files like `*.csv`, `*.ics` or a Google `*.zip`. Sort by **Date modified** to find them quickly.
3. Select the file and press **Delete**.
4. Empty the **Recycle Bin**: right-click it on the desktop → **Empty Recycle Bin**.

   *(Shift + Delete skips the Recycle Bin and deletes the file right away.)*

**Mac**
1. Open Finder and go to where you saved the export (usually **Downloads**).
2. Drag the file to the **Trash**, or select it and press Cmd + Delete.
3. Empty the Trash: Finder → **Empty Trash**.

   *(Option + Cmd + Delete deletes the file right away without using the Trash.)*

**Don't forget**
- **The .zip and the unzipped folder.** Google exports come as a .zip file plus whatever you extracted from it. Delete both.
- **Cloud-synced folders.** If the file was in OneDrive, iCloud Drive, Google Drive or Dropbox, deleting it locally moves it to that service's own recycle bin or "recently deleted" folder. Empty that too, on the website if needed.
- **Email and chat.** If you sent the file anywhere, delete those messages and their attachments, including from **Sent** and **Deleted Items**.
- **Phones and tablets.** If you opened the file on a mobile device, check its **Files** or **Downloads** app.
- **Browser download history.** Clearing your download list doesn't delete the file; it only removes the record. Delete the file itself as above.

> **A note on "permanent" deletion:** emptying the Trash or Recycle Bin is enough for everyday privacy. On modern computers with SSD storage, "secure erase" tools aren't reliable. The best protection is having full-disk encryption turned on (BitLocker on Windows, FileVault on Mac). Most work computers already have it.

## Sharing your recap safely

- The **Summary** card hides colleagues' names and meeting titles by default. Only turn on **Show colleague names and meeting titles** if you're sure it's OK to share them.
- **Look before you screenshot.** Other cards, like Your people, On repeat and The outliers, show real names and titles.
- The **Worth a second look** card is deliberately left off the summary. Keep it that way.
- The personas and stats are for fun and reflection, not a measure of anyone's performance.

## Supported files

| Format | Notes |
|---|---|
| CSV | Comma, semicolon or tab separated. Columns are matched automatically and can be changed under **Edit columns**. Works with Outlook and Microsoft 365 exports and most other tools. |
| .ics / iCalendar | Google Calendar, Apple Calendar and others. Recurring meetings are expanded and cancellations removed. |
| Excel (.xlsx) | Not supported yet. Save it as CSV first. |

## Troubleshooting

- **"No meetings found."** Open **Edit columns** and make sure Start, plus End or Duration, point at the right columns. Then check the date range.
- **I show up in my own people list.** Open **Settings** and enter your name or email exactly as it appears in the file.
- **Personal events are counted.** Tap the suggested chips on the setup screen, add words under **Skip titles containing**, or tap **Not a meeting** during the recap.
- **My hours aren't 9 to 5.** Set **Workday starts** and **Workday ends** in Settings. Focus windows and early or late meetings will use your hours.
- **No declines card.** Your export doesn't include RSVPs. Classic Outlook CSV exports don't.

## Contributing

Issues and pull requests are welcome. Two rules keep users' data safe:

1. **Never commit real calendar files**, even "test" ones. Use the built-in sample data (Alex Rivera's fictional year) for testing, screenshots and bug reports. The repository's `.gitignore` blocks `.csv`, `.xlsx`, `.ics` and `.zip` files as a backstop.
2. **No network access, ever.** Pull requests that add network requests (`fetch`, analytics, outside scripts or fonts, tracking pixels) or loosen the Content Security Policy won't be accepted.

When reporting a problem, describe the *shape* of your file (column names, date format) rather than attaching it.

## Disclaimer

Circle Back is a personal side project, provided **as is**, without warranty of any kind (see [License](#license)).

- **Results are estimates.** They're worked out from what's in your export, using rules and keyword matching that can get things wrong. Use them for reflection, not for decisions about pay, performance or staffing, and never to evaluate other people.
- **You're responsible for your data.** Follow your employer's policies on exporting and handling calendar data, and delete exports when you're done.
- **Not affiliated with any company.** Circle Back isn't affiliated with or endorsed by Microsoft, Google, Apple, Spotify, or any employer. Product names are used only to describe compatible formats. Movie runtimes and other comparison figures come from public sources and are approximate.

## License

[MIT](LICENSE) © 2026 &lt;your name&gt;
