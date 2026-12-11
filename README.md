# Time out timer

A time out timer for a young child. Parents add minutes from a phone, and a kid screen on a tablet shows one circle per minute. The circles sync live between devices.

The page is hosted on GitHub Pages and syncs through your own free Firebase database. Everything else it needs (the Firebase code, the QR code maker and the fonts) is in the `vendor` folder, so it doesn't rely on any other website.

Setup takes about 15 minutes, once.

## 1. Create the Firebase project

1. Go to https://console.firebase.google.com and sign in with a Google account.
2. Create a new project. Any name works, for example `time-out-timer`. You can turn off Google Analytics.
3. The free Spark plan is all you need. No payment method is required.

## 2. Create the database and paste in the rules

1. In the project's menu, open **Firestore Database** and create a database.
2. Pick a location near you, for example `us-east1`, and start in **production mode**.
3. Open the **Rules** tab, delete everything there, paste in the whole contents of `firestore.rules` from this folder, and click **Publish**.

## 3. Get your Firebase settings

1. Open **Project settings** (the gear icon) and scroll to **Your apps**.
2. Add a **Web** app (the `</>` icon). Any nickname works. You don't need Firebase Hosting.
3. Firebase shows a block of code with `const firebaseConfig = { ... }`. Copy the part from `{` to `}`.
4. Open `config.js` in this folder, replace `null` with what you copied, and save. The comments in the file show what it should look like.

Firebase's screens change from time to time, so the button names may be slightly different. The steps stay the same.

## 4. Put it on GitHub Pages

1. Go to https://github.com/new. Name the repository `time-out-timer`, set it to **Public**, and create it.
2. On the new repository's page, click **uploading an existing file**. Drag in everything from this folder, including the `vendor` folder, and click **Commit changes**.
3. Go to **Settings > Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick the `main` branch and the `/ (root)` folder, and click **Save**.
4. After a minute or two, your timer is live at `https://YOUR-GITHUB-NAME.github.io/time-out-timer/`.

If you skipped step 3 before uploading, you can edit `config.js` right on GitHub: open the file, click the pencil icon, paste, and commit.

## 5. Set up your devices

1. Open your link on your phone and tap **Create our family timer**. This makes your secret family code and opens the remote.
2. Under **Setup**, choose **Kid screen** and scan the QR code with the tablet's camera.
3. Choose **Another parent** and scan the QR code with the other parent's phone.
4. On each device, use **Add to Home Screen** from the browser's share menu so it opens with one tap.
5. Tap the kid screen once so it's allowed to play sounds.

## How the security works

- Your timer lives at a secret 20-character family code that's built into your links and QR codes. Without it, nobody can see or change your timer, and the rules stop anyone from listing timers.
- The settings in `config.js` are not secret. Firebase web settings are meant to be public, and the rules in `firestore.rules` decide what anyone can do.
- Treat your links like a house key: anyone who has one can add time.
- To start fresh with a new code, clear the site's data in the browser and tap **Create our family timer** again.

## Without Firebase

If `config.js` is left as `null`, the page still works on a single device: you tap the buttons and watch the circles on the same screen.

## Costs

Firebase's free Spark plan covers this many times over. Each tap is one database write, and the free plan allows thousands a day. GitHub Pages is free for public repositories.
