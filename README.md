# Tankard & Tales

**A tavern quest board & guestbook that lives entirely on Gno.land.**

Post a quest with a tip, and the tip is locked in escrow by the realm itself.
Another adventurer claims the quest, does the work, and the moment you confirm
it, the realm pays them — no middleman, no honour system, just code keeping
the tavern honest. Sign the guestbook while you're here; regulars earn their
place on the leaderboard.

Built for the **Gnome Tavern Hackathon** on DoraHacks.

- Realm path: `gno.land/r/nym-kaycee042/tankardtales`
- Network: Gno.land testnet
- Language: Gno (interpreted Go for smart contracts)

---

## Why a tavern?

Every on-chain community starts the same way: strangers arrive, somebody
needs something done, somebody else could do it — and trust is the missing
ingredient. Tankard & Tales is that first room, as a realm:

- **The guestbook** is the low-friction hello. One call and you're a name on
  the wall.
- **The quest board** is a real escrow market in miniature. Tips are actual
  testnet GNOT (`ugnot`), attached to the call, verified by the realm, held
  in the realm's own account, and released only on the poster's confirmation
  (or refunded on cancellation). It demonstrates the complete value loop of
  a dApp — deposit, escrow, work, settlement — in one readable realm.
- **The regulars board** turns one-off interactions into an identity:
  quests posted, quests completed, tips earned.

## Features

| Feature | What it does |
|---|---|
| Guestbook | Sign with a display name and a short message; sign again to update it and add a visit. |
| Quest board | Post quests with a `ugnot` tip (min 1,000 ugnot = 0.001 GNOT), escrowed by the realm. |
| Claim / abandon | One claimer per quest; the claimer can release it back to the board. |
| Complete & pay | Poster confirms completion; the escrowed tip is paid to the claimer in the same transaction. |
| Cancel & refund | Poster can cancel an *unclaimed* quest and get the tip back. A claimed quest can't be cancelled from under its adventurer. |
| Regulars leaderboard | Per-address tallies — quests posted/done, tips earned, guestbook visits — rendered as a ranked board. |
| gnoweb UI | Full markdown rendering: home, quest board, quest detail, guestbook, regulars — with action links for every function. |

## How a quest flows

```
            PostQuest (tip attached & verified)
  (none) ───────────────────────────────► OPEN
                                           │  ▲
                              ClaimQuest   │  │ AbandonQuest
                                           ▼  │
                                        CLAIMED
                                           │
              CompleteQuest (poster only)  │     CancelQuest (poster only,
                                           ▼      from OPEN) ──► CANCELLED
                                       COMPLETED        (tip refunded)
                                  (tip paid to claimer)
```

Rules the realm enforces, always:

- A poster **cannot claim their own quest** (no paying yourself).
- Only the **poster** can complete or cancel a quest.
- Only the **claimer** can abandon a claimed quest.
- A quest's tip moves exactly once: to the claimer on completion, or back
  to the poster on cancellation. The realm tracks a running
  `escrowUgnot` total that always equals the sum of tips on live quests.

## Security notes

- **Payment verification** follows the upstream Gno pattern: `PostQuest`
  requires a direct user call (`cur.Previous().IsUserCall()`) and checks
  that the call's send envelope (`chain/runtime/unsafe.OriginSend()`)
  contains *exactly* the declared tip in `ugnot` — no more, no less, no
  other denoms. An intermediate or ephemeral realm cannot consume the
  envelope and spend the realm's balance.
- **Render safety:** all user-supplied text (names, titles, messages,
  quest details) passes through `gno.land/p/nt/markdown/sanitize/v0`
  (`InlineText` / `Block`) before it reaches the page, so a crafted title
  can't inject links or break the board's layout.
- **Deterministic by construction:** the realm never reads wall-clock
  time; quest ordering uses a monotonic sequence number.
- **No pointers escape:** realm state types are only exposed through
  narrow read functions returning plain values.

## Interacting with the tavern

### On gnoweb

Open the realm in any gnoweb frontend for the testnet
(`https://gno.land/r/nym-kaycee042/tankardtales` on a testnet-configured
instance) and use the action links on the page — sign the guestbook, post
a quest, claim one — each link opens the call form with the function
pre-selected.

### With gnokey

