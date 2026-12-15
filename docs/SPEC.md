# ReelDock v1 Specification

Status: draft for review. Milestone 1 is implemented and awaiting hands-on acceptance. See `TODO.md` for what has been verified.

## 1. Window layout

```
┌────────────┬──────────────────────────────────────────┬───────────┐
│ PROJECTS   │ 20261028_a                               │           │  title
│ 🔍 filter  ├──────────────────────────────────────────┤ INSPECTOR │
│ ● 20261103 │ ▾ 1 output (2)                           │           │
│ ● 20261028 │   tc_4K60.mov    │                       │ preview   │
│ ● 20261027 │   sc_4K60.mov    │                       │           │
│            ├──────────────────────────────────────────┤ name      │
│ FAVORITES  │ ▾ 3 video (41)                           │ size      │
│ media      │   FX3          ▸ │ RAYCAL2251.MP4 │      │ duration  │
│ Raycal     │   screen rec.  ▸ │ RAYCAL2245.MP4 │      │ codec     │
│            │   RAYCAL2263.MP4 │ RAYCAL2244.MP4 │      │           │
│ CARDS      ├──────────────────────────────────────────┤ tags      │
│ ⏏ Untitled │ ▾ 4 audio (4)                            │ ● Green   │
│  2 new     │   bgm.mp3        │                       │ + add     │
│            ├──────────────────────────────────────────┤           │
│            │ ▸ 5 picture (empty)                      │           │
└────────────┴──────────────────────────────────────────┴───────────┘
```

- **Sections** are stacked vertically inside a split view that fits the window, so there is no outer scroll and scrolling never gets trapped between nested areas.
- **Each section is a column browser.** Clicking a folder opens its contents in the next column to the right, as in Finder's column view. Columns scroll independently, and a section scrolls sideways when columns overflow.
- **If too many sections are open to fit**, each keeps a minimum height and the stack scrolls as a fallback.
- **Section height** can be dragged. Collapsed sections keep their position as a one-line header. Empty sections always collapse.
- **Default height:** `video` always gets the most. Other sections get more with more items, within a limit. A dragged divider overrides this.
- **Default state:** when a folder has numbered sections, only `output`, `video`, and `cover` start open. A folder with no numbered sections starts with everything open. Toggling a section is remembered by name.
- **Clicking anywhere on a section's header** toggles it, except on its buttons. A maximize button gives that section most of the height, and pressing it again restores the layout. Heights and collapsed states are remembered by section name, so `3 video` behaves alike across projects.
- **Selection** is one per window, across all sections. Selecting in another section clears the previous selection.
- **The inspector** is shared. It replaces Finder's per-browser preview column, which would not fit in a short section. It is 440 pt wide by default and can be dragged from 280 to 760 pt.
- **The inspector stays open.** Selecting or deselecting never shows or hides it. The toolbar button hides it for that window, until the button, Space, or an image edit brings it back.
- **With nothing selected,** the inspector shows the open folder: a project's thumbnail, its total size and file count, how many are videos, pictures, and audio, each top-level folder's count and size, and its dates. On the project list page it shows the same totals for the projects folder. The numbers recount after changes settle, and a count of a very large folder stops when something else is shown.
- **A section's columns scroll sideways** with a two-finger swipe or Shift and a mouse wheel, even with the pointer over a column.
- **Sorting:** each browser sorts by name, shooting date, size, or kind, ascending or descending, from the header's sort button, a section header's or empty column's context menu, or **View > Sort By**. Name starts A to Z, shooting date oldest first, size largest first, and kind A to Z. Folders stay on top by name, and a file with no value goes last in either direction. The choice is remembered by section name, and single browsers share one choice.
- **Shooting date** is what the file itself records: the Blackmagic Camera attribute, then a video's header, then a photo's EXIF, and last the file's creation date. Those are read in the background only for a browser sorted by date, and kept in memory.
- **Grid:** the header's grid button, its context menu, or **View > Show as Grid** (`⌘3`) shows a browser's columns as tiles with a picture, tag dots, name, and size. `cover`, `picture`, and `photo` sections start as grids, and the choice is remembered by section name. A grid section keeps room for a whole row of tiles. Selection, drag and drop, context menus, rename, and file commands work as in a list. Arrow keys move between tiles, Left from a row's first tile goes to the column before, and Right from a folder goes into it.

