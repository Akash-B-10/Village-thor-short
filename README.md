# Village Thor short (YouTube Shorts, 1080x1920, 30 fps)

Files: `film.js` (your scene, only change: it now also imports `LINES` so shots cut exactly on your narration),
`script.json` (22 narration lines in the order film.js expects), `voiceover.mp3`, `align_fallback.py`
(makes data.js + mix.wav, needs only ffmpeg and numpy), `film-render.js`, `film.html`, `package.json`.

## GitHub (works from a phone browser)
1. Create a new repo and put all these files in it, keeping `.github/workflows/render.yml` at that path
   (on a phone: Add file -> Create new file, type `.github/workflows/render.yml` as the name and paste the content).
2. Actions tab -> Render Short -> Run workflow. Pick `board` first (a few minutes: one picture per shot), then `full`.
3. When it finishes, open the run and download the `final-short` artifact (a zip with final.mp4).
   A full render takes roughly 1-3 hours on the free runner. If it times out, run it again: finished parts are cached.

## Windows PC
Install Node.js LTS and ffmpeg (`winget install Gyan.FFmpeg`), `pip install numpy`, then:
    npm install
    npx playwright install chromium
    python align_fallback.py voiceover.mp3 script.json
    node film-render.js board        (check board/sheet.jpg)
    node film-render.js all          (-> final.mp4; set WORKERS=3 for more speed)
