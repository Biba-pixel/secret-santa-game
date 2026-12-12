# Who's my Santa? — setup (about 15 minutes)

The game is one file, `index.html`. The laptop on the big screen opens it normally; phones open it through the QR code. A free Firebase Realtime Database keeps the big screen and the phones in sync. Guests don't need an account.

## 0. Try it first (no setup)
Open `index.html` in Chrome. It runs in **demo mode**: click "open a test phone in a new tab" a few times to play a round on one computer.

## 1. Create the Firebase database (free)
1. Go to https://console.firebase.google.com → **Add project** (you can turn Analytics off).
2. Left menu → **Build → Realtime Database → Create database**. Pick a location (e.g. europe-west1) → **Start in test mode**.
3. Open the **Rules** tab, replace everything with this and click **Publish**:
   ```json
   {
     "rules": {
       "games": { "$code": { ".read": true, ".write": true } }
     }
   }
   ```
4. Copy the database address shown at the top of the **Data** tab (it ends in `firebasedatabase.app`).

## 2. Paste the address
Open `index.html` in a text editor. Near the top, set
`window.FIREBASE_CONFIG = { databaseURL: "https://...firebasedatabase.app" };`
(Nothing else is needed. This copy is already set up for the `secret-santa-game` database.)

## 3. Put it online (phones need a real https link)
Any static host works. Two easy ones:
- **GitHub Pages:** new public repo → upload `index.html` → Settings → Pages → Deploy from branch `main` → your link is `https://<user>.github.io/<repo>/`.
- **Netlify Drop:** https://app.netlify.com/drop → drag the folder in.
(Azure Static Web Apps works too.)

## 4. Before the party
- Open your link on the laptop → paste the guest list (one name per line) → **Save names**.
- Test with 2–3 phones. Then click **New game** (tap twice) to start fresh; the guest list is kept.
- Laptop: Chrome, full screen (F11), sound on.

## On the night
1. Everyone scans, picks their name, then picks who **they** are Secret Santa for. Names turn green on the screen when ready.
2. **Start the game** → pick the first detective. They stand up.
3. They ask a yes/no question out loud (you can type it so it shows on screen and phones) → **Open answers**.
4. Everyone answers on their phone. **Lock answers** → everyone whose answer differs from the real Santa's is knocked out. The screen only shows the number left, never names.
5. Repeat until 1 is left → the detective points at someone → **Reveal the Santa**.
6. **Next round** highlights the Santa who was just revealed, so the chain continues.
7. At the end: **End game & show awards** (Master of Disguise, Sharpest Detective).

Keyboard: **Space** = the yellow button, **Enter** = open answers after typing a question. **Undo** reverses a lock pressed too early.

## Pace for ~30 people in 50 minutes
Each good question halves the room, so 30 players need about 5 questions per round. Keep each round under 2 minutes:
- Ask questions that split the room roughly in half ("Do you have a sibling?", "Were you born in winter?"), not rare ones.
- When 2–3 are left, press **Reveal now** and let the detective guess.

## Good to know
- Someone who doesn't answer before you lock is knocked out (so the game never stalls).
- Phones that join after a round starts watch that round and play in the next.
- If two phones claim the same person, or the Santa's phone hasn't checked in, a yellow note appears on the big screen.
- Phones vibrate when knocked out (Android). iPhones can't vibrate from a web page, so they show a full red screen instead.
- Firebase's free plan allows 100 phones connected at once, which is plenty.
