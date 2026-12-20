# The System — iPhone app

A life-leveling System you install on your iPhone Home Screen. It opens full screen with its own icon and works offline.

## Files

| File | What it is |
|---|---|
| index.html | The whole app: screens, styles and game logic |
| sw.js | Lets the app work offline and show notifications |
| manifest.webmanifest | App name, icon and full-screen mode |
| icon-*.png, apple-touch-icon.png | App icons |
| system-reminders.ics | Ready-made daily Calendar alerts at 07:00, 21:00 and 23:00 |

## 1. Put it online (free, one time)

iPhone apps of this kind must be opened from an https:// address. Two free options:

**GitHub Pages**
1. Create a free account at github.com and make a new public repository, for example `system`.
2. Choose **Add file → Upload files**, drag in every file from this folder, then select **Commit changes**.
3. Go to **Settings → Pages**, set the source to **Deploy from a branch**, choose `main` and `/ (root)`, then select **Save**.
4. After a minute your app is live at `https://YOUR-NAME.github.io/system/`.

**Netlify Drop**
1. Go to app.netlify.com/drop and sign in.
2. Drag this whole folder onto the page. You get an https:// link right away.

## 2. Install it on your iPhone

1. Open your link in **Safari**. Other browsers can't install it.
2. Tap **Share**, then **Add to Home Screen**, then **Add**.
3. Open **System** from the new icon on your Home Screen.

## 3. Turn on the alerts

In the app, scroll to **Phone alerts**:

- **Turn on notifications**: allow it when iOS asks. You'll get System notifications (Daily Quest, warnings, penalties, level-ups) while the app is open or was recently in use. Needs iOS 16.4 or later.
- **Add alerts to iPhone Calendar**: pick your times first, then tap the button. Tap **Add All** in the window that opens. Calendar sends the alerts every day **even when the app is closed**:
  - "[SYSTEM] The Daily Quest has arrived"
  - "[SYSTEM] Warning: Daily Quest incomplete"
  - "[SYSTEM] Final warning: the Penalty is near"

  If the button only downloads a file, tap the **ready-made alerts** link under it instead.

## Notes

- Your progress is saved on your phone, in the app. Use **Settings → Copy save code** now and then as a backup.
- iOS draws its notification banners itself, so they can't have the blue glow. The full glowing System windows appear when you open the app.
- Calendar alerts can't tell whether you've finished your quest, so they always fire. The app's own warnings only appear if the quest is unfinished.
