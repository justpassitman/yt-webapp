# TubeLens: YouTube for Meta Ray-Ban Display

A YouTube-style app made for the 600×600 display on the glasses, steered with the Neural Band or touchpad.

- **Home:** trending videos with categories (Music, Gaming, Sports…), YouTube-style cards with
  channel picture, views and upload date. Search and Library buttons at the top.
- **Search:** AZERTY keyboard, live suggestions as you type, recent searches, `✎` for handwriting.
- **Player:** full screen. The controls hide while the video plays and come back on any swipe or pinch.
  Subtitles start off (the CC button turns them on). Videos start at 480p, which is sharp on the lens and smooth
  on the glasses' connection; the quality button switches to 720p, 1080p or Auto. Save keeps a video in your Library.
- **Radio (radio icon on Home):** internet radio from the free Radio Browser directory, with tabs for J-pop, K-pop,
  Electro, Lo-fi, R&B and Rap, station search, saved stations, and a player that goes dark while the sound plays.
- **Library:** your saved videos and watch history. Videos resume where you stopped.

## 1. Put the app on GitHub Pages

1. Sign in at github.com and create a **new repository**. Name it `yt-webapp` and set it to **Public**.
2. On the repository page, click **Add file → Upload files**. Upload `index.html`, `config.js`,
   `manifest.webmanifest` and `README.md`, then click **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**,
   then **main** and **/(root)**, and click **Save**.
4. After about a minute the app is live at `https://justpassitman.github.io/yt-webapp/`.

## 2. Get a free YouTube API key

1. Go to https://console.cloud.google.com/ and sign in with a Google account.
2. Create a project (top bar → project picker → **New project**).
3. Open **APIs & Services → Library**, search for **YouTube Data API v3** and click **Enable**.
4. Open **APIs & Services → Credentials → Create credentials → API key**, and copy the key.
5. Click the key to lock it down:
   - *Application restrictions:* **Websites**, then add `https://justpassitman.github.io/*`
   - *API restrictions:* **Restrict key** → **YouTube Data API v3**
   - **Save**

Because of the website lock, nobody else can use the key, even though it sits in a public file.

## 3. Add the key to the app

On GitHub, open `config.js`, click the pencil (Edit), and replace `PASTE_YOUR_KEY_HERE`
with your key (keep the quotes). Click **Commit changes**. The site updates within a minute.

## 4. Add it to the glasses

In the Meta AI app (Developer Mode on): **App Settings → Apps → Web Apps → Connect Web App**,
paste `https://justpassitman.github.io/yt-webapp/` and tap **Save**.
TubeLens appears at the bottom of the app grid on the glasses.

## Good to know

- **Search limit:** the free key allows about **100 searches a day** (each "Load more" counts as one).
  It resets around 9:00 Paris time. Watching videos doesn't count.
- Only videos that YouTube allows on other sites are shown, so the results should play.
  YouTube's own ads can still appear.
- To test on a computer, open the site in Chrome: arrow keys move, Enter presses, Esc goes back.
