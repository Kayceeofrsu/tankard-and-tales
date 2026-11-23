# Demo video script — Tankard & Tales

Target length: **2–3 minutes**. Record at 1080p, browser zoom ~110%.
You need: the deployed realm open in gnoweb (testnet), and two funded
testnet accounts in gnokey or the wallet UI — call them **Poster** and
**Adventurer**. Do a full practice run first so the live take is smooth;
testnet calls take a few seconds each.

Narration lines are suggestions — speak them in your own words.

| # | Shot | Action | Say / show |
|---|---|---|---|
| 1 | gnoweb home of the realm (`Render("")`) | Slow scroll from the tavern header through the stats and links | "This is Tankard & Tales — a quest board and guestbook that lives entirely on Gno.land. No backend, no database: one realm holds everything." |
| 2 | Home page, "Pull up a stool" links | Click **Sign the guestbook** | "First, the guestbook — the simplest possible on-chain interaction." |
| 3 | Call form → confirmation | Sign as Poster: name `Kaycee`, message `First time here — lovely tavern.` Submit, wait for success | "One transaction and my name is in the book — stored in the realm, rendered straight from chain state." |
| 4 | Guestbook page (`:guestbook`) | Refresh, show the new signature | Show the entry on the page. |
| 5 | Home → **Post a quest** | Post: title `Fetch the golden tankard`, details `It is in the cellar. Mind the gnome.`, tip `5000`, attach `5000ugnot` with the call | "Now the real part. I post a quest with a 5,000 ugnot tip. The coins don't go to any person — the realm itself holds them in escrow. The realm checks that the amount I sent matches the tip exactly." |
| 6 | Quest board (`:quests`) + quest detail (`:quests/{id}`) | Open the new quest; point at Status OPEN, tip "in escrow", and the escrow total on the home page | "The quest is live and the escrow counter on the home page went up by exactly the tip." |
| 7 | Switch to **Adventurer** account | Open the quest, click **Claim this quest**, submit | "A second account — a stranger — claims the quest. Note the poster can't claim their own quest; the realm forbids it." |
| 8 | Quest detail | Refresh: Status CLAIMED, claimer shown | Show the state change. |
| 9 | Switch back to **Poster** | Click **mark it complete**, submit | "The work's done, so the poster confirms — and in the same transaction the realm pays the escrowed tip to the adventurer." |
| 10 | Adventurer's balance + quest detail + home stats | Show balance before/after if visible; quest COMPLETED; escrow total back down | "Escrow back to where it started, tip in the adventurer's pocket. Nobody had to trust anybody." |
| 11 | Regulars page (`:regulars`) | Show the leaderboard: adventurer with 1 quest done, 5,000 earned | "And it all feeds the regulars board — quests done, tips earned. That's the retention loop." |
| 12 | Quick code shot (GitHub repo) | Scroll `quests.gno` — the `PostQuest` payment check and `CompleteQuest` — then the test files | "The code is public: the payment verification follows Gno's upstream security pattern, all user text is sanitized before rendering, and the whole lifecycle is covered by unit tests." |
| 13 | Closing frame: home page | — | "Tankard & Tales: a tiny tavern with a real economy, running on Gno.land. Come sign the guestbook." |

## Checklist before recording

- [ ] Realm deployed on the testnet and `Render("")` loads in gnoweb
- [ ] Both accounts funded from the faucet (Poster needs enough for a
      5,000 ugnot tip + gas; Adventurer just needs gas money)
- [ ] One practice run completed end-to-end (guestbook entries from the
      practice run are fine to leave — a tavern with a few signatures
      looks lived-in)
- [ ] Browser bookmarks ready in order: home, guestbook, quests, regulars,
      repo
- [ ] Tx hashes from the live take noted down (nice for the submission's
      "proof it works" links)
