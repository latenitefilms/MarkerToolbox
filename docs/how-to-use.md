# How to use Marker Toolbox 2.0

Open Marker Toolbox from Applications or from the Extensions menu in Final Cut Pro. Both use the same workspace. If you are upgrading, start with the [installation guide](/installation/).

## Turn notes into markers

1. In the Inspector, set **Frame Rate** to match the edit. Check **Drop Frame** for projects that use it.
2. Paste your notes into the text editor. Try the example below.
3. Choose **Process Locally**. Check the table for skipped lines and confirm the first and last marker positions.

```text
00:12 Shorten the opening
01:05 Bring up the music
Fade it out under the interview
00:03:42:10 Check the caption
```

You should see three markers. **Attach Continuation Lines** keeps the untimed third line with the music note. Start a new marker with another time. To read `6.12` as six minutes and twelve seconds, turn on **Allow Dot Separator** in the Inspector. Leave it off if decimals in your notes are easy to mistake for times.

For each new import, Marker Toolbox starts with your saved defaults. Changing an import option can reprocess the source. If you have edited rows, check the **Reimport** notice first. Reimporting replaces table edits. **Undo** restores them.

## Open exported feedback

In the standalone app, choose **File → Open** or drop a file into the workspace. Opening several files together combines their markers in one table.

- **Frame.io** — Export comments as `.fiojson`. In Finder, Control-click the file and choose **Open With → Marker Toolbox**. To change the double-click default for all files of this type, use **Get Info → Open with → Change All**. Set the frame rate to match the reviewed asset. Compare **Range In**, **Range Out** and **Duration** with the source, especially when a duration has no unit. The importer assumes frames for a bare duration.
- **Dropbox Replay** — Import the exported `.json` file. Review replies, ranges and any warnings about drawings. If you need drawings, save or send the standalone compound clip and keep the accompanying media together.
- **Vimeo and Wipster** — Import the original CSV. When it includes several versions, choose a specific **Version** in the Inspector or leave **All Versions** selected. Turn on **Ignore Resolved Comments** to skip completed threads and check the skipped count. Set the default in **Settings → General & Defaults**.
- **Premiere Pro, Marker Data and Cubase/Nuendo** — Keep the original column headings and use UTF-8 CSV. See [supported layouts and examples](/faq/).
- **Other sources** — Open a Timecode+ TSV, a text or Markdown file, an MP4, M4V or MOV with chapter metadata, or an FCPXML file or bundle. For an OBS recording, check that the recording actually contains chapter markers.

## Interpret conversational notes

If your client writes “two seconds after that cut” instead of a timecode, try an AI workflow. Review the [privacy choices](/privacy/) first. Check the results against the original message before sending markers to the edit.

### Apple Intelligence

On a supported Mac running macOS 26 or later, choose **Apple Intelligence** in the AI picker and click **Extract with AI**. If the model is unavailable, check **Settings → AI Providers** for its status. You can always use **Process Locally** for timed notes.

### Your own provider or server

1. Open **Settings → AI Providers**. Find Claude (Anthropic), Codex (OpenAI), Gemini (Google), Grok (xAI) or **Custom OpenAI-Compatible**.
2. For a custom server, enter its **Base URL** first. Use HTTPS for remote servers. Enter your own API key if required, click **Save** and choose a model. If needed, enter a custom model ID supplied by the service.
3. Optionally click **Test Connection**. This uses a small test prompt and may incur a charge. It does not use your notes.
4. In the workspace, select the provider, then choose **Extract with AI**. Review the destination on the first remote request for each provider and server. Confirm only if you have permission to share the notes.

### Manual Copy-Prompt / Paste-JSON

1. Enter the notes and choose **Manual Copy-Prompt / Paste-JSON**. Click **Copy Prompt** and copy the prompt from the sheet.
2. Paste it into a tool you trust. Copy the JSON reply back into the corresponding reply field in Marker Toolbox. For long notes, keep each numbered prompt and reply together.
3. Check the marker count and any warnings. If the reply was cut short, get a complete reply or review which rows can be recovered. Only import with missing parts if you intend to leave those notes out.

You can also open **Paste JSON** from the workspace. This workflow does not need an API key in Marker Toolbox.

## Edit the marker table

- Use **Find & Replace** (Option-Command-F in the app) to change comments, authors or both. Check the match count and use **Selection Only** to limit replacements.
- Select rows and choose **Batch Actions → Marker Type** for Standard, To-Do, Completed or Chapter. The **Default Marker Type** in Settings applies when a marker has no explicit type.
- Adjust **Author**, **Replies** and **Date Added** before importing. The **Email** option supplies the word “Email” when the author is missing. It does not remove email addresses from the text.

### Shift markers once

| Goal | What to do |
| --- | --- |
| Shift all displayed rows, including for Avid or Resolve | Clear any search filter if needed. Use **Batch Actions → Select All**, then **Add 10 Hours**, **Subtract 10 Hours** or **Offset by**. |
| Correct only a later batch | Select those rows. **Offset by** accepts a signed frame count or timecode, such as `-00:00:02:00`. These edits change the table and can be undone. |
| Leave the table unchanged and shift only Final Cut Pro output | Set **Timecode Offset** in the Inspector. Check the first marker preview before publishing FCPXML. |

For a sequence starting at ten hours, adding ten hours changes `01:30` to `10:01:30:00`. If you already shifted the rows, leave the Inspector offset at zero to avoid a second shift.

## Send to Final Cut Pro

In the standalone app, use **Settings → Final Cut Pro → Send To** to choose Automatic, Final Cut Pro or Final Cut Pro for Creator Studio. If several copies match, choose the intended destination when prompted. The Workflow Extension gives priority to its host.

### Create a compound clip

Use the send button, drag the prepared markers into Final Cut Pro, or use **Save → FCPXML Compound Clip**. Check the Inspector before exporting.

- **Show Comment Titles** adds text to the timeline. **Title Duration** controls how many frames the text is visible, independently of the marker range.
- Choose **Gap Clip with Title** or **Title Clip with Marker**. Turn off **Show Comment Titles** to omit those titles.
- **Hide Overlay Clips** disables the timecode and text overlays while keeping the compound clip’s markers. You can also set it in **Settings → General & Defaults**.

### Apply markers to an existing clip

Drag a single clip from Final Cut Pro into the clip drop zone. When the app reports **Single clip**, choose **Apply Markers to Clip**. Review any warnings, then choose **Send Back** or **Save**. Check timing on a copy first, especially for multicam clips and sources whose timecode starts above zero. If you change markers or output options, apply them again before sending.

Final Cut Pro does not tell Marker Toolbox when an import finishes. Wait until the import is complete and any referenced media is secure before removing files from **Staged Exports**.

## Save for another editor

Open **Save** and choose **DaVinci Resolve EDL**, **Avid Media Composer Markers (TXT)** or **Premiere Pro Marker CSV**. For review and handover, try **CSV with Notes**, **Markdown Table**, **YouTube Chapters** or **PDF Contact Sheet** with a reference movie.

[Common questions](/faq/) · [Get support](/support/)
