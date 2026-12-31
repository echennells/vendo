# Spiro vending machine: notes for the help page

Spiro is the vending machine at DCTRL. It sells Bitcoin hardware and collectibles, and it only takes Bitcoin over the Lightning Network: no cash, no cards. Its screen now teaches the basics (how to pick an item, that you pay with a Lightning wallet, and what to do if something goes wrong), but a 3.5-inch screen can only say so much. So every customer-facing screen except the payment screen carries a small QR code labelled **NEED HELP? SCAN THIS**, and it opens **https://yvrbtclabs.dev/spiro**. This document is for the people building that page.

Picture who arrives there: someone standing at the machine, phone in hand, who just pointed their camera at the screen. Many have never paid with Bitcoin. Some are stuck mid-purchase, and some have paid and didn't get their item. The page has to load fast on mobile data, work without an account or cookie banner, and answer the urgent questions in the first screenful. Everything else can sit below.

The address is printed into the machine's screen, so it must keep working exactly as encoded: `https://yvrbtclabs.dev/spiro`, all lowercase, no trailing slash. It's worth making `/spiro/` work too.

## How a purchase works

1. **Start screen.** It says *PAY WITH BITCOIN LIGHTNING / NO CASH OR CARDS* and lists four steps: key in a slot, tap BUY, scan the QR with any Bitcoin Lightning wallet, take your item from below. ([01](screenshots/01-start.png))
2. **Pick a slot on the keypad:** a letter, then a number. The slots are A1–A3, B1–B3 and C1–C6. After the letter, the screen shows which numbers are valid; a slot that doesn't exist shows *NO SUCH SLOT*. ([02](screenshots/02-letter-pressed.png), [03](screenshots/03-no-such-slot.png))
3. **Product page.** It shows the name, description, price, stock and a big **BUY** button on the touchscreen. Most items are priced in Canadian dollars; a few collectibles are priced directly in sats (21 000 sats). ([04](screenshots/04-product-cad.png), [05](screenshots/05-product-sats.png))
4. **Payment screen.** It shows a Lightning invoice as a QR code. For CAD items it also shows the amount in sats at the current exchange rate. The customer scans it with any Lightning wallet and pays. The invoice is valid for **10 minutes**, and a *PAY WITHIN m:ss* countdown turns yellow in the last minute. ([06](screenshots/06-pay-cad.png), [07](screenshots/07-pay-sats-last-minute.png))
5. **Paid.** As soon as the payment arrives the machine vends: *PAID! VENDING … TAKE YOUR ITEM FROM THE TRAY BELOW.* ([08](screenshots/08-paid.png))

The payment screen deliberately has no help QR, so nobody scans the wrong code.

## When something goes wrong

| Screen | What happened | What the page should tell them |
|---|---|---|
| **SORRY! Your payment went through but the item did not drop** ([09](screenshots/09-item-did-not-drop.png)) | They paid, the motor didn't deliver. The screen shows the slot and a 6-character **REF** code for 2 minutes. | The most important section. Tell them to write down or photograph the slot and REF, and how to reach a person and get a refund or their item. The REF is the end of the purchase ID the machine records with each failed vend, so whoever handles it can find the payment. |
| **TIME RAN OUT** ([10](screenshots/10-time-ran-out.png)) | The 10-minute invoice expired before payment. An expired invoice can't be paid. | Start again from the keypad. If their wallet shows a payment anyway, use the same contact route as above. |
| **PAYMENTS ARE OFFLINE** ([11](screenshots/11-payments-offline.png)) | The machine can't create invoices right now. Nothing was charged. | Try again in a few minutes. Say who to tell if it stays down. |
| **SOLD OUT** ([12](screenshots/12-sold-out.png)) | That slot is empty. | Pick another slot. |

## What the page needs

- **How to pay, for first-timers.** A Lightning wallet is needed; a Bitcoin on-chain address or a bank card won't work. Suggest two or three beginner wallets that work in Canada and that you've tested paying an invoice from, plus a one-line "install, add funds, scan, confirm" walkthrough.
- **Prices.** Shown in CAD and charged in sats at the rate when they tap BUY, or priced directly in sats for some collectibles.
- **Item didn't drop.** A clear contact route (whatever DCTRL actually monitors) and what to include: slot, REF code, time, and ideally a screenshot of the payment in their wallet. Say how refunds are made, for example back over Lightning.
- **Who runs the machine** and where it is, so people know it's legitimate.
- Optional: what's in each slot, and a short "what is Lightning" explainer below the urgent parts.

**Decisions needed before launch:** the contact route for failed vends, who handles refunds and how fast, and which wallets to recommend.

## About the screenshots

The images in [`screenshots/`](screenshots/) are 640×960 (2× the screen's 320×480). They were rendered from the exact code now running on the machine (deployed 30 December 2026), and `00-live-capture.png` was captured from the machine's display. The payment QR codes in the screenshots are dummies and can't be paid. The help QR in them is real and points to `https://yvrbtclabs.dev/spiro`.
