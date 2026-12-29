# Movement Lab — Form & Fitness Tracker

A browser app that checks **how you sit, stand, sleep and train**, using just your phone or laptop camera.

- **On-device:** pose tracking runs on your device, with Google's MediaPipe Pose model bundled in this repo. Videos and photos are never uploaded.
- **No account, no install:** open the page and use it.
- **Plain web page:** there is no build step and no server code.

| Dashboard | Gym | Coach ghost + red dots | Stop-Smart |
|---|---|---|---|
| ![Dashboard](docs/screenshots/01-dashboard.jpg) | ![Gym](docs/screenshots/02-gym.jpg) | ![Coach ghost](docs/screenshots/03-coach-ghost-and-red-dots.jpg) | ![Stop-Smart](docs/screenshots/04-stop-smart.jpg) |

| Sitting | Standing | Sleeping | Help |
|---|---|---|---|
| ![Sitting](docs/screenshots/05-sitting.jpg) | ![Standing](docs/screenshots/06-standing.jpg) | ![Sleeping](docs/screenshots/07-sleeping.jpg) | ![Help](docs/screenshots/08-help.jpg) |

> Fitness and ergonomics guidance only. This is **not a medical device** and does not diagnose anything.

---

## Contents

1. [What it does](#1-what-it-does)
2. [What's in this repo](#2-whats-in-this-repo)
3. [Put it online with GitHub Pages](#3-put-it-online-with-github-pages-recommended)
4. [Run it on your computer](#4-run-it-on-your-computer)
5. [First launch](#5-first-launch)
6. [How to use the app](#6-how-to-use-the-app)
7. [Recording well: camera set-up](#7-recording-well-camera-set-up)
8. [Using the camera, and what to do if it doesn't work](#8-using-the-camera-and-what-to-do-if-it-doesnt-work)
9. [Privacy and your data](#9-privacy-and-your-data)
10. [Running the tests](#10-running-the-tests)
11. [Customising](#11-customising)
12. [Third-party components and licences](#12-third-party-components-and-licences)

---

## 1. What it does

### Four areas of your day

| Area | What it checks |
|---|---|
| **Gym & exercise** | Detects the exercise automatically (33 exercises: squat, lunge, deadlift/RDL, push-up, plank, bench press, curls, shoulder press, rows, pull-ups and more). It counts reps, scores every rep from 0 to 100, says what went wrong and why, and reports tempo, range of motion, sets and rests, the muscles involved and an energy estimate. |
| **Sitting & desk** | Head-forward angle, trunk lean, hip and knee angles, slouching or perching. Enter your chair, desk and monitor heights and it checks the set-up against your body. A live monitor nudges you when you slump for too long. |
| **Walking & standing** | **Walking:** cadence, step-timing symmetry, stride variability, stance time and sway. **Standing:** ear–shoulder–hip–ankle line, forward head, rounded shoulders, level hips and shoulders. |
| **Sleeping posture** | Your position (back, side or front) and visible alignment (head and neck against the spine, twisted hips, pulled-up knees), with general pillow and comfort tips. Faces are blurred by default. |

### What makes it different

- **24-hour Body Score:** one number that combines training form, desk posture, standing and walking, and sleep position.
- **Coach ghost:** a green figure showing the *correct* version of your pose.
  - It is built from your own bone lengths and moves in step with your rep.
  - Yellow arrows show what to move and by how much: in cm once your height is in the profile, otherwise in degrees.
- **Red and amber dots:** mark the exact joint where form broke down, with a short cue such as "Knees caving in" or "Go deeper".
- **Stop-Smart:** compares each rep's lifting speed with your first reps and watches your form score.
  - When speed stays more than 20% down, or form keeps slipping, it flags the rep where the set started to break.
  - It is a guide to effort, not an exact reps-left counter.
- **Real units:** add your height and you get depth and bar travel in cm and lifting speed in m/s.
- **Voice coach:** in live mode it counts your reps out loud and calls the one fix that matters, so the phone can stay across the room.
- **Share card:** a 9:16 image of any rep with the ghost, score and fix, ready for stories.

---

## 2. What's in this repo

```
movement-lab/
├── index.html            App shell, layout and styles (open this page)
├── app.js                Screens and workflows (dashboard, gym, sitting, walking, sleeping, settings…)
├── app-core.js           Storage, pose engine loader, camera and video processing, video viewer
├── core.js               Analysis engine: rep counting, scoring, Coach ghost, Stop-Smart, posture maths (pure JS)
├── kb.js                 Knowledge base: exercises, form criteria, cues, guidance, sources and evidence levels
├── viz.js                Drawing: skeleton, ghost, red/amber dots, arrows, muscle map, charts
├── validation.js         Test report shown in Settings → Validation & limitations
├── mp/                   MediaPipe Pose 0.5 runtime + models (Apache-2.0, Google), served locally
├── lib/                  jsPDF (MIT) for PDF reports
├── test/
│   ├── unit.test.js      20 unit tests on synthetic movements
│   ├── real.js           Checks on landmark data tracked from real exercise clips
│   ├── synth.js          Synthetic movement generator used by the tests
│   └── lm/*.json         Landmark data for real.js (numbers only, no video)
├── docs/screenshots/     Images used in this README
├── package.json          Shortcuts: `npm start` (local server) and `npm test`
├── .nojekyll             Tells GitHub Pages to serve the files as they are
└── .gitignore
```

- **Everything is plain HTML, CSS and JavaScript.** There is nothing to build or install.
- **The largest files are the model files** in `mp/` (up to about 8.6 MB each). They are all under GitHub's 25 MB per-file limit for web uploads.

---

## 3. Put it online with GitHub Pages (recommended)

A GitHub Pages site is served over **https**, which browsers require before they allow the camera. It works on phones too.

### Option A: upload in the browser (no Git needed)

1. Sign in at github.com and click **New repository**.
   - Name it, for example `movement-lab`, and make it **Public**. Pages on private repos needs a paid plan.
   - Don't add a README; this one is included.
   - Click **Create repository**.
2. On the empty repo page, click **uploading an existing file**.
3. Drag in **everything inside** the `movement-lab` folder, including the `mp`, `lib`, `test` and `docs` folders. Wait until every file is listed.
   - If your browser won't take folders, upload the top-level files first.
   - Then use **Add file → Upload files** again for each folder. Drag the folder itself, so its name is kept.
4. Add a commit message, for example "Movement Lab", and click **Commit changes**.
5. Go to **Settings → Pages**.
   - Under **Build and deployment**, set **Source** to **Deploy from a branch**.
   - Set **Branch** to **main** and the folder to **/ (root)**, then click **Save**.
6. Wait 1–2 minutes and refresh the Pages settings. Your link appears at the top: `https://<your-username>.github.io/movement-lab/`.
7. Open the link on your phone and add it to the home screen:
   - **iPhone (Safari):** Share → **Add to Home Screen**.
   - **Android (Chrome):** ⋮ → **Add to Home screen**.

### Option B: Git on the command line

```bash
cd movement-lab
git init
git add .
git commit -m "Movement Lab"
git branch -M main
git remote add origin https://github.com/<your-username>/movement-lab.git
git push -u origin main
```

Then turn on Pages as in step 5 above.

### Other free static hosts

Netlify, Cloudflare Pages and Vercel also work. Drag the folder in, or connect the repo. There's no build command, and the publish directory is the folder root.

---

## 4. Run it on your computer

Browsers allow the camera only on `https://` pages or on `http://localhost`, so run a tiny local web server instead of double-clicking the file.

1. Open a terminal **in the `movement-lab` folder**.
2. Start a server with **one** of these:
   ```bash
   python3 -m http.server 8000      # macOS / Linux (Python 3)
   py -m http.server 8000           # Windows
   npx serve -l 8000                # if you have Node.js
   npm start                        # same as the Python command
   ```
3. Open **http://localhost:8000** in Chrome, Edge, Safari or Firefox.
4. Press `Ctrl+C` in the terminal to stop the server.

**Things to know:**

- **Opening `index.html` directly (`file://…`)** works for **Upload** only. The browser blocks the camera, and the pose model is fetched from the jsDelivr CDN instead of `mp/`, so you need internet.
- **Phone on the same Wi-Fi (`http://192.168.x.x:8000`)** will *not* get the camera, because that address isn't https. For phone use, put the app on GitHub Pages (section 3), or use an https tunnel such as `npx localtunnel --port 8000` or Cloudflare Tunnel.
- **Fonts** load from Google Fonts when online. Offline, the app falls back to system fonts and still works.

---

## 5. First launch

1. **Privacy note:** the first time you start an analysis, a short note explains that everything stays on the device. Tap **I understand — continue**.
2. **Profile:** open **More → Body & movement profile** and add:
   - **Height:** turns angles into **cm** and speed into **m/s**, and makes the Coach ghost's arrows use cm.
   - **Weight:** enables energy estimates.
   - **Limb measurements (optional):** personalise the desk set-up check.
3. **Look:** pick a theme in **Settings → Look**: **Studio dark** (default), **Light** or **Match my phone**.

### Getting around

- **Bottom bar:** **Home** (Dashboard), **Gym**, **Sitting**, **Walk**, **Sleep** and **More**.
- **More** holds Profile, History, Reference library, Reports, Help and Settings.

---

## 6. How to use the app

### The three ways to capture (in every area)

| Option | What it does | Best for |
|---|---|---|
| **Live** | Uses the camera in real time. Reps are counted and scored as you move, and a cue appears after each rep. Tap **Stop & analyse** for the full report. | Training sets, monitoring desk posture while you work |
| **Upload** | Pick any video or photo from your gallery or files. iPhone HEVC/MOV and Android MP4 are fine; the first 3 minutes are analysed. | Clips filmed earlier, or when the live camera isn't available |
| **Record** | Opens the camera inside the app. Tap **Start**, wait for 3-2-1, do the set, tap **Stop**, and the clip is analysed straight away. **Flip** switches cameras and **Timer** turns the countdown off. | A one-off clip without leaving the app |

Tap the small **ⓘ** next to each option for tips. **Camera view** (**Auto / Side / Front**) tells the app where the camera is. Leave it on **Auto** unless detection gets it wrong.

### Gym & exercise

1. **Capture:** open **Gym** and choose **Live workout**, **Upload video** or **Record**.
   - For most exercises, film from the **side** with your whole body visible (see section 7).
2. **Exercise:** the app recognises the exercise and the camera view. If it picks the wrong exercise, change it in the exercise menu.
   - Checks that need a different camera angle are skipped, never guessed. You'll see "Not scored from this angle" instead.
3. **Read the results:**
   - **Quality ring:** average form score for the set. **80+** is a correct rep, **60–79** needs work, below 60 had a clear fault.
   - **Rep by rep:** each card shows the score, where it lost points and a **Replay** button for just that rep.
   - **Timeline under the video:** green, amber and red blocks are reps by score. Tap one to jump to it.
   - **Coach ghost (green figure) and yellow arrows:** the correct pose for *your* body, and how far to move.
   - **Red or amber dots:** the joint where form broke down, with a cue.
   - **Stop-Smart card:** lifting speed per rep against your first reps, and the rep where the set started to break.
4. **Switch overlays:**

   | Overlay | Shows |
   |---|---|
   | **Skeleton** | The tracked body |
   | **Form zones** | Green ring when on target; red or amber zone where form broke |
   | **Joint angles** | Knee, hip and elbow angles, and trunk lean |
   | **Muscles** | Primary in red, secondary in orange, stabilisers in blue, compensation in purple |
   | **Load indicators** | Where the rep puts more estimated demand (knees, hips, lower back). Qualitative, not a force measurement |
   | **Compare** | Reference lines plus a dashed ghost of your best rep |

5. **Share:** pause on any rep and tap **Share card** to save a 9:16 image for stories.
6. **Save:** tap **Save to history** to track progress and build your improvement plan.

**Live workout tips:**

- **Placement:** prop the phone at about hip height, 2–3 m away, so your whole body is in frame.
- **Voice coach:** the speaker button turns it on or off. You can also set it in **Settings → Voice coach in live mode**.
- **Stop-Smart in live mode:** it needs at least 3 reps before it can judge a trend, then warns you out loud.

### Sitting & desk

1. **Sit as you normally do:** don't straighten up for the camera. Take a **side photo** or short clip that shows your whole body and the chair.
2. **Read the result:** head-forward angle, trunk lean, and hip and knee angles, with what to adjust (screen, backrest, seat height, keyboard and mouse, moving more often).
3. **Workstation:** enter your seat, desk and monitor heights. The app checks them against your body measurements and suggests changes.
4. **Live posture monitor:** leave it running beside you while you work. It nudges you when you slump for too long. Tap **Stop & full report** at the end.

### Walking & standing

- **Walking:** film from the side while you walk past the camera for **6+ steps**. You can also use **Live walk**.
- **Standing:** take one relaxed **front** photo and one **side** photo. You can also use **Live standing alignment**. You get the plumb line (ear–shoulder–hip–ankle), forward head, rounded shoulders, and hip and shoulder level.

### Sleeping posture

1. **Camera position:** choose **Bedside** or **Overhead**.
2. **Capture:** take a photo or short clip with your whole body on the bed. Use **Live sleeping position** for a quick check.
3. **Privacy:** faces are blurred by default. Sleep videos aren't kept unless you turn on **Settings → Keep sleep videos**.
4. **Result:** your position and visible alignment, with general comfort tips such as pillow height or a pillow between the knees. This is general guidance, not a sleep assessment.

### Dashboard, history and reports

- **Dashboard:** your **Body Score** (24-hour body), trends per area, recent sessions and your **improvement plan**.
  - The plan lists issues that repeat across at least two comparable sessions; one recording is never treated as a pattern.
- **History:** open any session to replay it, or tick two sessions to **compare** them side by side.
- **Reports & downloads:** a **PDF** report, a **CSV** of all scores, or a **JSON** export.
- **Reference library:** the exercises, criteria and sources behind the scores.

### Settings

| Setting | Options |
|---|---|
| **Detail level** | Basic (score, reps, top tips), Intermediate (adds rep breakdown, muscles, load) or Advanced (adds raw signals) |
| **Analysis speed** | **Fast** (lite model, 8 fps, about 1.6× quicker, less precise at the feet), **Balanced** (recommended) or **Precise** (15 fps) |
| **Advanced analysis** | Pipelined frame capture (turn off if a phone skips frames), frames per second for uploads, pose model (Full or Lite), minimum landmark confidence, the gap that starts a new set |
| **Voice coach** | On or off for live mode |
| **Look** | Studio dark, Light or Match my phone |
| **Privacy** | Keep videos for replay, keep sleep videos, keep landmark data, blur faces in sleep, auto-delete after N days, delete all media, delete all assessments |
| **Validation & limitations** | What has and hasn't been tested |

The same guide is also inside the app: **More → Help & how-to**.

---

## 7. Recording well: camera set-up

| Movement | Best camera view |
|---|---|
| Squat, lunge, deadlift, RDL | **Side** (depth, back angle, heels) · **Front** (knees caving in, hip shift) |
| Push-up, plank, bench press, rows | **Side** |
| Shoulder press, raises, curls | **Front** (symmetry, elbow drift) or **side** (back arch) |
| Pull-up, lat pulldown | **Front** or **back** |
| Sitting at a desk | **Side** photo or short clip, whole body including the chair |
| Standing alignment | One **front** and one **side** photo, relaxed |
| Walking | **Side**, walking past the camera for 6+ steps |
| Sleeping | From the **side** (bedside) or **above**, whole body on the bed |

**General rules:**

- **Framing:** whole body in frame, with the camera still at about hip height, 2–3 m away.
- **Light:** good light facing you. Avoid a bright window behind you.
- **Clothing:** fitted clothes help the model find knees, hips and elbows.
- **One person in frame.**
- **Accuracy:** a single 2D camera can't see depth, so some checks only work from one view. The app tells you when it skips a check.

---

## 8. Using the camera, and what to do if it doesn't work

### How camera access works

- **Permission:** the first time you tap **Live** or **Record**, the browser asks for camera permission. Tap **Allow**.
- **Which camera:**
  - **Gym and sitting** use the **front (selfie)** camera, so you can see yourself.
  - **Walking, standing and sleeping** use the **rear** camera.
  - Use **Flip** to switch.
- **https:** the camera works only on **https://** pages (GitHub Pages, Netlify and so on) or **http://localhost**.

### Quick fixes

| Problem | What to do |
|---|---|
| **No permission prompt, or "Camera permission was denied"** | Allow the camera for the site, then reload (see the per-browser steps below). |
| **The link was opened from Instagram, WhatsApp, Gmail, LinkedIn or a similar app** | Those apps' built-in browsers often block the camera. Tap **⋯ / ⋮ → Open in browser** (Safari or Chrome) and try again. |
| **Opened inside the Claude mobile or desktop app** | Those apps don't pass the camera to pages. Open the link in Safari, Chrome or Edge, or use the **Record with camera** button the app offers, which opens your phone's camera app, or **Upload**. |
| **Running from `file://` or `http://192.168…`** | The camera is blocked on non-secure pages. Use GitHub Pages (section 3) or `http://localhost` (section 4). |
| **"No camera was found on this device"** | Plug in a webcam, or use **Upload** with a video from your phone. |
| **Black or frozen preview** | Close other apps using the camera (Zoom, Teams, Meet, FaceTime, OBS). Tap **Flip**, reload the page, or try another browser. |
| **Wrong camera opens** | Tap **Flip**. |
| **Live is slow or choppy** | **Settings → Analysis speed → Fast**. Close other tabs, plug in the charger, and improve the lighting. On older phones, use **Record** or **Upload**: the analysis is the same, just after the clip instead of during it. |
| **Skeleton jumps around or reps are missed** | Step back so your whole body fits, add light, wear fitted clothes, and keep one person in frame. Set **Camera view** to Side or Front instead of Auto. |

### Allowing the camera, browser by browser

- **Chrome or Edge on a computer:**
  1. Click the icon left of the address bar (🔒 or the "tune" icon).
  2. Go to **Site settings → Camera → Allow**, then reload.
- **Windows:** **Settings → Privacy & security → Camera**. Turn on **Camera access**, **Let apps access your camera** and **Let desktop apps access your camera**.
- **macOS:** **System Settings → Privacy & Security → Camera**, then switch on your browser and restart it.
- **Safari on a Mac:** **Safari → Settings → Websites → Camera**. Set the site to **Allow**.
- **iPhone or iPad (Safari):**
  1. Tap **aA** in the address bar, then **Website Settings → Camera → Allow**.
  2. Also check **Settings → Apps → Safari → Camera → Allow** (on older iOS versions, **Settings → Safari → Camera**).
- **iPhone (Chrome):** **Settings → Apps → Chrome → Camera** on.
- **Android (Chrome):**
  1. Tap ⋮ → **Settings → Site settings → Camera**. Allow it, and make sure the site isn't blocked.
  2. Also check **Android Settings → Apps → Chrome → Permissions → Camera → Allow**.
- **Firefox:** click the camera icon in the address bar and remove the block, or go to **Settings → Privacy & Security → Permissions → Camera**.

### If the live camera still won't work: other options

1. **The built-in fallback:** if Live can't start, the app shows **"Live camera isn't available here"** with a **Record with camera** button (and **Take a photo** where a photo is enough). That opens your phone's normal camera app, and the clip comes straight back for analysis.
2. **Upload:** film with your phone's camera app as usual, then open the app and choose **Upload video**. You get the same analysis, scores, ghost and Stop-Smart.
3. **Photos:** sitting, standing and sleeping all work from a single photo.
4. **Phone-to-computer:** record on the phone, send the clip to your computer (AirDrop, Nearby Share, email or cloud drive), and **Upload** it on the computer.
5. **Another browser or device:** Chrome and Safari are the most reliable. Any recent phone from the last 4–5 years should run it.

---

## 9. Privacy and your data

- **On-device:** pose detection runs **in your browser**, and videos and photos are **never uploaded**.
- **Saved assessments** hold numbers, scores and text only (no images). They are stored in the browser's `localStorage`.
- **Videos and landmark data** for replay are kept in the browser's IndexedDB only if you choose to. They are deleted after the period you set (default 30 days).
- **Deleting:** **Settings → Privacy → Delete all stored videos & landmarks** or **Delete all assessments**. Clearing the browser's site data also removes everything.
- **No sync or tracking:** nothing is shared, and nothing is used to train models. Data is per browser: a different phone or browser starts empty. Use **Reports → JSON export** to keep a copy.

---

## 10. Running the tests

You need [Node.js](https://nodejs.org) 18 or newer.

```bash
node test/unit.test.js     # 20 unit tests on synthetic movements (rep counting, partial reps, bounces, tempo, faults…)
node test/real.js          # rep counts and scores on landmark data tracked from real exercise clips
npm test                   # both
```

---

## 11. Customising

- **App name and colours:**
  - The name appears in `index.html` (`<title>` and header) and in `app.js`.
  - Theme colours are CSS variables near the top of `index.html`.
- **Exercises, form criteria, cues and sources:** in `kb.js`. Each exercise lists its camera views, the criteria scored and the cue shown when a criterion fails.
- **Scoring thresholds and the Coach ghost:** in `core.js` (`idealPose`, `stopSmart`, `repMotion`, `bodyScale`).
- **Live link inside the app (optional):** if you host the app and want the in-app "Open live version in your browser" button, set `window.ML_LIVE_URL = 'https://<your-username>.github.io/movement-lab/'` in a `<script>` before `app.js` in `index.html`.

---

## 12. Third-party components and licences

| Component | Licence | Where |
|---|---|---|
| MediaPipe Pose 0.5 (runtime and models), © Google | Apache-2.0 | `mp/`; see `mp/LICENSE-Apache-2.0.txt` and `mp/LICENSE-INFO.json` |
| jsPDF | MIT | `lib/`; see `lib/jspdf-LICENSE.txt` |
| Barlow and Barlow Condensed fonts (loaded from Google Fonts) | SIL Open Font License | loaded at runtime |
| Built-in exercise text and guidance | Written for this app (CC BY 4.0) | `kb.js` |

- **Sources:** the guidance cites its sources (ACSM, NSCA, OSHA computer workstations, the Sleep Foundation, the Compendium of Physical Activities and others) in the **Reference library**.
- **Your own code:** add a licence of your choice for the app code. MIT is a common pick; use GitHub's **Add file → Create new file → `LICENSE`**, which offers templates.

---

**Disclaimer:** Movement Lab gives general fitness and ergonomics guidance from a single camera. It can be wrong, it is not a medical device, and it doesn't replace a physiotherapist, doctor or qualified coach. Stop any exercise that causes pain.
