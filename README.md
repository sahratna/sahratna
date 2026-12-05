# سهرتنا — Sahratna

Free party games for friends. Everyone plays from their own phone in the browser, with no app to install.

**Games (9):** Trivia · True or False · Closest Number · Who Among Us · Who's the Liar (bluff) · Spy · Name-Animal-Plant-Thing · Charades · Mafia
**Question packs (15):** Geography, Capitals, Flags, Science, History, Syria & the Levant, TV series, Sports, Tech, Food, Misc, Riddles, Shami proverbs, Emoji guess, plus your own "أسئلة الشلة"
There's also a **"أسئلة الشلة"** button where friends write trivia questions about each other.

## Files
- `index.html`: the whole app
- `content_en.js`: English translations, matched to each Arabic question by its exact text. A new Arabic question without a translation shows in Arabic for English players.
- `content.js`: all questions (623 trivia questions tagged easy=1, medium=2, hard=3), spy places, prompts and charades words. Edit freely: each trivia line is [difficulty, question, correct answer, wrong, wrong, wrong].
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
4. Scoring is the same in every game: 10 points for a success, 5 for a bonus. Points from every game add up to the night's total in the lobby.

## Notes
- The host's phone runs the game logic, so it needs to stay open. If the host leaves, anyone can tap "خليني أنا المضيف" to take over.
- Rooms older than 2 days are deleted automatically when a new room is created.
- The rules are open, which is fine for friends. A technical friend could read secret roles from the database, though.
- To add questions, append lines to `content.js` (the first option is the correct one).

## Replays and no repeats
- At the end of every game the host can tap **العب نفس اللعبة مرة تانية** (same settings, new questions) or **اختار لعبة تانية** (back to the lobby).
- Each room remembers which questions, words and places it has already used, so nothing repeats. When a pack runs out, it reshuffles from the start and shows a short notice.

## Custom pack mix (trivia)
The host picks 1 to 10 packs for each trivia game. Questions are split evenly across the chosen packs (e.g. 15 questions from 3 packs = 5 from each), with difficulty mixed and no repeats in the room. The next game can use a completely different mix.

## Typed answers mode (trivia)
In trivia settings the host can choose **كتابة الجواب** instead of 4 choices. Players type their answer and can keep trying until they get it right or time runs out. Small spelling mistakes, ال, hamza forms, Arabic/English digits and short forms of long names are accepted. Points go by finishing order: 1st = 5 × number of players, then 5 less for each place (minimum 5). With 4 players: 20, 15, 10, 5.

## English / Arabic
Every player picks their own language with the **English / عربي** button (home screen, join screen and lobby). Arabic and English speakers can play in the same room: each phone shows the menus and questions in its own language. Typed answers are accepted in either language. The Shami proverbs pack and questions your group writes stay in Arabic. In Name-Animal-Plant-Thing, the host picks whether letters and categories are Arabic or English.

## Scores between rounds
After every question, each player sees their own place (e.g. "#7 of 15") plus the full scoreboard for everyone.
