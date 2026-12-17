# ReelText

Editable titles for Adobe Premiere Pro 2027 on Windows and macOS. Version 2.0 adds **Custom titles**: you type your own words, see a live preview, and ReelText builds a native, editable title with one text layer per line. The 144 ready-made templates are still there.

## Install

1. Install Montserrat, Poppins, Anton and Playfair Display from [Google Fonts](https://fonts.google.com/).
2. Close Premiere Pro and download from [Releases](https://github.com/sakthiieditor-netizen/reeltext/releases):
   - **Windows:** `ReelText_Setup_2.0.0.exe`. Run it.
   - **macOS:** `ReelText_Mac_2.0.0.zip`. Unzip it, then right-click **Install ReelText.command** and choose **Open**.
3. Reopen Premiere Pro. Choose **Window → Extensions → ReelText**.

Setup is unsigned, so Windows or macOS may ask before it runs. It replaces a regular ReelText install, leaves a linked development copy alone, and enables unsigned CEP extensions for the current user (PlayerDebugMode for CSXS 9–12).

## Custom title

1. Type your words, then pick a layout, look and motion. The preview updates as you type.
2. Choose **Add at playhead**. The title is a nested sequence with one editable graphic per line.
3. To change it later, select it on the timeline and choose **Edit selected**. Change anything, then choose **Update title**. It stays in the same spot, and the old version is kept in the *ReelText titles* bin.

- **Motion:** reveal by line, word or letter; 12 entrances; exits; speed; direction; line order and delay.
- **Colours:** custom gradients, presets, favourites and brand colours.
- **Backgrounds:** Darken, Blur + darken (select the footage first), Clean white, and Behind subject (select a cut-out on V3 or higher).
- **Tamil:** Tamil titles are supported. Windows uses Latha and macOS uses Tamil Sangam MN.

## Template

Switch to **Template** to use the 144 ready-made .mogrt titles (12 patterns × 12 looks). Drag the preview onto the timeline, or choose **Add at playhead** to add it with motion. Use the Type tool (T) to edit the words. **Animate selected** adds ReelText motion to any text graphic.

## Updates

When it opens, the panel checks version.json on GitHub. If a newer version exists, choose **Update → Download** to open the installer for your system in your browser. Editing works offline.
