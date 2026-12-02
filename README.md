# سهرتنا — Sahratna

Free party games for friends. Everyone plays from their own phone in the browser, with no app to install.

**Games (9):** Trivia · True or False · Closest Number · Who Among Us · Who's the Liar (bluff) · Spy · Name-Animal-Plant-Thing · Charades · Mafia
**Question packs (15):** Geography, Capitals, Flags, Science, History, Syria & the Levant, TV series, Sports, Tech, Food, Misc, Riddles, Shami proverbs, Emoji guess, plus your own "أسئلة الشلة"
There's also a **"أسئلة الشلة"** button where friends write trivia questions about each other.

## Files
- `index.html`: the whole app
- `content.js`: all questions, spy places and "who among us" prompts. Edit freely.
- `config.js`: your Firebase settings
- `database.rules.json`: Realtime Database rules

## Try it right away (no setup)
If `config.js` is left as `null`, the app runs in **demo mode**. Open it in several browser tabs and each tab is a separate player. This only works on one device.

## Go live (≈10 minutes, free)
1. Go to https://console.firebase.google.com and create a project (Analytics isn't needed).
2. Go to **Build → Realtime Database → Create database**, pick a region (europe-west1 is closest), and start in **test mode**.
3. On the **Rules** tab, paste the contents of `database.rules.json` and click **Publish**.
4. Go to **Project settings → Your apps → Web (</>)** and register the app. Copy the `firebaseConfig` object into `config.js`, replacing `null`. Make sure it includes `databaseURL`.
5. Push the folder to a GitHub repo, for example `sahratna`, and turn on **Settings → Pages**. It'll be live at `taweltysy.com/sahratna`.

## How a night works
1. One person taps **افتح غرفة جديدة** and becomes the host 👑.
2. They share the 4-digit code, the link, WhatsApp or the QR code.
3. The host picks a game and everyone plays on their phone.
4. The overall leaderboard counts **🏆 wins** across the night, so every game counts equally.

## Notes
- The host's phone runs the game logic, so it needs to stay open. If the host leaves, anyone can tap "خليني أنا المضيف" to take over.
- Rooms older than 2 days are deleted automatically when a new room is created.
- The rules are open, which is fine for friends. A technical friend could read secret roles from the database, though.
- To add questions, append lines to `content.js` (the first option is the correct one).