## 2. Folders and sections

Any folder can open in either mode, and the mode can be switched per window:

| Mode | Used by default for | Behavior |
| --- | --- | --- |
| Sections | Projects, and folders containing numbered subfolders | Each first-level subfolder is a section |
| Single browser | Other folders | One column browser fills the window |

A `media/202611` window can be switched to sections mode to show `video`, `audio`, and `photo` together.

Rules for building sections from what is on disk:

| On disk | Result |
| --- | --- |
| `3 video`, `3video` | Numbered section, sorted by number. Both spellings exist in real projects. |
| Other first-level folders | Their own sections, after the numbered ones |
| Loose files at the project root | A `Files` section |
| Dot-files, `.DS_Store`, and files the system marks hidden | Hidden unless "Show hidden" is on |

Project list rules:

- Projects are the direct subfolders of the chosen root, newest first by the date in the name.
- The sidebar and the project list page show a 16:9 thumbnail for each project: a picture in its numbered `cover` folder named `cover … 169`, the first in name order when there are several, otherwise the first frame of the first video in its numbered `video` folder, looking at most two folders down. A project with neither shows a placeholder. Thumbnails follow changes to those folders.
- Both lists show each project's file count and total size: at the end of the row on the project list page, and after the date in the sidebar, which drops the count and then the size when it's too narrow. The size includes hidden files, to match Finder. The count leaves them out and counts a package as one file. Numbers appear once counted, and update a second after changes settle.
- `00000000_*` folders are templates and are not listed.
- Projects can be filtered by name, and by one tag from the menu beside the filter field. A tag no project has any more stops filtering.
- Opening a project that is already open in another window brings that window forward.

Contents load only when they are shown. Real projects can contain Python environments, Git repositories, and deep proxy trees, so opening a project never scans the whole of it. Finding a thumbnail reads only the project's top level and its cover and video folders. The one full scan is the count and size in the project lists, which runs in the background and only for rows that have been shown.

## 3. Windows

- One project per window, with no tabs: the sidebar switches projects. `⌘N` opens another window, to work on two side by side, and `⌘W` closes one.
- A new window shows the project list.
- A button beside the window's title copies the open folder's full name, including its date. It shows a check for a moment, and is off on the project list page.
- Open windows, and the path open in each section, are restored on launch. Missing paths are skipped. A window saved with tabs by an earlier version reopens on the tab that was in front.
- Closing the last window keeps them saved, so clicking the Dock icon or launching again brings them back, as after quitting.

## 4. Sidebar

Listed in this order, because the project list is the longest:

- **Import:** mounted cards and the Downloads folder when it holds camera clips, with a count of clips not yet imported.
- **Favorites:** any folder or project, added by button or drag, and reorderable.
- **Projects:** the chosen root's list, with a filter field.

Clicking opens the folder in the current window, or brings forward the window that already shows it. The sidebar keeps keyboard focus, as Finder's does, so its selection stays highlighted. Opening a folder any other way gives the browser keyboard focus, so the arrow keys and file commands work right away. A folder whose sections are all empty has nothing to focus.

## Preview and playback

Clips play in the inspector, not in a separate window, so the project stays in view.

| Key | Action |
| --- | --- |
| Space, or a click on the picture | Play or pause. A clip that has ended restarts. |
| A click on an audio file's waveform | Plays from that point. Dragging listens for the place first, and playback starts on release. |
| `L` | Play forward. Each press doubles the speed, up to 8×. |
| `J` | Play backward, with the same doubling |
| `K` | Pause |
| Hold `K`, tap `L` or `J` | Step one frame forward or back |
| `F` or `P`, or the full-screen button | Full screen for videos and photos. `F`, `P`, or `Esc` exits. |
| `G`, or the LUT button | Show log footage with its LUT, or as shot. Also **View > Preview with LUT** (`⇧⌘L`). |

