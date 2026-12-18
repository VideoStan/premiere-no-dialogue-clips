# Remove no-dialogue clips from a Premiere Pro sequence

**Delete All Pauses** in Text-Based Editing never removes a clip that has no words at all. A clip without dialogue
adds nothing to the transcript, so Premiere has no pause to cut there. These two tools remove those clips, and leave
alone the clips you set to **Ignore Transcription**.

- **No-Dialogue Clip Finder** (`no-dialogue-finder.html`): a web page that reads your saved project file and
  makes a list of the clips to remove. It runs in your browser on your own computer; nothing is uploaded. It's free.
- **Remove Listed No-Dialogue Clips** (`Remove Listed No-Dialogue Clips.dsl.json`): a script for **Automation
  Agent**, a Premiere extension from mamoworld. It removes the listed clips with a ripple delete. Automation Agent is
  a paid extension with a free trial. The script runs without AI.

**[Open the No-Dialogue Clip Finder](no-dialogue-finder.html)** · **<a href="Remove%20Listed%20No-Dialogue%20Clips.dsl.json" download>Download the Automation Agent script</a>** (right-click and choose *Save link as* if it opens as text)

## What you need

- Premiere Pro 26.5 or later. The clips must be transcribed and the project saved.
- Automation Agent installed in Premiere (Window > Extensions > Automation Agent).
- A current desktop browser (Chrome, Edge, Firefox or Safari).

## Steps

1. **Make a copy of your project.** In Premiere, choose File > Save As and give it a new name. Do all of the
   following steps on the copy. Your media isn't changed.
2. **Save the copy** (Ctrl+S / Cmd+S). The finder reads the file on disk, so it has to be saved just before you
   make the list.
3. **Make the list.** Open the **No-Dialogue Clip Finder** (link at the top of this page, or double-click `no-dialogue-finder.html` if you downloaded it). Drop the saved `.prproj` on
   the page, choose the sequence and click **Find no-dialogue clips**. Check the results table, then click
   **1. Download removal list**. This saves a file ending in `removal list.csv` to your Downloads folder; it is
   the file the script needs. **2. Download clip report** is optional: a table of every clip and why it was kept
   or listed, for reading in Excel.
4. **Load the script.** In the Automation Agent panel, click **Load** at the top and choose
   `Remove Listed No-Dialogue Clips.dsl.json` (the script you downloaded from the link at the top). (To keep it handy, you can also put the file in your Automation
   Agent User Library folder and refresh the Library.)
5. **Open the sequence** in the Timeline so it is the active sequence. Don't edit it after step 2.
6. **Run the script.** Click **Run** in the panel and choose the removal list when asked. The script
   first checks that every listed clip is where the list says, and stops without changing anything if not. Then it
   asks you to confirm and removes the clips, starting at the end of the sequence. It takes about one second per clip,
   so several hundred clips take a few minutes.
7. **Check the result** and save. If anything looks wrong, close the copy without saving; your original project
   is untouched.

## Notes and limits

- A clip counts as "no dialogue" when its part of the source transcript has no words. Filler words (um, uh) are not
  counted unless you tick that option on the page.
- Clips set to Ignore Transcription are always kept, whether or not they have words.
- Clips whose media has no saved transcript are kept and are listed in the report.
- Linked video and audio are removed together. If another, unlinked clip on a different track overlaps a
  no-dialogue clip, that clip is kept, because a ripple delete there would shift or cut the other clip. The report
  shows these.
- Clips with speed changes are matched as if they were at 100% speed.
- The finder reads the transcript that Premiere stores inside the project file. Adobe doesn't document that format,
  so a future Premiere version could change it. If the page finds no words at all, it says so.

Made by Stan Jones (Adobe Community Expert) with Claude, December 2026. Tested on a 1 h 56 min sequence with 2,089
clips (Premiere Pro 27.0): 288 clips removed, 1,801 kept, about one second per clip.
