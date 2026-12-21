# Scan & Supper — Restaurant QR Menu Platform (demo)

QR-code photo menus for restaurants in Dublin and across Ireland. Diners scan the
table QR, see what each dish actually looks like, read reviews, check allergens,
then order from their phone or call the waiter with one tap.

**Who pays:** the restaurant owner, one monthly subscription (€29 / €59 / €99).
**Customers are always free** — scanning, browsing, ordering, reviewing, calling
the waiter and joining loyalty cost diners nothing.

## Live demo

Once this folder is copied into the `sherazhussain546.github.io` repo, the demo
lives at:

https://sherazhussain546.github.io/samples/restaurant-qr-menu-platform/

To publish: copy the `samples/` folder from this export into the root of that
repo and push. No build step — `index.html` plus the `assets/` dish photos are
all GitHub Pages needs.

## What's in this static demo

- Landing page with the owner-pays / customers-free pitch
- Sample restaurant menu ("The Liffey Kitchen", clearly labelled sample) with
  dish photos, prices, allergens and sample ratings
- Working basket + send-order interaction and call-the-waiter button
- Optional loyalty programme explainer (stamps, points, repeat-customer offers)
- Monthly subscription plans for owners

## The full app

The complete product (built as a Muse web artifact) adds:

- Restaurant signup with plan choice and a hashed owner PIN (demo checkout —
  no real payment taken yet)
- Menu builder: dishes with photo upload or stock visuals, price, description,
  allergens, availability
- Per-restaurant, per-table QR code generation with downloadable print cards
  and menu codes
- Customer scan view: search, categories, dish reviews/ratings, cart/order,
  call-the-waiter with a reason
- Owner dashboard (PIN-unlocked): live orders by table, waiter calls, menu
  editing, QR codes, subscription switching
- Optional loyalty: dashboard toggle, stamps + points, rewards, repeat-customer
  offers, member list and reward redemption

Sample restaurant demo PIN in the full app: `123456` (sample data only — real
restaurants set their own PIN at signup; PINs are stored hashed with lockout
after repeated wrong attempts).