- The keys work with focus in the browser, the card list, or the inspector. They type normally while a name is being edited, and `J`, `K`, and `L` stay available for type-select when the selection can't be played.
- Audio files show a waveform in place of the picture, read in the background when selected, stopped on moving on, and kept in memory. Any format the system can decode works, and a file it can't read shows its icon.
- A clip opens only when it first plays, so browsing doesn't read whole files. If a clip is playing when the selection moves to another one, the next one plays too, at normal speed.
- Playback pauses when the inspector is hidden or the window goes to the background. Pressing Space with the inspector hidden shows it.
- The preview follows the file's shape, so vertical footage and photos can use most of the panel's height.
- Backward playback at 1× and 2× shows every frame the display can, decoded at up to 1920 pixels on the long side and silent. At 4× and 8× it uses `AVPlayer`, which is already smooth there. Pausing returns to the same frame at full resolution.
- Full screen opens and closes with no animation, covers the menu bar and Dock on that screen, and stays in the current Space. With more than one display, its controls offer the others. The choice is remembered, and falls back to the window's display when that one isn't connected. Playback keys keep working, Up and Down move through the list behind it, and controls hide after a moment without mouse movement, unless the pointer is on them or the clip has trim marks. Moving to something that can't be shown closes it.
- **Preview LUTs:** Settings holds one `.cube` file each for S-Log3, Apple Log, and Apple Log 2, and the choice to use them. A LUT only goes on a clip that records that curve: Apple Log and Apple Log 2 are in the video track's own tag, which is the only place they differ, Sony MP4s write theirs in the metadata at the end of the file, and Blackmagic Camera's attribute is the fallback, so finished videos, Rec. 709 footage, and files with no record stay as they are. The transport bar's button shows only on those clips and lights up while its LUT is showing. Turning it on with no LUT for the selected clip's curve asks for a file, starting in Resolve's `LUT/Sony` folder for S-Log3.
- LUTs change previews only, in the player, its poster, the frame grid, full screen, and backward playback. Nothing is written to a file, and no export uses them, except a frame saved as a picture while the LUT is showing. List and grid thumbnails, project thumbnails, and clip thumbnails in the import panel still show the source as shot.
- The LUT sees the file's raw values with color management off, as in Resolve, using the range and matrix the file declares, and a Rec. 709 matrix when it declares none. Output is tagged Rec. 709. macOS shows a video layer tagged that way darker than a picture with the same tag, so frames for the player and backward playback are adjusted to match the poster and frame grid, which Raycal confirmed match Resolve. LUTs up to 64 points are used as they are, and larger ones or ones with a shaper or custom domain are sampled to 64.
- Below a landscape video's details, a grid of evenly spaced frames fills the remaining height, showing only whole rows. Clicking a frame jumps there, and the frame nearest the playhead is outlined.

## 5. File operations

