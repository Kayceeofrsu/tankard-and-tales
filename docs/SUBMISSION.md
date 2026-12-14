# DoraHacks submission — filled in and ready to paste

Event: **Gnome Tavern Hackathon | Gno.land**
Submit at: https://dorahacks.io/hackathon/gnome-tavern (Submit Build)
Deadline: **December 18, 2026, 01:00 UTC**
Still needed before submitting: demo video URL. Deployment link and
public repo URL are filled in below; everything else is final.

---

## Project name

Tankard & Tales

## Tagline / short description (one line)

A tavern quest board & guestbook on Gno.land: post a quest with a GNOT tip
held in escrow by the realm, let a stranger claim and complete it, and the
realm pays them — trustlessly.

## Long description

Tankard & Tales is a tavern that lives entirely on Gno.land — one realm,
three AVL trees, no backend, no database, no admin keys.

**The guestbook** is the welcome mat: anyone can sign with a name and a
short message, and signing again updates your entry and counts another
visit. It is the simplest possible on-chain interaction, and it feeds the
tavern's sense of place.

**The quest board** is the heart of it — a working escrow market in
miniature. Post a quest with a tip in real testnet GNOT: the tip must be
attached to the call itself, the realm verifies the send envelope contains
exactly the declared amount, and the coins sit in the realm's own account
as escrow. Any other adventurer can claim the quest (never the poster —
the realm forbids paying yourself), do the work, and when the poster marks
it complete, the realm pays the tip to the claimer in the same transaction.
Posters can cancel unclaimed quests for a full refund; a claimed quest
can't be cancelled out from under its adventurer, who may instead abandon
it back to the board. A running escrow total on the home page always
equals the sum of tips on live quests.

**The regulars board** turns transactions into identity: quests posted,
quests completed, tips earned, guestbook visits — rendered as a ranked
leaderboard straight from chain state.

Everything is rendered for gnoweb by the realm itself (home, quest board,
quest detail, guestbook, regulars), with action links for every function.
All user-supplied text is sanitized with the upstream
`gno.land/p/nt/markdown/sanitize/v0` package before rendering, the payment
path follows Gno's documented security pattern for verifying inbound
coins, and the realm never reads wall-clock time, keeping every state
transition deterministic. The full lifecycle — posting, claiming,
abandoning, completing with payout, cancelling with refund, every
access-control rule, and the escrow accounting — is covered by a unit-test
suite that simulates real `ugnot` payments.

Tankard & Tales is deliberately small and complete: it demonstrates the
entire value loop of a dApp — deposit, escrow, work, settlement,
reputation — in one readable, tested realm that any visitor can try in
under a minute.

## Links (fill in at submit time)

- Deployment (gnoweb): https://onyx.testnets.gno.land/r/nym-kaycee042/tankardtales
  - Deployed on Onyx (onyx-1) 2026-11-23, addpkg tx
    `rjGnF+VtM1CZcHe6S7rSGhl7ZTPR+GP9L0IAhyYdYwA=` (height 1361003).
  - ✅ **ENABLED and verified live 2026-11-24 ~21:00 UTC** — GPAS passed
    the package (verdict 2026-11-24T16:59:04Z); gnoweb renders home,
    quest board, guestbook and regulars. First guestbook entry signed
    on-chain the same evening: `SignGuestbook` tx
    `e+xsDCLkW0ZIiDfXuj13eENHJ933KOZWaQy8vswUO6A=` (height 1385413,
    "Kaycee — First round at the Tankard — the tavern is open!").
    Status tracker:
    https://gpas.onyx.testnets.gno.land/?path=gno.land/r/nym-kaycee042/tankardtales
- Source code: https://github.com/Kayceeofrsu/tankard-and-tales
- Demo video: <PASTE VIDEO URL>

## Tech / tags

Gno, Gno.land, realm, escrow, gnoweb, AVL, smart contracts, Go

## Team

Solo builder: Kelechi Ogbonna (Kaycee) — DoraHacks `kaycee_of_web3`.
