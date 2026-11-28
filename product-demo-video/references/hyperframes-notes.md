# HyperFrames technical notes

Lessons from past runs of the product-demo-video skill (first from the Attest experiment, then a set of narrated admin how-to videos on HyperFrames 0.9.104). They are not universal rules.

How to use this file:
- Read it before building. Apply only the notes that match the current project.
- Do not test a note just to confirm it. Verify a version specific workaround when you actually need it (you hit the problem, or the composition uses the thing the note is about), against the installed HyperFrames docs or behaviour.
- When a note turns out to be outdated or wrong, update or delete it here instead of working around it in the skill.
- When you do verify a note, replace "version unknown" in its Last confirmed line with the real HyperFrames version.

Every note has the same fields: Applies, Workaround, Last confirmed.

## Setup

**Scaffold a new composition**
- Applies: a project with no HyperFrames composition yet (the skills install command is in the main skill).
- Workaround: `npx hyperframes init <dir>`.
- Last confirmed: Attest experiment, HyperFrames version unknown.

**Rendering without sudo**
- Applies: `npx hyperframes doctor` reports FFmpeg, FFprobe, Chrome or the archive extractor missing, and you cannot install system packages.
- Workaround: put static binaries on `PATH` (the npm packages `ffmpeg-static` and `ffprobe-static`, linked into a private `bin` folder), and point `PRODUCER_HEADLESS_SHELL_PATH` at an existing Chrome headless shell, for example Playwright's `~/.cache/ms-playwright/chromium_headless_shell-*/chrome-headless-shell-linux64/chrome-headless-shell`. A small wrapper script that sets these and runs the pinned `npx hyperframes@<version>` keeps every command consistent.
- Last confirmed: HyperFrames 0.9.104.

**Cache directory refused**
- Applies: HyperFrames stops with "can be changed by another user account, so HyperFrames will not install or run code from it" because `$HOME` or `~/.cache` is group-writable.
- Workaround: set `HYPERFRAMES_CACHE_DIR` to a private directory (mode 700) whose parents are also private. Do not change the permissions of the home directory to get around it.
- Last confirmed: HyperFrames 0.9.104.

**Local voice (Kokoro)**
- Applies: a narrated video with no HeyGen sign-in. `hyperframes tts` uses Kokoro-82M and needs Python packages `kokoro-onnx` and `soundfile`.
- Workaround: create a virtual environment (for example with `uv venv`) and install them there. Expose it as `python3` with a wrapper script that execs the venv's python; a plain symlink to the venv binary loses the venv. Then `hyperframes tts --text-file <file> -v af_heart -s 0.95 -o beat.wav`, one clip per beat, and measure each clip with ffprobe to time the beat.
- Last confirmed: HyperFrames 0.9.104.

**init has no JSON output**
- Applies: scripting `hyperframes init`.
- Workaround: run it without `--json`; it fails with `json_unsupported` otherwise.
- Last confirmed: HyperFrames 0.9.104.

**Telemetry and usage notes**
- Applies: a client project where nothing should leave the machine.
- Workaround: set `DO_NOT_TRACK=1` and skip the usage-note step the HyperFrames skill suggests unless the person agrees.
- Last confirmed: HyperFrames 0.9.104.

## Timeline

**Retuning the overall pace**
- Applies: the pace needs to change after the timeline is written. `tl.duration()` does not stretch a HyperFrames timeline.
- Workaround: author the timeline once, nest it in a master (`tl.paused(false); tl.timeScale(1 / K); master.add(tl, 0)`, register the master) and change K. This is a workaround that worked in the Attest experiment, not necessarily the method HyperFrames prefers. Check the installed HyperFrames docs for a built in way to scale or retime a composition first, and use that if it exists.
- Last confirmed: Attest experiment, HyperFrames version unknown.

**Initial states**
- Applies: compositions built on a GSAP timeline in HyperFrames.
- Workaround: set initial states with `gsap.set` outside the timeline, not `tl.set` at 0.
- Last confirmed: Attest experiment, HyperFrames version unknown.

**Loops**
- Applies: hero loops and any video whose last frame must meet the first. The requirement is in the skill's motion check; this is one way to meet it.
- Workaround: make every state a reversible tween (overlay opacity, typing from a progress counter) and reset the state while the camera is off it, so the last frame equals the first.
- Last confirmed: Attest experiment, HyperFrames version unknown.

**Repeated fromTo on one element**
- Applies: a click ripple, focus outline or similar element animated with `tl.fromTo` many times; `check` warns `gsap_repeated_fromto_without_baseline`.
- Workaround: add `immediateRender: false` to those fromTo tweens and set the resting state once with `gsap.set` before the timeline.
- Last confirmed: HyperFrames 0.9.104.