| Action | Behavior |
| --- | --- |
| Open / Open With | Default app, or chosen app |
| Space | Plays or pauses the selection in the inspector. See "Preview and playback". |
| Drag out of the app | Real file URLs, usable by DaVinci Resolve and Finder. Copy only, so dragging out can't move files, and Finder makes a copy rather than an alias. |
| Drag within the app, or in from Finder | Drop on a folder row to go inside it, anywhere else in a column to go into that column's folder, or on a section header, which is the way into a collapsed or empty section. Moves on the same volume and copies across volumes. Option forces a copy, and Command forces a move. Goes through the same verified copy, queue, naming, and undo as paste. A card's files are only copied, and nothing can be dropped on a card. Resting on a folder opens it in the next column, and resting on a collapsed section's header opens the section and keeps it open, using the system's spring-loading setting and delay. |
| Create a Traditional Chinese version | On `.srt` files, in the context menu. Writes a copy beside the source with the system's Simplified to Traditional conversion, changing only the text. `name sc.srt` becomes `name tc.srt`, `name sc1.srt` becomes `name tc1.srt`, and any other name gains ` tc`. A taken name gets a number, and nothing is replaced. Undo sends the copy to the Trash. Not offered on files already marked `tc` or on a card, and files that aren't UTF-8 or UTF-16 are refused. |
| Trim a video | For MP4 and QuickTime files off a card. `I` and `O` mark the in and out points at the current frame, shown on the scrubber in the inspector and full screen, and an unset mark means the clip's start or end. A mark that passes the other clears it, and `X` clears both. Marks are kept per file until the window closes. **Save** (`⌘S`) replaces the file with the marked part and puts the original in the Trash, keeping its Finder tags. **Save Copy** (`⇧⌘S`) writes `name trimmed.ext` beside it. Both run in the background with progress and Cancel, never re-encode, start on the exact marked frame through an edit list, and can be undone. |
| Rotate a video | `⌘L`, or the button under the player, turns it a quarter turn counterclockwise, at once and with no save. Only the video tracks' display matrices in the file's header change, so the picture and sound stay byte for byte, the file's size stays the same, and `⌘Z` turns it back. |
| Save a frame as a picture | The camera button under the player, **Tools > Save Frame as Picture**, or `⌥⌘S`, also in full screen, saves the frame on screen at the video's full size, upright, as a HEIC at 85% quality, the same as Convert Image in Finder. It goes into the project's `picture` section (`5 picture` or `5picture`) when the video is in a project that has one, and otherwise beside the video. It's named after the clip and the timecode the player shows, like `C0012 01-23-12.heic`, with colons left out, and a taken name gets a number. When the preview shows the clip through a LUT, the picture has it too, at the poster's brightness; otherwise it's the frame as shot. A screenshot sound confirms it, and `⌘Z` sends the picture to the Trash. Not for clips on a card. |
| Rotate and crop an image | For JPEG, PNG, HEIC, and single-image TIFF files off a card, from the bar under the preview or the Tools menu: `⌘L` rotates counterclockwise, and `⌘K` starts a crop. While cropping, drag a grip to resize, inside to move, or outside to draw a new selection, then `Return` applies and `Esc` cancels. Edits stay in memory until saved, and selecting something else discards them. **Save** (`⌘S`) puts the new version in the file's place and the original in the Trash, keeping its Finder tags. **Save Copy** (`⇧⌘S`) writes `name edited.ext` beside it. Both can be undone. JPEG and HEIC are re-encoded at 95% quality. RAW, PSD, and PDF can't be edited. |
| Rename | Inline, with `Return`. A taken name is refused, never replaced. |
| Rename a project | **Rename…** in the sidebar's context menu edits the project's date and name, which make up its `YYYYMMDD_name` folder name. **Today** fills in the current date, and clearing the date leaves it undated. Open windows and favorites follow, and `⌘Z` undoes it. Refused while importing into that project. |
| New folder | `⇧⌘N` creates it inside the selected folder, or in the current column if none is selected. The column's context menu creates it in that column, and a section header's context menu in that section. The name starts in edit mode, except from a collapsed or empty section's header. Every list ends in blank space, so a full one still has somewhere to right-click. |
| Copy | `⌘C` puts the selected files on the clipboard, so they can also be pasted in Finder. Available on a camera card. |
| Paste | `⌘V` copies clipboard files, from ReelDock or Finder, inside the selected folder or into the current column. Pasting a folder that's still selected copies it beside itself. A section header's context menu pastes into that section, including an empty one. Every file is verified as in "Copy pipeline", and Finder tags, permissions, and dates carry over. |
| Move Here | `⌥⌘V` moves clipboard files to the same place. Within a volume it's a rename. Across volumes the files are copied and verified, and then the originals go to the Trash. If that fails, both are kept and an alert says so. |
| Taken names | Nothing is replaced. A paste becomes `clip copy.mp4`, then `clip copy 2.mp4`. A move becomes `clip 2.mp4`. The activity popover shows the name used. |
| Progress | Pastes and moves run in the background one at a time, in the same toolbar popover as imports, with pause and cancel. A failure shows an alert, and quitting asks first. Cancelling or a failure leaves no partial item. |
| Busy folders | A folder can't be renamed, moved, or trashed while files are being imported or copied into it, or copied or moved out of it. An alert says why. Other files beside it are unaffected. |
| Archive a project | **Archive to External Drive…** in the sidebar's context menu moves the project into the folder chosen as **Project Archive** in Settings, which must be on another drive. It asks first, showing the project's size and the drive's free space. It uses the same queue as a move: every file is copied and verified, the project appears on the drive once all of it is there, and the original then goes to the Trash, so the space comes back when the Trash is emptied. A taken name gets a number. Windows showing the project go back to the project list, favorites follow it, and `⌘Z` puts it back and sends the copy to that drive's Trash. Nothing can be imported or pasted into a project while it moves. Clips in archived projects count as imported while the drive is connected, and show as "Imported, now missing" when it isn't. |
| Move a project to the Trash | **Move to Trash…** in the sidebar's context menu asks first. Windows showing it go back to the project list and it leaves Favorites. `⌘Z` puts it back and restores both. |
| Delete | `⌘⌫` moves to Trash, with no permanent delete, and plays Finder's Trash sound, which follows the system's setting for user interface sound effects. The next file is then selected. |
| Undo | `⌘Z` undoes a new folder, a rename, a move to Trash, a paste, or a move. Undoing a paste sends the copies to the Trash. Undoing a move across volumes puts the originals back and sends the copies to the Trash, and can't be redone. Putting a file back never replaces one created since. |
| Camera cards | All of the above except copying are unavailable on a camera card, in any folder view |
| Reveal in Finder | `⌘F` shows the selection in Finder, or the open folder if nothing is selected. Available on every item. |

