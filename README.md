![HOBS for Windows](assets/hobs-workday.svg)

**Start with a matter. Open its workspace. Finish with a time draft.**

HOBS keeps a matter’s documents, AI projects, shortcuts and activity together in a Windows sidebar. Switch matters as your day changes. When you’re ready, export your notes and recorded work for a draft you can check and edit.

[**Download the Windows x64 preview · 1.9.16**](https://github.com/crowley15/HOBS-public/releases/download/v1.9.16/HOBS-1.9.16-Windows-x64-Public.zip) · [Setup](#get-started) · [Interface tour](SHOWCASE.md) · [FAQ](FAQ.md) · [Previous 1.9.9 builds](Previous-versions/1.9.9/) · [Release history](https://github.com/crowley15/HOBS-public/releases)

## HOBS on Windows

<table>
<tr><td width="58%" valign="top"><b>Set up your workspace</b><br><br><img src="assets/windows/setup.png" alt="HOBS in light mode showing the three setup steps and Prepare setup ZIP"></td>
<td width="42%" valign="top"><b>Check your dashboard</b><br><br><img src="assets/windows/dashboard.png" alt="Search reviewed dashboard work in light mode"><br><br>Find saved work and dates. Open the source to verify what changed.<br><br><b>Export a day of work</b><br><br><img src="assets/windows/export.png" alt="Date selector and Export time button"></td></tr>
</table>

<table>
<tr><td width="48%" valign="top"><b>Restore a saved layout</b><br><br><img src="assets/windows/layouts.png" alt="Drafting layout with Word beside Outlook and Zoom"></td>
<td width="52%" valign="top"><b>Dictate or give a command</b><br><br><img src="assets/windows/speech.png" alt="HOBSpeak dictation preview and voice commands"><br><br><b>Keep a time note</b><br><br><img src="assets/windows/time-note.png" alt="Enter or dictate a note and choose its matter"><br><br>Use the note alongside recorded activity when you review the day.</td></tr>
</table>

*Windows screenshots in light and dark mode. Client and matter information has been omitted.*

## A workday in HOBS

| When you want to… | Start here |
| --- | --- |
| **Get set up** | In **Help** or **Settings**, open **Setup & walkthroughs** and choose **Set up HOBS with ChatGPT**. Prepare one ZIP with the instructions inside, share it with an approved AI project, then review the reply in HOBS. Repeat with **Update HOBS information** as your work changes. |
| **Start your morning** | Run **Start my workday** to open saved resources. Save a window layout and pin it to Favorites to bring your working arrangement back. |
| **Switch matters** | Search by client, name or number in **Launch**. Open the matter’s saved iManage destination, ChatGPT Project, Harvey Space, folder or web link. In automatic mode, select the switch notice within 15 seconds to undo. If several matters match, choose one for now or remember the exact match when offered. |
| **See what’s coming up** | Check the **Dashboard preview** in the sidebar. Open the full dashboard to search reviewed work and saved dates, inspect sources and change filters. Choose light or dark mode and a compact or expanded sidebar. |
| **Work by voice** | Press **Ctrl+Space** to dictate or **Ctrl+Alt+Space** to give a command. Try “Open this matter’s summary” or “Add a time note”. Check your shortcuts and personal vocabulary in Settings. |
| **Reconstruct the day** | When recording is on, HOBS tracks foreground activity locally. Review matter assignments, add manual notes and exclude unrelated work. **Export time** creates one ZIP for the selected day or date range. |

## Get started

1. Back up your profile and close HOBS. [Download the Windows x64 ZIP](https://github.com/crowley15/HOBS-public/releases/download/v1.9.16/HOBS-1.9.16-Windows-x64-Public.zip) and extract the entire archive to a new local folder.
2. Read **READ-ME-FIRST.txt**, then run **START-HOBS.cmd**.
3. Open **Help → Setup & walkthroughs**. Use an approved private AI project or add a matter yourself. Use **Ctrl+F** to find a matter or tool. Select **? → Walk me through it** on Launch, Time, Workspace or AI & tools for an illustrated tour.

For Word, open **AI & tools → Office tools → Word → Word setup**. The Windows ZIP includes toolkit 1.3.6. Back up your existing module and follow the setup steps in desktop Word. Check the document name before clicking a tool. The tool runs on that document when HOBS can verify it. Use **Details** to choose another document or save a favorite. Try it on a copy first.

**New in 1.9.16**

- Right-click the current matter in the sidebar and choose **Copy client matter number**. The format is always six digits, a hyphen and six digits. The Launch tour shows where to find it.
- Double-click a matter or press Enter on the highlighted result to switch.
- **Launch** puts **Open matter resources** above the workspace actions. Use the five tabs to switch between details, work, dates, people and links.
- **Favorites** lets you collapse categories and drag shortcuts or whole categories in the sidebar and in **Organize favorites**. Word shortcuts have shorter names.
- **Window layouts** keeps Edit and Delete available for saved layouts after refresh. Delete checks the name and contents again before removing the saved layout. Your open windows stay put.
- **Matter tracking** keeps the current matter when a shared client clue already fits. You can choose a matter for the current window without saving its title as a permanent link.
- **HOBSpeak** uses the same H as the taskbar and corrects “FERPTA” to “FIRPTA.” The taskbar recording dot is red when recording and green when stopped.
- **Voice commands** run a sole match directly. Similar matches still give you a choice.
- **Speech notices** have a Close button and appear near the bottom. A no-text notice clears after 15 seconds. Use **Last dictation** below Recording after an interruption.
- **Dictation recovery** offers **Copy full dictation** if you switch windows during insertion. Select any partial text before pasting the full version.
- **Welcome and walkthroughs** cover HOBSpeak after Workspace. The defaults are **Ctrl+Space** for dictation and **Ctrl+Alt+Space** for commands. Press the same shortcut again to finish.
- **Built-in vocabulary** now includes 12,306 terms and phrases. Personal additions are optional.
- **Recording notice** explains what stays on your PC, how activity relates to matters and why time entries need your review. The app list stays in Settings. Your exclusions still apply.

**Setting up HOBSpeak and Word**

For a personal vocabulary supplement, choose **Settings → HOBSpeak → Create vocabulary ZIP**. Attach the file in ChatGPT, then use **Add personal word list** for the reply. HOBS protects your last dictation with your Windows account. Clipboard history or sync can keep a separate copy.

With a copy of your file open in desktop Word, press **Ctrl+Alt+Space** by default, say **“Apply Bold defined terms to this document”** and press the shortcut again. A matched tool can run immediately. If HOBS cannot verify the active document, choose the file from the list. If no document is available, open one and choose **Check again**.

Use **Favorites → Organize favorites** to group or reorder shortcuts. If a task fails, choose **? → Help me fix this** for step-by-step instructions.

## What stays under your control

Recording is optional. Preparing a ZIP saves a local file. You decide whether to share it and which approved service to use. Review any proposed updates, time entries and deadlines before relying on them.

The preview includes the Word toolkit. Follow your organization’s macro policy before installing it. Linked services require your own access and configuration. iManage can use a browser or a configured desktop destination.

[Capabilities](CAPABILITIES.md) · [Product vision](VISION.md) · [Development updates](UPDATES.md) · [Proprietary software notice](NOTICE.md)