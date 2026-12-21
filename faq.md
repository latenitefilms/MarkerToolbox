# Frequently asked questions

## Which CSV files can I import?

Use UTF-8, keep the header row and include the columns for one of the layouts below. Additional columns can be present. Use a CSV exporter that quotes fields containing commas or line breaks.

| Source | Recognised header example |
| --- | --- |
| Premiere Pro captions | `Start Time,End Time,Text,Layer ID` |
| Premiere Pro markers | `Marker Name,Description,In,Out,Duration,Marker Type` |
| Marker Data | `Marker Name,Marker Type,Notes,Marker Position` |
| Cubase / Nuendo | `Track name,Timecode In,Timecode Out,Description,Length,Comment,Character,Dialogue` |
| Vimeo | `Video Version,#,Timecode,Name,Note,Reply,Date Added,Resolved` |
| Wipster | `Title,Version,Timecode,Thread Id,Comment Type,Reply,Created By,Creation Date & Time,Comment,Task Completed` |

For example, save the following as a UTF-8 `.csv` file and open it at the frame rate used by your edit.

```text
Marker Name,Marker Type,Notes,Marker Position
Opening,Chapter,First shot,00:00:02:00
Pick-up,To Do,"Check focus, then colour",00:00:12:00
```

**Marker Data** imports the name and notes separately. Final Cut Pro marker output uses the label and can use the author as the marker note. If you need to preserve separate Notes text, keep the original CSV and check **CSV with Notes** before sharing. Use CSV for Marker Data. The TSV importer expects a Timecode+ export.

## Why do I see comments from an earlier cut?

A Vimeo or Wipster export can include multiple video versions. Choose the version in the Inspector after importing. **Ignore Resolved Comments** filters completed notes separately. Check the skipped count before assuming a row is missing.

## Why are my markers out of sync?

Check the source and project frame rates, drop-frame setting and start timecode. Premiere caption files can contain semicolons, so try the original export before editing punctuation. Apply to Clip measures the marker position from the clip start. If the first note uses absolute timecode `02:00:26:05` on a clip starting at `02:00:00:00`, compare a test marker at `00:00:26:05`. Verify the result on the target clip before adjusting the full batch.

**Batch Actions** changes row times for all exports. The Inspector’s **Timecode Offset** affects FCPXML only. [See how to apply an offset once](/how-to-use/).

## Can I work without an AI account?

Yes. **Process Locally** reads timecoded notes offline. Apple Intelligence works on [eligible Macs](/system-requirements/). **Manual Copy-Prompt / Paste-JSON** also works without a provider key in Marker Toolbox. You decide where to paste the prompt.

## Does a cloud provider cost extra?

Cloud providers may bill your own API account for requests, including connection tests. Check your provider’s API pricing and limits. Never paste a key into your notes or a support message. [Review the privacy controls](/privacy/).

## Why does my app look different?

Check the version in About. These instructions cover 2.0. If you are using 1.5.3, the provider picker, marker table and other controls may differ. Check [compatibility](/system-requirements/) and the [upgrade steps](/installation/).

## How do I report an import problem?

Send the app version, macOS version, editor and edition, frame rate, starting timecode and expected versus actual marker position through [Support](/support/). Use a made-up example with the same headers. Keep private attachments, client notes and keys out of public issues.