Changes made outside the app appear automatically through FSEvents.

## 6. Finder tags

Tags are the real Finder tags, not a private copy. Tested on macOS 27.2:

- `NSURL.setResourceValue(_:forKey: .tagNamesKey)` writes tags, and a tag that already exists keeps its color (`Green` stayed 2 and `BGM` stayed 5).
- A new tag name written this way has no color.
- Colors are readable from the `com.apple.metadata:_kMDItemUserTags` attribute, stored as `name\ncolorIndex`. This format is not documented API, so a parsing failure must fall back to showing the tag without a color.

Behavior:

- Tag dots appear on rows, section headers, favorites, and project-list entries. A tag with no color shows as a hollow dot.
- In the project lists, dots sit right after the name, because the thumbnail holds the front of the row. On favorites they sit in front of the name.
- Menus use Finder's row of seven color dots. A dot is checked when every selected item has a tag of that color, and unchecking it removes every tag of that color. Tags with other names, and New Tag, are under More Tags, which lists the tags Spotlight finds on files and those Finder's preferences name. A tag known only from those preferences shows without its color, and a tag found in neither isn't listed.
- Tags can be applied to multi-selections from the inspector or the context menu, and undone. A shortcut is not built yet.
- Suggestions come from the seven standard color tags plus tags seen on files. No public API listing Finder's full tag catalog was found.
- Setting a color on a brand-new tag is out of scope for v1. Users can create the color in Finder.

Existing tags already used this way: `Green`, `Orange`, and `Blue` on project folders, and `BGM` on audio files.

## 7. Card import

### Detection

- React to volume mount and unmount notifications.
- Play the system's Submarine sound when a card is inserted, but not for a card already in when the app launches.
- A volume is a Sony card if `PRIVATE/M4ROOT/CLIP` exists on it. Do not filter on "external": the built-in SD slot reports `removable=true` and `internal=true`.
- Device handling lives behind an adapter, so other cameras can be added without changing the main flow. v1 ships only the Sony adapter.

### Reading clips

The adapter reads metadata from the card, so listing is immediate and does not open any video:

| Field | Source |
| --- | --- |
| Clip list, codec, fps, duration in frames, UMID | `M4ROOT/MEDIAPRO.XML` |
| Camera model | `MEDIAPRO.XML` (`systemKind`), for example `ILME-FX3A` |
| Thumbnail | `M4ROOT/THMBNL/<name>T01.JPG` |
| Shooting time, lens, gamma | `CLIP/<name>M01.XML` |
| Size | File system |

- If `MEDIAPRO.XML` is missing or invalid, fall back to listing `*.MP4` in `CLIP` and show what can still be read.
- Ignore AppleDouble `._*` files, which can appear on exFAT.
- Use the shooting date as recorded in the XML, without converting it to the Mac's time zone.

### Import panel

Clicking the card button in the toolbar, or a card in the sidebar, opens a non-blocking panel beside the project: the project on the left, the card on the right, half of the content width by default. The divider can be dragged, and the width is remembered. The button shows an open state, and clicking it again closes the panel. Opening another project keeps the panel open, so clips can go there next.

