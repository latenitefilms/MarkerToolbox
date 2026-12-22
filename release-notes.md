# Release Notes

### v2.0.0 (26)

**🎉 Released:**
- Wednesday 23rd December 2026

**🎉 New Features:**
- Marker Toolbox now always uses Dark Mode to match Final Cut Pro. This includes the standalone app, Settings, sheets, popovers, panels and the Final Cut Pro Workflow Extension.
- The Final Cut Pro Workflow Extension now has a control bar inside the window and switches to a compact layout as you make the window smaller.
- You can now type a frame count directly into the Inspector or use the steppers to adjust it one frame at a time.

**🔨 Improvements:**
- We’ve redesigned the interface for macOS 26, removed the overlapping glass cards from the sidebar and increased the contrast of links and badges in Dark Mode.
- File panels now open as dark sheets without blocking the rest of the app.
- In **Settings → AI Providers**, select a provider on the left to see its settings on the right. The provider’s status updates as soon as you save or remove an API key.
- If you used ChatGPT in Marker Toolbox v1.x, simply enter a new API key. Marker Toolbox no longer tries to import your old key, so you won’t see a prompt to unlock your login keychain to retrieve it.
- You can safely replace a saved API key. Marker Toolbox asks for confirmation before removing a key.

**🐞 Bug Fixes:**
- Fixed an issue where the sidebar, Inspector and title bar could extend past the top or bottom of the window and cut off controls.
- Restored the missing film icon beside **Apply to Clip** in the sidebar.
- Fixed an issue that made the **Acknowledgements** hard to read in Dark Mode.
- Fixed issues connecting to custom AI servers running locally or remotely. Empty workspaces no longer show a token estimate.
- When you filter the table, **Find & Replace** now searches and replaces text in the same set of rows.
- Fixed issues with **Undo** and exporting while you’re editing a table cell.
- Warning banners and popovers in **Staged Exports** now fit within the available space.
- Marker Toolbox now builds without warnings.

---

### v2.0.0 (25)

**🎉 Released:**
- Tuesday 22nd December 2026

**🎉 New Features:**
- You can now edit markers in a table before sending them to your timeline. Use **Find & Replace** to clean up comments and author names across the whole table or just the selected rows. Thanks Chris Hocking!
- Open Frame.io `.fiojson` files directly from Finder. Control-click a file and choose **Open With → Marker Toolbox**.
- Choose which version of a Vimeo or Wipster review to import and skip resolved comments. Thanks Moosefuel!
- Import Cubase and Nuendo CSV files, including dialogue and cue ranges. Thanks Ben Bartlett!
- Import marker names, types, notes and positions from Marker Data CSV files. Thanks Vigneswaran Rajkumar and Steffan Andrews!
- Change selected markers to Standard, To-Do, Completed or Chapter in one go. You can also set a default marker type. Thanks samplue and PuzzleHead555!
- Create title clips with markers, choose how many frames each comment stays visible, or hide the timecode and text overlays while keeping the markers. Thanks Knut Hake, kamilchudacik and Vigneswaran Rajkumar!
- Shift selected markers by a timecode or frame count, or add or subtract ten hours in one step. Batch changes apply to all exports. The Inspector’s **Timecode Offset** shifts only the FCPXML output. Thanks KenHell!
- Use Apple Intelligence on eligible Macs running macOS 26 or later, or choose Claude, Codex (OpenAI), Gemini, Grok or a custom OpenAI-compatible server. Thanks Stooovie!
- With **Manual Copy-Prompt / Paste-JSON**, you can copy a prompt into your preferred AI tool and paste the JSON reply back into Marker Toolbox without setting up an API key in the app. Thanks Kevin Luk!

**🔨 Improvements:**
- We’ve rewritten Marker Toolbox in Swift 6 and SwiftUI. The standalone app and the Final Cut Pro Workflow Extension now share the same editing workspace.
- The offline parser keeps continuation lines with the previous timed comment. Turn on **Allow Dot Separator** to read `6.12` as six minutes and twelve seconds. Thanks Iain Anderson and Matthieu Laclau!
- Import Adobe Premiere Pro marker and caption CSV files, including timecodes with semicolons. You can edit the markers and export an Avid Media Composer marker text file (`.txt`). Thanks Michael Angelo and Orlando Conde!
- Marker Toolbox 2.0 requires a Mac with Apple silicon running macOS 15.6 or later. Marker Toolbox v1.5.3 remains available for Intel Macs running macOS 12.3 or later and Apple silicon Macs running macOS 12.3 through 15.5.

**🐞 Bug Fixes:**
- Fixed an issue where **Send Back** couldn’t find Final Cut Pro for Creator Studio. The Workflow Extension now sends markers back to the edition of Final Cut Pro you’re working in. Thanks Matt Campbell!

---

### v1.5.3 (24)

**🎉 Released:**
- Thursday 11th December 2025

**🐞 Bug Fixes:**
- Fixed a frame accuracy issue when importing Frame.io comments. Marker Toolbox now uses the selected frame rate to place each marker.
- Added a workaround that sets the Final Cut Pro timecode generator’s **Timecode Base** to match the selected frame rate.

---

### v1.5.2 (23)

**🎉 Released:**
- 30th September 2025

**🔨 Improvements:**
- Add supported for Wipster's new CSV format. Thanks for reporting Alister Robbie!
- Updated TimecodeKit from v2.3.3 to v2.3.4. Thanks Steffan Andrews!

---

### v1.5.1 (22)

**🎉 Released:**
- 15th May 2025