```sh
# Sign the guestbook
gnokey maketx call -pkgpath gno.land/r/nym-kaycee042/tankardtales \
  -func SignGuestbook -args "Kaycee" -args "First time here — lovely tavern." \
  -gas-fee 1000000ugnot -gas-wanted 2000000 -broadcast <account>

# Post a quest — the tip rides along with -send and must match the argument
gnokey maketx call -pkgpath gno.land/r/nym-kaycee042/tankardtales \
  -func PostQuest -args "Fetch the golden tankard" \
  -args "It is in the cellar. Mind the gnome." -args 5000 \
  -send 5000ugnot \
  -gas-fee 1000000ugnot -gas-wanted 3000000 -broadcast <account>

# Claim, complete, abandon, cancel
gnokey maketx call -pkgpath gno.land/r/nym-kaycee042/tankardtales -func ClaimQuest    -args 1 ...
gnokey maketx call -pkgpath gno.land/r/nym-kaycee042/tankardtales -func CompleteQuest -args 1 ...
gnokey maketx call -pkgpath gno.land/r/nym-kaycee042/tankardtales -func AbandonQuest  -args 1 ...
gnokey maketx call -pkgpath gno.land/r/nym-kaycee042/tankardtales -func CancelQuest   -args 1 ...
```

### Public functions

| Function | Kind | Description |
|---|---|---|
| `SignGuestbook(name, message)` | call | Sign or update your guestbook entry. |
| `PostQuest(title, details, tip)` | call | Post a quest; attach exactly `tip` ugnot. Returns the quest ID. |
| `ClaimQuest(id)` | call | Become the claimer of an open quest. |
| `AbandonQuest(id)` | call | Release a quest you claimed back to the board. |
| `CompleteQuest(id)` | call | Poster only: pay the escrowed tip to the claimer. |
| `CancelQuest(id)` | call | Poster only, unclaimed quests: refund the tip. |
| `GetQuest(id)` | query | One quest's public fields. |
| `GetGuest(addr)` / `GetRegular(addr)` | query | Guestbook entry / leaderboard tally. |
| `QuestCount()` / `OpenQuestCount()` / `GuestCount()` / `EscrowUgnot()` | query | Tavern statistics. |
| `Render(path)` | query | gnoweb pages: ``, `quests`, `quests/{id}`, `guestbook`, `regulars`. |

## Running the tests

The realm ships with a unit-test suite covering the guestbook, the full
quest lifecycle (including real simulated `ugnot` payments via
`testing.SetOriginSend` / `testing.IssueCoins`), every access-control
rule, escrow accounting, and render output/sanitization.

```sh
# with the gno CLI built from github.com/gnolang/gno
gno test ./r/tankardtales/...
```

## Deploying to the testnet

```sh
# 1. Build the tools (once)
git clone https://github.com/gnolang/gno && cd gno && make install

# 2. Create an account and fund it from the Gno.land testnet faucet
gnokey generate            # save the mnemonic somewhere safe, offline
gnokey add <account>       # then request testnet GNOT from the faucet

# 3. Deploy the realm (register a `nym-…` username first if the path
#    uses one — see r/sys/namereg/v0; deploy authority comes from it)
gnokey maketx addpkg -pkgpath gno.land/r/nym-kaycee042/tankardtales \
  -pkgdir ./r/tankardtales -max-deposit 10000000ugnot \
  -gas-fee 6000000ugnot -gas-wanted 60000000 -broadcast \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 <account>

# 4. On Onyx the package starts "inert" (parked): the GPAS approvals
#    oracle enables it automatically — track it at
#    https://gpas.onyx.testnets.gno.land/?path=gno.land/r/nym-kaycee042/tankardtales
# 5. Verify: open the realm in gnoweb and call Render("")
```

## Project layout

```
r/tankardtales/
  gnomod.toml        module path (must match the deploy path)
  tankard.gno        state, guestbook, regulars tallies
  quests.gno         quest lifecycle + escrow payments
  render.gno         gnoweb pages (mux router, sanitized output)
  tankard_test.gno   guestbook tests
  quests_test.gno    quest lifecycle, payment and escrow tests
  render_test.gno    render + sanitization tests
docs/
  DEMO-SCRIPT.md     scene-by-scene demo video script
  SUBMISSION.md      DoraHacks submission form, filled in and ready
```

## License

MIT — see [LICENSE](LICENSE).