```
Untitled · FX3 · 2 clips · 135 MB                 [⏏ Eject]
──────────────────────────────────────────────────────────
☑ Nov 3, 13:14 · 2 clips · 135 MB
  ☑ 🖼 20261103_RAYCAL2263.MP4                    67.7 MB
       13:14 · 3.5 s · 3840×2160 · 59.94p · S-Log3
       New
☐ Nov 2, 16:02 · 37 clips · 31 GB
  ☐ 🖼 20261102_RAYCAL2251.MP4                    67.7 MB
       16:02 · 8.0 s · 3840×2160 · 59.94p · S-Log3
       ✓ In 20261028_example
──────────────────────────────────────────────────────────
[Select New] [Deselect All]              ☐ Hide Imported
2 selected · 135 MB · 458 GB free
Into [3 video ▾]
          [Import to Archive]  [Import to 20261103_b ▾]
```

- Clips are grouped by day, then split when the gap between clips exceeds 60 minutes. A group's checkbox selects the whole group.
- Groups and the clips within them run oldest to newest. Clips with no date come last.
- Space plays a clip in the inspector. Previews show the source as shot, so S-Log3 looks flat.
- Up and Down move from clip to clip in the order listed, passing over each day's header, and Shift extends the highlight. Return checks the highlighted clips, or unchecks them if they're all checked, and leaves clips being copied alone.
- The panel opens by itself in the front window when a card is inserted or already present at launch, and closes when the last card leaves. The card button closes it, as does `Esc`. With no card, the button is disabled.
- Every new clip starts selected, so importing a whole card is one click. A group's checkbox and "Select New" never pick clips that are already imported.
- The panel stays open after an import, and the remaining new clips become the selection, so they can go to another project or the archive with one more click.
- The import button's menu can target any open project, favorite, or chosen folder.

### Clip status

| Status | Meaning | Default selection |
| --- | --- | --- |
| New | No match | Selected by "Select all" |
| In this project | Match inside the current target | Not selected |
| In `<place>` | Match elsewhere, and clicking reveals it | Not selected |
| Imported, now missing | Ledger entry, but the file is gone | Not selected, can be re-imported |

Matching uses two sources:

1. **The import ledger**, keyed by UMID, then by file name and size. It still recognizes clips that were later moved or renamed.
2. **A scan of existing folders**, keyed by file name **and** size. This covers clips copied before the app existed. It scans video sections under the project root and `media/*/video`, skipping `_proxy` and hidden folders.

File name alone is not enough. Real projects hold files with the same name and different contents, for example one 42 MB and the other 2.95 GB. Same name with a different size counts as not imported, and the import resolves the collision as described below.

Already-imported clips can still be selected and imported again deliberately.

### Destinations

**Project:** the section matching `video` (case-insensitive, with or without a number), at its top level by default. The panel can choose a subfolder, because some projects use `3 video/FX3`. If no video section exists, ask.

**Personal archive:** `<media root>/YYYYMM/video/<device folder>`.

- The month comes from each clip's shooting date, so one import can span several months.
- If the month folder is missing, create it by copying `<media root>/template`.
- `ILME-FX3A` maps to the `FX3` device folder. An unknown camera prompts for a folder.

### Copy pipeline

For each clip, one at a time per card:

1. Check free space for the whole batch before starting.
2. Copy to a hidden `.reeldock-<name>-<id>.part` in the destination, using large unbuffered reads, while hashing the source with SHA-256.
3. Read the written file back without the cache, and compare its hash.
4. Restore the original creation and modification dates.
5. Rename to the final name. If the name is taken, use `<name>_1.MP4`. Never overwrite.
6. Append the result to the ledger.

Clips are copied one at a time because parallel reads from one card add seeking without adding throughput.

**Background work:** copying continues while using any window. A toolbar item shows progress, speed, and time remaining, with pause and cancel.

**When finished:** play the system's Hero sound once everything queued is done, or Basso if any clip failed. A cancelled batch stays quiet. Show a summary with an **Eject** button. Never eject automatically, and refuse to eject while a copy from that card is running.

**Ejecting:** the app stays usable while a card ejects. The button and the sidebar row show a spinner, and importing from that card is unavailable. A sound plays once the card is safe to remove. If the card stays busy, an alert explains why and no sound plays.

**Failures:**

