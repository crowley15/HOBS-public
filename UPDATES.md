# HOBS for Windows · change list

[Update an existing installation](https://github.com/crowley15/HOBS-public/releases/download/v1.9.48/HOBS-Update-1.9.48.zip) · [First install for Windows x64](https://github.com/crowley15/HOBS-public/releases/download/v1.9.48/HOBS.zip)

## [1.9.48](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.48)

- **Find a matter by description.** Open Launch → All matters. Type a phrase like “landlord consent for a sublease” and choose **Find by description**. Review up to three matches from saved names and summaries.
- **Check a possible match while recording.** When ordinary rules cannot identify the matter, open Recording status to see whether the wording points to a saved summary. You decide whether to change matters.
- **Work offline.** The comparison runs on your computer. It needs no AI account, API key, internet connection or dedicated graphics card.
- **What stays the same.** Your recording permissions, switching rules and time entries stay in your control. A similar description alone cannot switch matters or assign time. Close matches can still be wrong.
- **Compatibility.** This preview uses a bundled CPU model on Windows x64 with AVX2 and supports up to 2,000 matter descriptions. If unavailable, use the existing name and number search. The first comparison takes longer while HOBS prepares the saved descriptions in memory.

## [1.9.47](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.47)

- **Launch keeps its four lists.** Recent email, Upcoming dates, Documents and Work stay in place. In Documents, the open folder marks a local file. The dotted M marks an iManage document. Choose **+** to link a document. Check its name and version before saving.
- **Create an Intapp file in Time.** Drag a new Time ZIP into your chat. Drop the reply ZIP back into Time and review the entries. Choose a small, previously accepted .tim example the first time. Save the .tim in Downloads or your preferred folder. Check it before importing once in Intapp.
- **Drag a suggested date to Outlook** to create a tentative reminder. Export all leaves unaccepted suggestions out. HOBS spreads flexible follow-ups over lighter weekdays and keeps specific dates tied to the work.
- **Open a message once.** HOBS tries Classic Outlook first. If Outlook may already have opened it, the web option stays available on right-click. New information requests ask for a short description of the message itself.
- **Recording and time review.** Reviewing activity can run alongside recording. HOBS retries a temporary file lock before reporting a recording problem.
- **Windows updates.** From this build onward, the restart button runs the checked update command. The updater still needs Windows approval and uses START-HOBS.cmd to reopen HOBS. If the restart fails, use the manual steps in the release notes.
- **Document sources.** The iManage link must identify a document on the saved workspace server. A name from Recent is only a suggestion. HOBS never substitutes a cached copy for a managed document. Access, editing and check-in remain with iManage.

## [1.9.46](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.46)

- **Bring your email and documents into Launch.** Review the ready links together, filter by matter and skip anything you don’t want. The import receipt shows what was saved. HOBS no longer stops at 500 links.
- **Recover missing links.** If you already approved an update but missed the links, open AI & tools → Update HOBS information → Import results → Recover missing email and document links. Choose the original reply ZIP and review the missing links. Your other changes stay in place.
- **Plan your follow-ups.** Dashboard puts suggested reminders in date order. Open a suggestion to see why, then accept or change it. A suggestion stays out of calendar exports until you confirm it.
- **Open a specific message.** HOBS tries Classic Outlook first, then a verified filed copy when available, then the direct link in Microsoft 365. Moved messages can be checked in folders within the same mailbox. Access and available identifiers determine which route works.
- **Use the Matter Hub.** Work titles are shorter. Open an item for the full text. Look for messages from Inbox and Sent Items, contacts from To and Cc, and recent files in your linked matter folder. Check each group before opening a draft.
- **HOBSpeak** uses the sidebar colors for its copy preview. Startup troubleshooting stays in Settings. Automatic sign-in on managed PCs remains under development.

## [1.9.45](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.45)

**Reissued to fix information updates.** Large matter lists could stop HOBS from creating a request ZIP. This download corrects that problem.

**Already on 1.9.45?** Download the update again from the 1.9.45 release. HOBS only offers newer version numbers automatically.

1. Exit HOBS. Save the new update ZIP in the `HOBS\Updates` folder.
2. Choose **Extract All** and select a new folder inside Updates, such as `Reissue`. Run `UPDATE-HOBS-1.9.45.cmd` from that new folder. Leave the inner ZIP closed.
3. When HOBS reopens, go to **AI & tools → Update HOBS information** and create a new request ZIP.

- **Launch** brings the matter summary, email, documents, upcoming dates and open work together. Recent email mixes sent and received messages by message time. A fresh information update can add the sender, a short summary and exact Outlook links.
- **Work and dates** let you finish a task, edit the details, set a date or add it to today's time notes. Calendar exports use your naming preferences.
- **Updates** can now prepare the files and offer a restart from inside HOBS. Windows may still ask for permission. Automatic launch at sign-in remains under development.
- **Open an email** to try the exact item in classic Outlook first, then its Microsoft 365 link. Right-click for the web action or a verified filed copy when available. A subject alone never launches a search. Choose Update HOBS information for a first historical search and 60-day refreshes on fully covered matters. Access depends on your authorized sources.
- **Email group** lets you drag contacts into To or Cc, save a matter preset and review a draft. Client correspondence uses the client name. External groups use the matter name. You can change the subject.
- **HOBSpeak** shows a short sidebar receipt when it can confirm insertion. Otherwise, a five-second preview and a copy button help you recover the text. Last dictation stays available.
- **Start my workday** keeps you on the current page. In Launch, choose Repair startup if HOBS reports an issue. Confirm automatic startup at your next sign-in.

## [1.9.44](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.44)

- **Launch** returns to Matter Hub. Open Details and use Back to Matter Hub. Use the arrows beside connected project shortcuts for recent pages. Choose Customize to swap tiles or lists. Add note saves a draft in Time without leaving the Hub.
- **Recent email** filters out HOBS support, conflicting matter numbers and subjects without a reliable match. An information update can bring back exact Outlook links and documents. Review the proposals under Email and documents and select Include for the ones you want.
- **Open email and documents** with a click. HOBS tries classic Outlook when it has a message identity that it can check. Otherwise it uses an exact web link or offers a subject search. Right-click a document to show it in its folder.
- **Email group** combines saved contacts and reviewed To and Cc participants. Choose recipients, customize the subject and review the draft in Outlook. HOBS never sends it.
- **Dates** can be dragged to Outlook. Right-click a date to save it to Downloads. For undated work you can accept or change a suggested personal follow-up. It does not change a deadline.
- **AI & tools** follows the Workspace layout.
- **Windows sign-in** now reports the shortcut and sign-in command separately. If startup is on and the shortcut has never reported a start, Launch offers to replace it with the Windows sign-in command. The command still runs START-HOBS.cmd. Windows settings and organization policies remain in control.

## [1.9.43](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.43)

- **Launch** now opens Matter Hub for the selected matter. See its summary, open a folder, start an email draft or use your saved matter links. Choose **Customize** to change the lists, shortcuts and time totals.
- **Recent email and documents** refresh from permitted local activity while the Hub is visible. Reviewed updates can supply Outlook links. Open a linked message or search for a subject in Outlook. Drag dates into Outlook and check the timing first.
- **Matter recognition** uses distinctive phrases from approved updates. Save an **Always change** choice for a unique word to recognize it in another window. Shared words still need review. A saved chat ID helps only when the foreground app exposes it.
- **Windows updates** appear on the sidebar when HOBS starts and finds a newer public pilot. Read the changes and choose **Download update**. The ZIP goes to your Updates folder. You still choose when to install it.
- **HOBSpeak** keeps more context across pauses. When it cannot confirm delivery, use the temporary copy button or Last dictation. Check the field before pasting.
- **Windows apps** are available from Ctrl+F. Search for **Open an app or shortcut** or **Spotify**. Windows permissions still apply.

**Pilot checks** · Please check sign-in on your work PC and review your automatic time assignments. HOBS uses the activity you allow and reviewed records. It does not continuously read your mailbox.

## [1.9.42](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.42)

- **If HOBS didn’t open at sign-in**, open **Settings → Appearance → Sidebar and startup**. Check **Open HOBS when I sign in**, select **Use Windows sign-in command** and choose **Save changes**. HOBS backs up its Startup folder shortcut and uses the same START-HOBS.cmd through your Windows account. Your desktop shortcut stays in place.
- **To check the change**, save your work, sign out of Windows and sign in again. If HOBS stays closed, open it from the desktop and return to **Sidebar and startup** to see how far it got. If Windows turned startup off, choose **Open Windows startup apps** and check HOBS there.
- **Opening twice** brings the first HOBS window back, including when it was minimized. A second request during loading waits for the first window. Starting HOBS manually preserves the last startup result.

**Under development** · Sign-in on managed PCs still needs confirmation. Please also check automatic matter assignments when using saved “Always change” words.

## [1.9.41](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.41)

- **One timeline.** Click Dashboard in the sidebar. Scroll through meetings, reminders and deadlines in date order. Look for the gold Today heading, local AM/PM times and each item's matter and type.
- **Check the details.** Search by matter or event, then select an item to see its source and next steps. Date only means no time was provided. Tentative and unverified dates remain labeled. Undated items stay at the end.
- **Outlook is optional.** Drag a dated item into Outlook, click its arrow for an individual calendar file, or select Export all (.ics) for the dated items in the Dashboard, including those hidden by search. Check uncertain dates before saving them in Outlook.
- **Your sources.** The Dashboard uses the information you have reviewed in HOBS. Refresh reads your saved information. Use Update HOBS information for a new review.

**Under development** · Consistent automatic switching for saved “Always change” words. Please check the current matter before relying on the assignment. Startup on managed PCs still needs confirmation at sign-in.

## [1.9.40](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.40)

- **Start my workday.** With a saved layout selected, HOBS maximizes the windows that will be visible, applies the layout, then checks it again 15 seconds later. It can catch a late window without reopening apps. Selecting a different layout cancels the follow-up.
- **Missing update ZIP.** In Update HOBS information, choose **Create new update ZIP**. The new request needs its own reply. You can also start another update alongside a saved request.
- **Windows startup.** Open HOBS once after updating. When sign-in is enabled, HOBS backs up an older HOBS startup shortcut and points it directly to START-HOBS.cmd. To create a missing shortcut, go to **Settings → Appearance → Sidebar and startup**, select **Open HOBS when I sign in** and save. Windows startup settings still apply.
- **Outlook.** HOBS uses the window title first to tell the mailbox from a message. It leaves macro approval to Outlook.

**Under development** · Consistent automatic switching for saved “Always change” words. Please check the current matter before relying on the assignment. Startup on managed PCs still needs confirmation at sign-in.

## [1.9.39](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.39)

- **Windows startup.** Open HOBS once after updating. If sign-in is enabled, HOBS backs up and replaces its earlier startup shortcut. Check the last launch attempt in **Settings → Appearance → Sidebar and startup**. Windows startup settings still apply.
- **Start my workday.** HOBS looks for a mailbox separately from an open message. It can wait up to a minute for a slow window without repeating an accepted launch. An explicitly saved second window still counts. HOBS skips duplicate command paths and checks for a running copy it can identify.
- **Compact and Rail.** Click another app to put the panel away. Click blank space on the HOBS sidebar to resume. Clicking a shortcut uses that shortcut. To return a file, drag it over the sidebar and into the drop box.
- **Time.** Enter saves the first note as typed. Choose **Review notes** to interpret shorthand. Use **Shift+Enter** for a new line.
- **Daily color schedules.** Type **900** for 9 o’clock. The schedule assumes morning for light and evening for dark. Use **900 PM** or **900 AM** to choose explicitly.
- **Recent chats.** Watch the new sidebar examples in the introduction and matter resources lesson. Only links associated with the current matter appear.

## [1.9.38](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.38)

- **Choose a reminder.** In Dashboard preview, the full Dashboard or **Matter details → Dates**, choose **Review suggested date**. Accept a day or choose another on the larger calendar. If there’s no suggestion, select **Set a reminder**. A new setup or information update can suggest up to three days based on the source. A confirmed date stays unchanged.
- **Save the reminder.** Drag the tentative calendar file to Outlook and check it before saving. HOBS shares your choice across these views for this session. If you already saved an item in Outlook, edit that item to avoid a duplicate.
- **Check startup.** Open **Settings → Appearance → Sidebar and startup**. Leave **Open HOBS when I sign in** selected and choose **Save changes** to repair the shortcut. HOBS now waits up to a minute for its files at sign-in and reports the last step it reached. If Windows has disabled HOBS, select **Open Windows startup apps**, enable HOBS, then choose **Check again**.
- **Add a workday command.** In **Workspace → Start my workday → Customize**, add a local command file. Paste the full path, check the file and choose **Allow and add**. Save the routine. HOBS runs the file when you start your workday. If the file changes, review it again.
- **Schedule Windows colors.** Choose **Fixed times** with AM and PM, or **Sunrise and sunset** with a nearby city. HOBS estimates daylight times locally using your Windows clock. Keep HOBS running for scheduled changes.
- **Finish dictation sooner.** HOBSpeak keeps the parts it has already recognized at pauses and checks the ending when you stop. Press **Esc** during recording to discard it. Finished text is copied and shown for 15 seconds. Use **Last dictation** to retrieve it.
- **Find previous versions.** Completed backups go in **HOBS → Previous versions**. Matching installers and update ZIPs go in **Previous versions → Updates**. HOBS leaves unrelated files alone and can try again at launch if a file was busy.
- **Watch the reminder guide.** Select **?** on the Dashboard or open **Help → Short video guides**. The library now has 12 tutorials plus the introduction. Setup, recording, information updates, Workday and Help have revised videos with matching captions and transcripts.

## Previous pilots

### [1.9.37](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.37)

- Replaced older HOBS sign-in shortcuts with a shortcut to the current start command, retaining a backup. An unfamiliar target is shown for your review.
- Added repair for a missing shortcut in Settings. Turning off sign-in leaves the desktop shortcut in place. Version 1.9.38 adds a startup check and a wait for slow storage.

### [1.9.36](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.36)

- Edit a command HOBSpeak didn’t match. Press Enter or choose **Try edited command**. Your words stay available if another correction is needed.
- “To export my time” requests today’s export. Specify yesterday or another date to change the period. An invalid date prompts a correction.

### [1.9.35](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.35)

- Matter dates include linked tasks, messages, follow-ups and calendar events, even beyond the Dashboard filter. See **Past and completed** for older items.
- Items without exact dates can carry a personal reminder shared with the Dashboard during the session. Export all includes upcoming items and reminders.

### [1.9.34](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.34)

- Drag a date or title to Outlook from the preview, Dashboard or matter. Select a due date or follow-up when both are present, or export the dates together.
- Calendar titles put the event first, followed by client, matter and number when known. Unverified items stay tentative. Undated work appears under **No date set**.

### [1.9.33](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.33)

- Use the arrow by iManage, ChatGPT Cloud, ChatGPT Work or Harvey to reopen up to five verified recent destinations for the matter.
- Setup and updates request project IDs, conversation IDs and last activity together. HOBS can also match local browser visits to known project addresses. An uncertain match stays out.

### [1.9.32](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.32)

- Name a Word preset, style article and section headings separately, edit list labels and hanging indents, and combine review checklists. Preview the preset before running it. Save presets to Favorites.
- Word presets check tracking for text and formatting and require visible markup. Try them on a copy and review the result in Word.
- Open preferences in the sidebar. Create Favorites categories before picking items. Star a matter from its summary. Added the Word preset video.

### [1.9.31](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.31)

- Updated the introduction, walkthroughs and ten tutorials for setup, matter links, recording, exporting, updating, workflows, layouts and help.
- Reopen a task’s video from its question mark. Read the transcript or watch offline with captions.

### [1.9.30](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.30)

- Save different window arrangements under one favorite. When your screens change, reuse assigned apps with one of six templates or arrange the windows yourself.
- HOBS remembers which windows were minimized and which was in front. Cancel leaves the saved layout alone.

### [1.9.29](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.29)

- Setup and information updates look for eligible matter links from the past 90 days by default. Choose a Chrome or Edge profile, inspect the links, remove individual links or turn the feature off.
- HOBS remembers your choice. Recipients see included addresses. The browser database and visit counts stay on your PC.

### [1.9.28](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.28)

- The file for your AI project is named **HOBS Information Update**. The Windows installer is named **HOBS-Update** with its version number.
- The request includes a project guide and asks the assistant to refresh it when allowed. Check the reply even if the guide needs to be added manually.
- Choose frequent sites to share for workflow suggestions. Review suggested shortcuts separately from matter changes.

### [1.9.27](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.27)

- Saved workflows appear immediately. Use **Return reply ZIP** to resume a request and **Manage → Edit or rename** to revise a general workflow.
- Drag ZIPs from setup, updates, workflows and Time. A larger return area appears below requests that expect a reply. Frequent sites can become one-click workflows.
- Search installed apps and Windows settings with **Ctrl+F**. Find apps by name in Workday. HOBS checks for requested windows and lets them settle before arranging them.
- Jump to troubleshooting, feedback or offline guides at the top of Help. Expand your message, check the diagnostics ZIP and choose **Open draft email**. You decide whether to send.
- Video guides gained a timeline and full screen. HOBSpeak recognizes “ChatGPT for Work” as well as “ChatGPT Work”. A direct shortcut click takes priority over the previous menu.

### [1.9.26](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.26)

- Put the introduction in Welcome, added offline lessons and created a desktop shortcut that runs **START-HOBS.cmd**. Restore it from **Setup & walkthroughs**.
- Create a workflow with typed or dictated steps and optional files. Drag the request to your assistant and review its reply. Run a saved workflow or select its name to manage it.
- Moved the outgoing information request above the reply. Back returns to **AI & tools**. Retired the separate Send files tool.
- Drag the Time ZIP directly into your chat. Open the active matter’s ChatGPT Work project by voice. Choose a saved layout at the bottom of the Workday editor.

### [1.9.25](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.25)

- Choose a Windows layout and delay in **Start my workday**. The routine opens or reuses your apps, then applies the layout. Later releases added checks for windows that take longer to open.

---

# Development updates

## December 23, 2026 — HOBS 1.9.9.5 for Windows

[Windows x64 preview](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.9.5). Use Ctrl+Alt+Space for commands. Ask for a matter resource, prepare a time export or run a saved layout. Word tools lists 98 actions with the separately installed 1.3.6 toolkit. Support drafts open with one fewer step.

## December 23, 2026 — HOBS 1.9.9.4 for Windows

[Download the Windows x64 preview](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.9.4). HOBSpeak now recognizes more resource names and commands for adding a time note, switching matters, opening saved AI resources and preparing an information update ZIP. Uploading remains manual.

## December 23, 2026 — HOBS 1.9.9.3 for Windows

[Download the Windows x64 preview](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.9.3). HOBSpeak processes speech inside the running app to address an administrator prompt. Live preview and safe cancellation remain available.

## December 23, 2026 — HOBS 1.9.9.2 for Windows

[Download the Windows x64 preview](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.9.2). Fixes a reproducible dictation cancellation crash while retaining live preview. Feedback and troubleshooting drafts include a removable combined diagnostics ZIP. Check logs for sensitive details before sharing.

## December 23, 2026 — HOBS 1.9.9.1 for Windows

[Download the Windows x64 preview](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.9.1). HOBSpeak now previews dictation, recognizes more spoken matter and application names, and appears directly in Settings. Shortcuts default on for new profiles.

## December 23, 2026 — HOBS 1.9.9 for Windows

[Download the Windows x64 preview](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.9). HOBSpeak adds local dictation, spoken commands and editable Time notes. Open Settings → Recording & privacy → HOBSpeak to enable Windows shortcuts. English Base is included.

## December 22, 2026 — HOBS 1.9.8.7 for Windows

[Download the Windows x64 preview](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.8.7). Help → Get started opens onboarding with a self-contained setup ZIP. The iManage launcher uses the saved matter workspace in Browser or Desktop mode.

## December 22, 2026 — HOBS 1.9.8.6 for Windows

[Download the Windows x64 preview](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.8.6). Start from Help or Update HOBS information to create a setup ZIP for a private ChatGPT Project. Preview the reply before approving changes. This version also centers the rail notification icon.

## December 22, 2026 — HOBS 1.9.8.5 for Windows

[Download the Windows x64 preview](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.8.5). Time now puts the date and export first. The update request saves to Downloads. This preview also revises Favorites, People and Office tools.

## December 19, 2026 — HOBS 1.9.8.4 for Windows

[Download the Windows x64 preview](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.8.4). The briefcase opens Matter details in Launch. Time now creates one local ZIP with drafting instructions, manual logs and recorded activity by matter. Check it for private information before sharing.

## December 19, 2026 — HOBS 1.9.8.3 for Windows

[Download the Windows x64 preview](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.8.3). Launch now combines matter search, details and resources. The narrow rail keeps Favorites and Dock visible. Time keeps the review open when sorting and exports included observations to CSV in one click.

## December 18, 2026 — HOBS 1.9.8.2 for Windows

[Download the Windows x64 preview](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.8.2). Window layouts shows the selected diagram and preview action together. Narrow screens now show the complete selected window identity below the picker, wrap the backup destination and keep recording controls visible. Feedback puts Save local note beside Review support draft.

## December 15, 2026 — A tour of the redesigned desktop

The [new gallery](SHOWCASE.md) follows a matter from the right-hand Launch dock to a saved time draft. Compare [Dashboard views](SHOWCASE.md#matters-and-dashboard) with three items, with no reviewed work and at a narrow width. The [Help section](SHOWCASE.md#help) now includes the actual article layouts for matter search, the matter desk and launching a workspace.

This refresh replaces the earlier gallery with dark-theme Blend previews. Older theme comparisons, recording tests and illustrations have been retired from the current tour. The [1.9.8 Windows pre-release](https://github.com/crowley15/HOBS-public/releases/tag/v1.9.8) is unchanged.

## December 3, 2026 — First interaction previews

The original gallery added light and dark previews, recording examples and dashboard illustrations. Those images document an earlier interface.

[Back to HOBS](README.md)
