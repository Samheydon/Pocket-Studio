# Pocket Studio 7.4

A phone-friendly lyric video editor in one file. Audio and video are processed on your device and are not uploaded.

## Update your site
The app is now a small set of files that all live together in the repository:
`index.html`, `sw.js`, `manifest.webmanifest`, `icon-180.png`, `icon-192.png`, `icon-512.png`.
1. Open your `pocket-studio` repository.
2. **Add file > Upload files**, choose all of the files above together (same names, so they replace the old ones), then **Commit changes**.
3. Wait a few minutes, then reload `https://YOUR-USERNAME.github.io/pocket-studio/`.
Later updates usually only need the new `index.html`.

## Put it on your Home Screen (iPhone)
1. Open the page in **Safari** (not inside another app).
2. Tap the **Share** button, then **Add to Home Screen**, then **Add**.
3. Open Pocket Studio from the new icon. It runs full screen, opens even without signal, and the phone is much less likely to clear your saved clips and songs.
Your projects live in the browser's storage. The Home Screen app and the Safari page can have separate storage, so open it from the icon from then on, and add your clips there again if they are missing.

## Projects
The home screen is a grid of your projects. **New project** asks:
- **Auto** (always with a song): Song → Lyrics → Beats → Clips → Edit
- **Classic cut**, then **Add song?** Yes: Song → Lyrics → Clips → Edit. No: Clips → Edit

Projects, including their clips, are saved on the phone automatically.

## Auto
- **Beats**: choose how many beats each cut lasts and check it on the colour cards. Line up with the waveform (the coloured strip matches the cards).
- **Clips**: every 10 s of a clip becomes its own piece. Each cut is taken from the 2–8 s window of a piece. A cut longer than 6 s is centred on that window. A leftover tail under 3 s is skipped. When pieces run out they are reused, from a different moment where the window allows.
- **Edit**: tap a cut, then Swap ◀ ▶ or **Swap with…**. Cut times and style markers stay where they are.

## Classic cut
Clips are laid end to end. Scrub so the pink playhead is where you want it, then **Split**, **Start here** or **End here**. Tap a clip to **Delete**, **Duplicate** or **Move** it. **Undo** and **Redo** cover edits and styles, until you leave the project or add or remove clips. With a song, the video ends with your last clip or the song, whichever comes first. **Clip sound** sets the volume of your videos (on by default without a song).

## Lyric styles
- Pick a starting style when the editor opens.
- **Change lyric style from here** adds a ◆ marker. The style lasts until the next marker; to switch back, add another marker later.
- Tap a ◆ label on the timeline to change, move or delete it.
- The **Style** tab changes the section under the playhead. Type and effect settings are kept per style within a project.
- Groups: Quiet, Bold, Mosaic, Video fill, Throwback. Effects can be stacked. The shaped word art styles bend the whole lyric as one block; Text and Accent set their gradient ends.

## Word sync
Tap the big button the moment you start singing each word. For a long note, keep holding and let go when the word ends.

## Sound
In the editor, **Mute song** and **Mute clips** apply to playback and export. Lyric and beat steps always play the song. **Clip volume** sets how loud your videos are.

## Export
- Sizes: 540p, 720p, 1080p and **4K**. 4K is limited to 30 fps and only works with the exact frame rate method. The line above the Export button estimates the file size and, once you have exported before, how long it will take.
- Big files (over 300 MB) are copied to the phone's own storage before saving. Use **Share / Save to Photos**. Very large files can still fail to save on an iPhone, so try 1080p or "Smaller file" if that happens.
- **Exact frame rate** (default) builds one frame at a time, so every frame is exactly 1/25 or 1/30 s apart. It can take longer than the video. It needs a recent browser (iPhone: iOS 26 or later).
- If the page reloads while exporting or saving, the red box on the Export tab says which step it was on (codes E51 to E54). **Copy report** sends it to whoever is helping you.
- **Live recording** is the older method. The frame rate may vary.
- If exact mode can't run, the app says why and records live. The line under the finished video shows which method was used.
- Keep the page open and the screen on.

## Coming from 3.1
Saved songs appear in the Song step with their lyrics and beat timing. Style tweaks and hand-moved cuts start fresh in each new project.

## Fonts
Loaded from Google Fonts and Fontshare; their own licences apply. **Add your font** uses a font file you are licensed to use.

## Limits
- The first visit needs internet. After that the app, fonts and person finder are saved on the phone and open offline. The speech model for lyric detection downloads separately.
- Lyric detection and auto-timing on sung vocals are imperfect.
- Stored clips use phone space; deleting a project frees it. The browser can clear stored data, so keep your original videos and use **Save song file** for lyrics and timing.
- Classic cut without music is limited to 30 minutes.
- Exports are .mov (uncompressed sound) or .mp4 (AAC sound), depending on the Sound setting.
- "Behind person" and "Wrap around person" detect people only.
- Several effects together (Melt, 3D depth, Outline especially) can make older phones drop frames.
