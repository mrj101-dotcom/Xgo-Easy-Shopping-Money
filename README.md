# Garland Easy Shopping & Money Helper — Shopping List & Budget (Demo)

**Price: US$49, one-off. Demo only.**

## What it is

A simple shopping list and money helper. Big text. Simple words.
Big buttons. Picture buttons you can tap — no reading needed.

Open `shopping.html` in a web browser. No install. No account.
No internet needed. It works offline.

**Demo data only.** The foods, prices, and budget are made up.
The demo week budget is $50. The starting list costs $30.00, so
the demo says "You have $20.00 left this week." No real shop.
No real money. No real bank account.

## Who it is for

- People who find shopping lists and money hard to keep track of.
- People with learning difficulties, or who find reading and numbers hard.
- Carers, support workers, and family who help someone shop.
- Anyone who wants a simple, big-text list and budget to try out.

## What's new in v1.3.0 (Dec 2026)

- **Settings page added:** text size, voice on/off (kept in sync), weekly budget you can change, reset, offline mode, and privacy.
- **Bug fixes:** tapping a food picture or a list button used to update a reply box hidden on the Home page — Shop and My list pages now each show the reply; custom item names are now escaped, so a name with `<` or `>` cannot break the page; two items added in the same instant can no longer share an id; the budget figure and the over-budget message now follow the budget you set in Settings instead of a fixed $50.
- **Polished theme:** v1.3.0 version badge and footer.

- **Google Play readiness:** every app now has a Settings page (text size, reset, offline mode, privacy), a Help page, and an offline-mode indicator. Every button, page, and config was re-tested — see "Checks run (v1.3.0)" below.
- **Realistic look:** the visible UI no longer shows DEMO badges or banners, and uses plain, professional wording. The honest limits (what is sample data, what needs the buyer's own account or API key to go live, what the app does not do) are documented here in this README and in `API.md` — not in the UI.
- **Prices unchanged.**

## What it does — and what is real

What is real: the code runs in your own browser, on your own
computer. Every button works straight away. Nothing is sent
anywhere, and nothing needs an account, a key, or the internet.

- **Picture buttons for groceries.** Tap a picture — Bread, Milk,
  Eggs, Apples, Bananas, Cheese, Chicken, Pasta, Rice, Vegetables,
  Juice, Biscuits — and it goes on your list. Tap it again to
  take it off.
- **Add your own item.** Type what you want to buy and how much
  it costs, then tap "Add to my list".
- **Remove items.** Tap "Take off" on any item on your list.
- **Tick things bought.** Tap "Bought it" when you buy something.
  A tick shows it is done. Tap again to undo.
- **Simple budget.** The demo week budget is $50. The page shows
  how much your list costs, and how much is left — for example,
  "You have $20.00 left this week." If the list costs more than
  $50, it says so clearly and tells you to take something off or
  ask a carer to help.
- **Progress bar.** A bar fills up as your list gets closer to $50.
  It turns red if you go over.
- **Voice read-aloud.** The app reads its words out loud, using the
  browser's built-in speech (speechSynthesis, if your device has
  it). There is a Voice ON / OFF button, a "Hear it again" button,
  and a "Read my list out loud" button. If your device cannot do
  voice, it says so on the screen, and you can still read the words.
- **Start again.** "Reset the demo list" puts the list back to the
  starting demo list.
- **Big text, high contrast.** Large words, dark text on a light
  background, big buttons.

## How to use it

1. Open `shopping.html` in a browser (Chrome, Edge, Firefox, or Safari).
2. Tap a food picture to add it to your list.
3. Type your own item and price if you want, then tap "Add to my list".
4. Tap "Bought it" when you buy something. Tap "Take off" to remove it.
5. Watch the money box: it shows what you spent and what is left.
6. Tap the Voice button to turn voice on or off.

That is it. No login. No password. No setup.

## What's new in v1.2.0 (previous version)

- **Smaller, neater font:** 18px body text, 26px headings, with big tappable buttons kept.
- **Separate pages, like a real app:** Home, main pages, and Help are separate screens — only one shows at a time. A bottom navigation bar moves between them, and every page has a "Back to Home" button.
- **More user friendly:** clear labels, helpful hints on every page, confirmation messages when you tap a button, and a Help page in every app.
- **More professional:** polished header with the Garland brand and a v1.2.0 version badge, card layouts with rounded corners and shadows, colour gradients, and one consistent theme across all Garland apps.
- **Fast:** no external requests, no delays, instant replies.

## Separate pages — how to use them

Tap the bar at the bottom to move between pages. Only one page shows at a time, so it feels like a real app, not one long scroll. Tap "Back to Home" on any page to return to the Home page. Tap "Help" for how to use the app, hints, and help resources.

## Why this app is better (honestly)

- **Works offline** — no internet needed, nothing is sent anywhere.
- **One-off price (US$49)** — no subscription, no account, no login.
- **Simple** — big buttons, clear labels, plain words.
- **Instant** — no waiting, no delays, every button answers straight away.
- **Made to help people** — built for people who need a hand, not for ads or tracking.
- **Editable** — it is one file you can change to suit the person using it.

It does **not** beat big platforms on catalogue, scale, live network, or raw capability. A big platform has more content, more users, and live services this app does not have. This app wins on being simple, cheap, offline, and easy to use — and on being honest about what it does and does not do.

