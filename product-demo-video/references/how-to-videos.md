# How-to and training videos

Lessons from building a set of narrated walkthroughs of a CMS admin for non-technical staff, one video per area of
the product, filmed from the real app and rendered with HyperFrames. Read this when the video teaches a task
("how do I change a blog post", "how do I approve a change") rather than sells the product. The rules in section 1
of the main skill still hold; this file changes the defaults that only suit a product film.

## What changes from a product film

| Product film (default) | How-to video |
|---|---|
| One message: what the product does for you | One task, start to finish, in the product's real steps |
| 5 to 90 s, works muted, often no sound | 1 to 2 min, narrated; the voice is the clock. Ship a caption file for people who watch muted |
| No staged text, no title card | A step rail: the task's steps listed beside the window, the current one lit, done ones ticked. People come back weeks later and scan it to find their place |
| Show the product at its best | Show it as the viewer's own login sees it, quirks included, and say what to do about them |
| A loop or a hero clip | Chapters: start times per step, so a help panel can jump straight to "Send for approval" |

Everything else (real interface, smooth eased moves, one idea per beat, readable at the size it is watched) is the same.

## Interview additions

Ask, or settle from the project, before the brief:

- **Who watches, and which login they use.** Film as that role, never as an admin: admins see extra menus, extra
  buttons and extra confirmation boxes, and a viewer following along hunts for things they do not have. If two
  people take part (an editor sends, an approver approves), film each part with its own login and show a small badge
  naming whose screen it is.
- **The words they use.** Non-technical staff say "website editor", "send for approval", "make it live", not "CMS",
  "collection", "workflow" or "draft state". Use the on-screen button labels exactly, and plain words around them.
- **Where the videos will be opened.** An in-app help button needs captions, chapters and a poster per video, and
  decides how the files are hosted (see Delivery).

## Story shape

- One routine, repeated. Most admin tasks share one spine (find the item, change it, preview, send, approve,
  publish). Name the steps once and keep them identical across every video in the set, so the rail reads the same.
- Lead each beat's sentence with the action ("Click Submit for approval."), then the result ("The post is now locked
  while it's reviewed."). The click lands about a second in, while the voice is on the action.
- Say the one surprising thing twice (for example "approved is not live yet").
- Narrate what the product actually does, not what the training notes say it does. Filming finds the gaps: a menu
  item that does not exist, a list that leaves out your own items, a status that only updates after a reload. Say the
  real path in the video and report the gap to the team separately; re-record when it is fixed.
- Pick demo records that are in a clean, typical state. Check each one before filming; a record left half-edited by
  someone else (odd draft text, an open review, an error banner) makes a confusing video.
- Edit by adding to the end of a text box, never by selecting all and retyping, and never create or delete records
  in a demo. If a box is empty in the real data, change the line ("click in the Summary and type") rather than the data.

## Capturing a real app with state capture

A variant of appendix B (a web app you can run or log in to) that worked better than markup capture for an admin with
many states, autosave, modals and a live preview pane: drive the flow with Playwright as the real role and save, per
narrated beat, a 2x screenshot of the settled state plus the boxes the film needs. A builder turns that manifest into
the HyperFrames composition. Screens stay real pixels, so pushes stay modest (up to about 1.9x on a 2x capture).

**One beat** records: the "before" screenshot, the cursor target's box and click point (centre, or the end of a text
box), the action, an optional list of typing frames (one screenshot per word, so text appears word by word), the
settled "after" screenshot, and the focus box the camera pushes into afterwards. Keep the narration text in the same
flow file as the clicks, so a re-record never drifts from the script.

Practical rules learned the hard way:

- **Log in through the API** (a POST to the login endpoint inside the browser context), read the password from a
  local secret file, and never type it on screen or print it. Refuse to record if the login has an admin role.
- **Freeze motion:** inject `transition: none; animation: none; caret-color: transparent` so every shot is settled.
  Capture at `deviceScaleFactor: 2` and a laptop viewport (1440 x 900 reads well in a 16:9 film with a side rail).