**Changing text mid-timeline**
- Applies: a label that must read differently later (for example whose login is on screen).
- Workaround: do not set `textContent` from the timeline. Write one element per value in the HTML and cross-fade them.
- Last confirmed: HyperFrames 0.9.104.

**Panning a tall screenshot**
- Applies: showing a page scroll with a full-page screenshot.
- Workaround: make the timed clip a wrapper `div` with `overflow: hidden` and tween the `img` inside it, so the clip element itself only carries timing.
- Last confirmed: HyperFrames 0.9.104.

## Lint and static checks

**Template literals in selectors**
- Applies: the composition builds `querySelector` strings with template literals and the HyperFrames static guard rejects them.
- Workaround: build the selector string by concatenation instead. If the guard accepts template literals in the installed version, delete this note.
- Last confirmed: Attest experiment, HyperFrames version unknown.

**Layout and contrast warnings inside a captured UI**
- Applies: layout or contrast checks flag elements inside a captured product UI, which is common with small text.
- Workaround: for each flagged element, review whether it is visible and meant to be readable in the final composition. Fix the ones that affect the viewer: a label the cursor touches, text in a lifted out element, anything the Readable rule in the main skill covers. If the warning concerns an element that is intentionally backgrounded, softened or never read, accept it and document the reason in the hand over. Do not accept warnings in bulk on the grounds that the camera zooms in later.
- Last confirmed: Attest experiment, HyperFrames version unknown.

**Design lint hooks (for example Impeccable)**
- Applies: such hooks are installed in the project.
- Workaround: fix the real tells they flag (a coloured side bar, a cream backdrop used as a default). Keep deliberate looks that suit the product or the destination (a radial glow, a tinted shadow, the product's own font, status outlines hugging text, focus rings) and record a narrow `ignore-value` with the reason. Say so in the hand over.
- Last confirmed: Attest experiment, HyperFrames version unknown.

**Narrated holds flagged as dead stretches**
- Applies: `check` craft warnings `dead_stretch` (nothing changes for 3 s or more) while the voice explains a screen.
- Workaround: draw a focus outline in when the camera lands so the explanation has a visible subject; accept the remaining warnings where the hold is the voice's and say so in the hand over.
- Last confirmed: HyperFrames 0.9.104.

**Generated compositions flagged as large**
- Applies: a composition written by a script with dozens of image clips; `check` warns `composition_file_too_large` and `timeline_track_too_dense`.
- Workaround: acceptable for generated films that are edited through their generator, not by hand. Split into scenes only if people will edit it in Studio.
- Last confirmed: HyperFrames 0.9.104.

**Voice level**
- Applies: Kokoro clips land quiet in the mix (about -19 LUFS integrated on a two-minute film).
- Workaround: raise `data-volume` on the voice clips (1.35 gave about -16.5 LUFS with peaks at -1 dBTP) and measure the render with ffmpeg's `ebur128` filter.
- Last confirmed: HyperFrames 0.9.104.

**Render speed**
- Applies: planning renders on an ordinary dev box.
- Workaround: a two-minute 1080p30 film rendered in about two minutes at `-q draft` and a few minutes at `-q delivery`; run several in the background and check each file's duration with ffprobe after.
- Last confirmed: HyperFrames 0.9.104.

## Markup and assets

**Whitespace in preformatted blocks**
- Applies: captured or authored markup using `white-space: pre`.
- Workaround: put no whitespace between the line `<div>`s, or the lines double space.
- Last confirmed: Attest experiment, HyperFrames version unknown.

**Brand fonts**
- Applies: the renderer cannot see the fonts the app loads on its own, and only bundled families resolve by name. If the fonts already resolve, skip this.
- Workaround: copy the font files into `assets/fonts` and declare `@font-face`, but only after checking the font's licence and whether it permits this use (embedding in a video, copying out of a package, a client's brand font or a paid family). If the licence does not clearly allow it, or you cannot tell, do not copy the files: ask the user, use a licensed or open fallback, or have the user supply files they are allowed to use. Keep copied files in the project and do not publish them with the video.
- Last confirmed: Attest experiment, HyperFrames version unknown.

**Stacked state layers**
- Applies: several captured states sit on top of each other (the React harness and local app methods in the skill's appendix).
- Workaround: mark the stacked state layers with the layout opt-out for occlusion. Look up the exact attribute in the installed HyperFrames docs before using it.
- Last confirmed: Attest experiment, HyperFrames version unknown.