| Failure | Behavior |
| --- | --- |
| Card removed | Remove the `.part` file, mark that clip and the rest failed, and offer to retry after reinserting |
| Disk full or write error | Remove the `.part` file and stop the queue |
| Hash mismatch | Remove the `.part` file, retry once, then report the clip as failed |
| App quit or crash | Remove leftover `.part` files on next launch |

### What "faster" means

The transfer rate is limited by the card and reader, so ReelDock cannot exceed them. Time is saved in the steps around the copy: no navigating the card, no filtering XML, no checking for duplicates by hand, and no waiting while it copies. Verification adds a flush to disk and a read of each file from the destination SSD.

Measured on a freshly mounted 1.2 GB simulated card on the internal SSD: `cp` took about 1.2 s and ReelDock about 2.1 s, so verification costs about 0.7 s per GB. `cp` doesn't wait for its writes to reach the disk, so this slightly overstates the difference. A comparison on a real card with multi-GB clips is still to be done.

### Clips in Downloads

Clips shot with the Blackmagic Camera app usually arrive by AirDrop in `~/Downloads`, so that folder works like a card:

- A clip is recognized by the `com.blackmagicdesign.fileinfo` attribute the app writes, which survives AirDrop. All 420 such clips in real projects and archives have it. Other videos in Downloads are never listed, and subfolders aren't read.
- The folder appears under **Import** in the sidebar with its count of new clips, once it holds at least one clip, and the import panel works the same: groups, thumbnails from the app's own attribute, preview, status, and destinations.
- The panel opens when a new clip arrives while the app is running. Clips already there at launch don't open it, since they may never be imported.
- The shooting date, camera, lens, format, and duration come from the attribute, and the curve from the clip's track tag. **Import to Archive** sends each clip to the folder its own camera names, like `media/202610/video/iPhone 18 Pro`, so one import can span several phones.
- A copy keeps the app's attributes, so its details and LUT still work later, but not AirDrop's quarantine flag.
- Clips stay in Downloads after an import. In place of Eject, **Move Imported to Trash** asks first and sends the clips that have a copy on disk, checked at that moment, to the Trash, and `⌘Z` puts them back. A clip that's only on record as imported stays.
- One clip disappearing during an import fails that clip alone, and the rest carry on.

## 8. New project

- **New Project…** is in the File menu (`⌥⌘N`), beside the sidebar's filter field, and on the project list page. It asks for a date and a name, with today's date as an editable default.
- Copies `<root>/00000000_template` to `<root>/YYYYMMDD_<name>`. Clearing the date leaves it undated. The copy's `.DS_Store` and `.drp` files are left out, and its dates are set to now.
- If there is no template folder, the dialog says so and the project starts empty.
- The copy is built under a hidden name and renamed into place once complete, so a failed copy leaves nothing behind and nothing is overwritten.
- Opens the new project in the window it was made from. A card panel open there stays open.
- If the name is taken or the date isn't valid, stay in the dialog and report it.
- Not undoable, since footage may be imported straight away and `⌘Z` shouldn't move that to Trash. Rename fixes a typo.

## 9. Stored data

Everything is in `~/Library/Application Support/ReelDock/`:

| File | Contents |
| --- | --- |
| `settings.json` | Root folder, media root, favorites, section heights, last windows |
| `import-ledger.jsonl` | One line per imported clip: UMID, name, size, hash, destination, time |

The ledger is append-only plain text, so it can be inspected and backed up easily. Nothing is written into project folders or onto cards.

## 10. Settings

**Settings…** (`⌘,`) shows the projects folder, personal archive, and project archive, each with **Choose…**, and both archives with **Clear**. It has the preview LUT choices, **Show hidden files**, and **Reset** for the section layout, which returns heights and collapsed sections to their defaults in open windows too, and leaves each section's sort and grid choice alone.

## 11. System access

- macOS will ask for access to the Desktop folder and to removable volumes, because projects live under `~/Desktop/video`, and to the Downloads folder, for clips that arrive there.
- Builds need a stable code signature, or macOS asks again after each rebuild. A valid signing identity already exists on this Mac.

## 12. Updates

- Sparkle checks for updates once a day, and **Check for Updates…** in the app menu checks right away. Nothing installs without asking.
- Releases are Developer ID signed and notarized DMGs on GitHub. `appcast.xml` on `main` lists them, and both are checked against an EdDSA key.
- Debug builds never start the updater.
