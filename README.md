# ❓ The Explanations

Round generator for conspiracy theorists. Deal three hands of cards. Build your theory.

> **▶️ Play it live:** click the **Pages** link in this repo's description — no install, no build, works in any modern browser.

A party round generator. Each round, you're dealt three hands of cards — **Situations**, **Explanations**, and **Highly Experimental Advice** — and you pick one from each to assemble an absurd conspiracy theory. Then you read it aloud and defend it.

## How to play

1. **Deal Hands** — you get 6 cards in each of three categories.
2. **Pick one from each:**
   - **The Situation** — the suspicious thing that's happening (*"The birds in my backyard have started forming geometric shapes..."*)
   - **The Explanation** — the truth behind it (*"It's because the pigeons are reporting back to the Pentagon."*)
   - **The Experimental Advice** — what to do about it (*"Wrap your head in tinfoil, but make sure the shiny side is facing outwards."*)
3. **Lock In Selection** — your three cards combine into a full conspiracy theory on the results screen.
4. **Read it aloud.** Defend it. See if the group buys it.
5. **Next Round / Reset** — deal a fresh set.

## Features

- **51 situations**, **50 explanations**, **50 pieces of advice** — enough variety that no two rounds land the same way
- **6-card hands** per category, so you have real choices each round
- **Blank cards (10% chance)** — sometimes you're dealt a blank card you can write your own text into, both at selection time and on the result screen
- **Unique draws per hand** — no card repeats within a hand (except blanks)
- **Shuffled hands** — blanks don't always land at the end
- **3-screen flow** — Start → Selection → Result, with a clean card-based UI
- **Editable blanks on the result screen** — if you picked a blank, you can fill it in after the fact
- **Offline-ready** — no network, no accounts, no dependencies; everything is client-side
- **Touch-friendly** — large tap targets, no zoom on double-tap

## Playing the hosted app

The app is deployed via **GitHub Pages**. The **Pages** link in the repo description opens the live version directly — nothing to download, nothing to configure.

- **Works fully offline** once loaded — it's a single self-contained HTML file with no external dependencies. No server, no accounts, no data leaves the device.
- **No state to lose** — every round is a fresh deal; closing the tab just means starting over.

### Files in this repo

| File | Purpose |
| --- | --- |
| `index.html` | The entire app — markup, styles, and logic (this is what GitHub Pages serves) |

That's it — a single file. No build step, no libraries, no assets.

## How it works

- **Data** lives in three arrays near the top of the `<script>`: `situations`, `explanations`, and `advice`. Add, remove, or rewrite entries there.
- **`generateHand(arr)`** builds a hand of 6 cards, drawing unique items (tracked via a `Set` of indices) and rolling a 10% blank chance per card.
- **`renderHand()`** shuffles the hand, renders each card, and wires up selection.
- **`selectCard()`** enforces one selection per category and enables the *Lock In* button once all three are chosen.
- **`confirmSelection()`** copies the chosen text onto the result screen and re-enables editing if the chosen card was a blank.
- **`resetGame()`** returns to the start screen for a fresh deal.

## Notes

- **Blanks are first-class.** If you pick a blank card, the result screen turns that card's text into an editable field so you can write your own conspiracy on the spot. If you don't touch it, it shows as `??? (Blank Card)`.
- **The footer** is a joke (*"Protect against bird surveillance. Do not read near microwaves."*) — not a real warning.
- **Content is deliberately absurd.** The situations and advice reference real conspiracy-theory tropes (birds aren't real, 5G, chemtrails, lizard people) as satire, not as claims.
- Styling lives in the `<style>` block in `<head>` (omitted from the redacted copy shared in chat, but present in the real file).
- **Deployment:** nothing to configure. Push to the default branch and GitHub Pages serves `index.html` from the repo root. The **Pages** link in the repo description is the canonical way to play.
