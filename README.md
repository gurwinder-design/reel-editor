# Reel Editor

A browser-based reel editor built with Claude for my Udaipur trip reel. Drop in a voiceover, music and raw photos and videos, and it exports a finished 9:16 video. You don't need editing software.

## What it does

- **One scene per line** of the shayari, each with a ready-made frame and windows for photos or videos
- **Transitions and effects built in:** scene transitions, slow zoom in and zoom out, and film grain
- **Voiceover and music sync**, with tap-to-sync timing for each line
- **Clip tools:** trim a video to the exact moment, resize, and drag to reposition
- **HD export:** renders frame by frame to a 1080 × 1920 MP4 at 30 fps, with the voice and music mixed in

## How to use it

1. Open the editor in Chrome or Edge. Export uses WebCodecs, so it needs a Chromium browser.
   - From GitHub Pages, if enabled: open the site URL.
   - Locally: run `python3 -m http.server` in this folder and open `http://localhost:8000`.
2. Add your voiceover and, optionally, background music.
3. Add your photos and videos. They fill the scene windows in order, and you can tap any window to swap its clip.
4. Press **Make HD video** and save the MP4.

## How it was made

I wrote the story and refined it into a shayari with ChatGPT. I made the voiceover in my cloned voice and the music with ElevenLabs, and collected references on Pinterest. Claude built this editor, and I refined it one prompt at a time: zooms, trimming, resizing, export quality and text readability.

## Credits

- MP4 muxing by [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) (MIT)
- Fonts from Google Fonts