- **Measure boxes without scrolling.** `scrollIntoView` while measuring a focus box scrolls the page between two
  screenshots and the film jumps. Scroll only for the cursor target, before the "before" shot; clamp focus boxes to
  the viewport. A focus that is taller than the screen (a long rich-text body) should be the top of it, not all of it.
- **Find elements by role, text or geometry**, not by CSS-module class names, which change with every build. A side
  panel can be found as the bordered box in the right-hand column that holds the status text.
- **Links that open a new tab** (review pages, "open in editor"): follow the `href` in the same tab; the film shows
  one window.
- **Wait for the app shell, not just `networkidle`.** First loads of a heavy admin sometimes come back blank; check
  for an element every page has (the account link) and reload once.
- **Long server actions** (publish, rebuild) can take seconds to a minute, and the status may only update after a
  reload. Wait with a long timeout, then reload once, and log how long it took.
- **Leftover locks.** A session that ends without leaving a document can leave it locked for the next login
  ("currently editing"). In the clean-up path (never on camera) take over the lock.
- **Undo every demo edit through the same routine** (remove the added text, send, approve, publish) in an unfilmed
  clean-up, and check the final text equals the original you stored at the start. Rich-text editors: click the line,
  press End, type; undo with one Backspace per character.
- **Scrolling on camera:** take a full-page screenshot before the scroll and record the scroll positions; the film
  pans the tall image between them, then hands over to the settled shot. A hard swap between two scroll positions
  reads as a cut.
- **Stamp the release.** Save which build of the app was filmed in the manifest; re-record when the screens change.
  Wait for a pending release before filming, or the video shows menus the viewer will not have.

## Building the film from the manifest

- **Layout.** Window right of centre (about 1340 px wide on a 1920 x 1080 frame), step rail on the left with the video
  title, the steps and the role badge at the bottom. The window clips its contents; the camera scales and pans the
  page inside it, so the rail stays clear in every camera position.
- **Camera.** For a focus box, zoom = min(max zoom, width ratio, height ratio) with about 18 percent padding, then
  clamp the pan so the page always fills the window. If the zoom comes out under about 1.12, stay on the full window:
  a tiny push reads as a mistake. Keep the current framing while the cursor travels if the target is visible in it.
- **Cursor.** Put it inside the camera layer and counter-scale it with the same ease and duration as the camera, so it
  stays one size on screen and its tip lands on the click point. Show a click as a short dip of the arrow plus a soft
  ring, then swap to the "after" shot about 0.12 s later.
- **Point at what the voice names.** After the camera lands, draw a thin outline around the focus box with a light dim
  outside it, and fade it before the next beat. Without it, long narrated holds read as dead frames.
- **Timing from the voice.** Generate one voice clip per beat, measure it, and make the beat as long as
  max(visual moves, voice start + voice length + a short tail). Cache clips by voice, speed and text, so a rebuild only
  re-voices changed lines. Spell out what TTS reads badly ("English (Canada)" becomes "English, Canada").
- **First frame.** Show the first screen from frame 0; a blank window before the first beat is the first thing people
  see in a thumbnail.

## Delivery

- Per video ship: the MP4, a WebVTT caption file built from the beat texts and their voice timings, a poster frame,
  and a chapters list (step title and start time). A help panel can list the videos per screen, show the poster, and
  jump to a chapter.
- Re-encode the delivery render for screen content before shipping. On a two-minute 1080p admin walkthrough,
  `libx264 -preset slow -crf 26 -tune stillimage`, mono AAC at 64 kb/s and `+faststart` took the file from 18.5 MB
  to 7 MB with no visible loss.
- Hosting: videos of an internal admin show internal screens and staff names. Prefer serving them from the app itself
  behind its login (a route that checks the session and supports byte ranges, so seeking and Safari work) over a public
  CDN or image host. Shipping them with the app also keeps each release's videos in step with its screens.
- Check the delivered audio level (about -16 LUFS integrated, peaks at or below -1 dBTP) and the duration of every file.
