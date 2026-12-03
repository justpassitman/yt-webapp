# TubeLens: YouTube for Meta Ray-Ban Display

A YouTube search and player made for the 600×600 display on the glasses.
It has an on-screen keyboard you steer with the Neural Band or the touchpad.

- **Search screen:** swipe to move, pinch to press a key. `Search` runs the search.
  `✎` opens the glasses' handwriting input. `AZERTY`/`QWERTY` switches the keyboard.
  Recent searches show up above the keyboard.
- **Results:** swipe up or down, pinch a video to play it. `Load more` is at the bottom.
- **Player:** back, −10 s, play/pause, +10 s, volume down, volume up.
  The glasses' Back gesture returns to the previous screen.

## 1. Put the app on GitHub Pages

1. Sign in at github.com and create a **new repository**. Name it `tubelens` and set it to **Public**.
2. On the repository page, click **Add file → Upload files**. Upload `index.html`, `config.js`,
   `manifest.webmanifest` and `README.md`, then click **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**,
   then **main** and **/(root)**, and click **Save**.
4. After about a minute the app is live at `https://YOUR-USERNAME.github.io/tubelens/`.

## 2. Get a free YouTube API key

1. Go to https://console.cloud.google.com/ and sign in with a Google account.
2. Create a project (top bar → project picker → **New project**).
3. Open **APIs & Services → Library**, search for **YouTube Data API v3** and click **Enable**.
4. Open **APIs & Services → Credentials → Create credentials → API key**, and copy the key.
5. Click the key to lock it down:
   - *Application restrictions:* **Websites**, then add `https://YOUR-USERNAME.github.io/*`
   - *API restrictions:* **Restrict key** → **YouTube Data API v3**
   - **Save**

Because of the website lock, nobody else can use the key, even though it sits in a public file.

## 3. Add the key to the app

On GitHub, open `config.js`, click the pencil (Edit), and replace `PASTE_YOUR_KEY_HERE`
with your key (keep the quotes). Click **Commit changes**. The site updates within a minute.

## 4. Add it to the glasses

In the Meta AI app (Developer Mode on): **App Settings → Apps → Web Apps → Connect Web App**,
paste `https://YOUR-USERNAME.github.io/tubelens/` and tap **Save**.
TubeLens appears at the bottom of the app grid on the glasses.

## Good to know

- **Search limit:** the free key allows about **100 searches a day** (each "Load more" counts as one).
  It resets around 9:00 Paris time. Watching videos doesn't count.
- Only videos that YouTube allows on other sites are shown, so the results should play.
  YouTube's own ads can still appear.
- To test on a computer, open the site in Chrome: arrow keys move, Enter presses, Esc goes back.