**🔨 Improvements:**
- Add supported for Vimeo's new CSV format. Thanks for reporting Matt!
- Updated TimecodeKit from `v2.0.11` to `v2.3.3`. Thanks Steffan Andrews!

---

### v1.5.0 (21)

**🎉 Released:**
- 30th January 2025

**🥳 New Feature:**
- Added support for MP4 Chapter Markers (such as Hybrid MP4 recordings from OBS). Thanks for suggesting Adam Olivero!

---

### v1.4.2 (20)

**🎉 Released:**
- 6th January 2025

**🐞 Bug Fix:**
- The "Apply Markers to Existing Final Cut Pro Clip" drop zone now works correctly with FCPXML v1.13 and Final Cut Pro 11. Thanks for reporting Jeff Roy!

---

### v1.4.1 (19)

**🎉 Released:**
- 13th August 2024

**🐞 Bug Fix:**
- Fixed a bug/regression introduced in the v1.4.0 update where we accidentally broke "Process Comments Locally". Apologies! HUGE thanks to KenHell, Maksim Tarasenko, Gary Roll and Hamin Yoon for reporting!

---

### v1.4.0 (18)

**🎉 Released:**
- 2nd August 2024

**🔨 Improvements:**
- Added support for Adobe Premiere CSVs. Thanks Michael Angelo!
- Wipster CSV support has been improved. We now display replies properly.
- Frame.io FIOJSON  support has been improved. The markers on 29.97fps projects should now more accurately match the Frame.io website. Thanks Shih-Cheng Yang!
- All of the timecode processing logic and maths has been completely redesigned and rewritten, so that we can better support all frame rates, and ensure everything is frame accurate. We now use TimecodeKit for timecode handling. HUGE thanks to Steffan Andrews for his incredible work!
- The default ChatGPT prompt has been updated to work in frames, rather than seconds for better accuracy. If you have a custom prompt, you should press the "Reset Prompt" button in the bottom settings to update the prompt to the new format.
- The latest OpenAI ChatGPT models are now supported.

---

### v1.3.2 (17)

**🎉 Released:**
- 6th May 2024

**🐞 Bug Fix:**
- Fixed support for the latest Frame.io V4 FIOJSON format. Thanks for reporting D.L. Watson!

---

### v1.3.1 (15)

**🎉 Released:**
- 24th April 2024

**🐞 Bug Fix:**
- Fixed support for the latest Vimeo CSV format. Thanks for reporting Dave & YevantZ!

---

### v1.3.0 (14)

**🎉 Released:**
- 30th June 2023

**🥳 New Features:**
- Added the ability to export Avid Media Composer Marker Text files. Thanks for suggesting Scott Simmons!
- Added support for importing the Timecode+ TSV format. Thanks for suggesting pulpjedi!

**🔨 Improvements:**
- Various improvements to the user interface. Marker Toolbox now looks a lot nicer!
- We moved the OpenAI API key into the Settings panel, and added a "Validate" button so that you can check that the API key is valid.
- All settings are now saved between the main application and the Final Cut Pro Workflow Extension, meaning that if you change a setting in the Workflow Extension, it will also change in the main application and vice versa.

---

### v1.2.0 (11)

**🎉 Released:**
- 22nd June 2023

**🥳 New Features:**
- The main Marker Toolbox application now shows the full user interface, so that you can use it as a standalone application - instead of just as a Final Cut Pro Workflow Extension.
- Added a **Save Resolve EDL** button, to allow you to export comments as a Resolve EDL. Thanks for suggesting Scott Simmons!
- Added a **Save FCPXML** button, allowing you to save a FCPXML without Final Cut Pro running.
- Added ability to **Apply Markers to Existing Final Cut Pro Clip**. This allows you to drag in a Clip, Multicam Clip or Synchronised Clip from Final Cut Pro, apply markers to it, then send it back to Final Cut Pro. Thanks for your suggestions Iain Anderson & Kevin Luk!
- We now support the Frame.io `FIOJSON` format, including annotations. Whilst the official Frame.io Workflow Extension does essentially do exactly the same thing as Marker Toolbox, the titles imported are basically unreadable, so Marker Toolbox corrects this. We also have slightly nicer/simpler looking arrow annotations. Marker Toolbox also seems to render annotations more correctly than the Workflow Extension in some cases (i.e. there are times when annotations seem to be missing from the Frame.io Workflow Extension). Thanks for suggesting Jeff Asher & Benjamin Evans!
- Over the last week Dropbox accidentally broke `JSON` exporting support for Dropbox Replay, and when they fixed it, they accidentally used the "condensed version" (used by `CSV`) of the `JSON`. This has now been fixed on the Dropbox Replay end, however Marker Toolbox now supports this alternative `JSON` format, just incase it ever happens again.

---

### v1.1.0 (9)

**🎉 Released:**
- 16th May 2023

**🥳 New Features:**
- Added [Wipster](https://www.wipster.io) CSV support. Thanks for suggesting Alister Robbie!

**🔨 Improvements:**
- The **Process Comments Locally** algorithm now supports time units without spaces in-between (i.e. "1hr10mins"), and shortened time units (i.e. "h", "m", "s", "f"). Thanks for reporting Matthieu Laclau!

---

### v1.0.1 (8)

**🎉 Released:**
- 8th April 2023

**🥳 New Features:**
- Added support for Dropbox Replay JSON files. Thanks for suggesting Aaron Trinder!

**🔨 Changes:**
- Vimeo CSV files will now use Frame Rate setting, instead of defaulting to 25fps.

---

### v1.0.0 (7)

**🎉 Released:**
- 6th April 2023

This is the first release of Marker Toolbox. Woohoo!