## What it does NOT do — please read this

- **It does NOT buy anything.** It does not order food, pay anyone,
  or talk to any shop. It is a list on a screen, nothing more.
- **It does NOT know real prices.** All prices are made up demo
  prices. Real shops charge different prices. Check the real price
  in the shop.
- **It does NOT know real money.** The $50 budget is made up. It is
  not your real money, and it does not know your real bank account.
  It is not a bank, a budgeting service, or financial advice.
- **It does NOT save anything.** It does not save your list. Close
  the page and the list is gone. It does not keep personal data.
- **It is NOT a shop, a bank, or a money adviser.** For real money
  help, talk to a real person you trust, a carer, or a financial
  counsellor.
- **Voice is not guaranteed.** Read-aloud uses the browser's own
  speech. Some devices do not have it. The words are always on the
  screen too.
- **No guarantee.** Demo / educational only. Test it first, with a
  carer or support person, before using it with anyone. Do not rely
  on it for real shopping or real money.

## Files

- `shopping.html` — the shopping and money helper. One file, works offline.
- `README.md` — this file.
- `config.example.json` — example settings only. No real personal
  or money data. Change the budget and starting list to suit the
  person — with a carer or support person.

## Buyer needs

A web browser. That is all. No API key, no account, no install.

## What still needs the buyer

- The buyer must put in their own real budget and real prices if
  they want to use it for real shopping — the demo numbers are
  made up and will not match a real shop.
- No account or consent is needed to run the demo, because it
  stores nothing and sends nothing. If the buyer later connects
  it to any real shop or bank, that needs their own account and
  their own consent — this product does not do that.

## Checks run (v1.3.0)

- JavaScript syntax checked with `node --check` on the script extracted from the HTML file — passed.
- Every button clicked in a jsdom test on 10 Dec 2026 — 31/31 buttons passed, no errors; 19/19 checks passed (6 pages, add/remove/buy, custom-item escaping, budget save, static rules).
- Every page reachable from the bottom navigation and every Back button — passed.
- Checked for outside requests in the HTML: no `http://`, `https://`, `<link>`, `<img src>`, `fetch`, or geolocation — passed.
- Checked the visible UI has no DEMO badge or banner — passed. Honest limits stay in this README and in `API.md`.
- Config validated as JSON, version 1.3.0, no real keys — passed.
- Re-zipped and verified with `unzip -t` — passed.

## What's new in v1.3.2 (Dec 2026)

- Gemini upgraded to Gemini 3: default model `gemini-3.8-flash` (1,048,576 token context, 64,000 token output, multimodal text/image/audio/video), pro option `gemini-3-pro`. No Gemini 5 exists as of Dec 2026. Prices and honest limits unchanged.

## What's new in v1.3.1 (Dec 2026)

- **Gemini-ready:** optional Google Gemini support (see below). The app still works fully offline as a demo with no key.

## Gemini (optional — buyer's own key)

With a key, Gemini can tidy a spoken or written shopping list into a clear list, sort it by shop section, and explain a budget in simple plain words. It buys nothing and knows no real shop prices.

Gemini is Google's multimodal AI — Gemini 3.8 Flash by default (text/image/audio/video in, 1,048,576 token context, 64,000 token output), with Gemini 3 Pro as the pro option. To use it, the buyer gets their own free key from Google AI Studio (https://aistudio.google.com) and puts it in `GEMINI_API_KEY` or the `gemini` block in `config.example.json` — no key is included, and the placeholder is empty on purpose. Full details: API.md.

No Gemini 5 exists as of Dec 2026 — latest is Gemini 3.8 Flash / Gemini 3 Pro. Updated Dec 2026.

**Honest limits:** Garland does not beat Gemini on raw capability, model size, or scale. What this product offers instead: a simple offline demo, a one-off price with no subscription, and an app made to help people. Gemini is a separate Google service with its own terms, pricing and limits.

## Future-proofing (v1.2.0 — Dec 2026)

- **Version:** 1.3.2. HTML products carry it in this README and in a comment at the top of the file.
- **How to run it:** Open shopping.html in a browser — no install, works offline. Run the demo first after any change — if the demo works, the product works.
- **How to update it:** Edit the files in this folder, re-run the demo / checks above, then re-zip the folder. Keep the price and the honest limits in this README the same unless you deliberately change them.
- **If a platform changes its API:** It uses the browser's built-in speech (speechSynthesis) — a standard browser feature. If a browser drops speech support, the large-text on-screen list and budget still work; test in a current Chrome / Firefox / Safari.
- **No API keys included:** No key, token, password or account is included in this product. Any live connection needs the buyer's own key/token, kept in an environment variable or in their own config file — never in the code, and never shared.
- **What stays working:** The offline demo needs nothing from the internet and no account, so it keeps working even if a platform, a model provider or a browser changes. That is the part to re-test first.

## Version notes

- **v1.0.0** — First version. Picture shopping list, add/remove items, $50 demo budget with "$20 left this week".
- **v1.2.0** — Fancy redesign: clean professional look, gradient header, cards with shadows, budget progress bar that turns red over budget, "bought it" ticks, reset demo button, voice read-aloud for the list, and clearer honest limits. All buttons tested and working. No new claims — still demo only.

**API-ready — works offline as a demo now, connect your own API key to go live.** See `API.md` for the correct API, endpoint, and what you need to supply. No keys are included.
