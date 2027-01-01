# Navmi Pure Veg — Website Demo

Premium restaurant website demo with replicated facade-sign logo, searchable menu, ordering cart, WhatsApp order handoff, table/party enquiries and a private owner admin.

**Status: pitch-ready demo, not a live client website.** Built from the restaurant's public Google listing (Navmi Pure Veg, Telco Road, Chinchwad, Pune) to show the owner what their own website could do. Menu prices, offers and charges are labelled demo/sample until the owner confirms them. No customer data belongs in this repository.

## What this is, and why

The restaurant has thousands of Google reviews but no website link on its Google listing — orders and bookings happen only by phone and aggregators, who own the customer and take commission. This demo shows the direct alternative: customers find the menu, order, book a table or enquire about a party on the restaurant's own site, and the owner manages everything from a private admin without calling a developer for every price change.

## Annotated views

Each view is an annotated diagram of the actual screen (what / why), so this README explains itself without opening the site. Diagrams are used in-repo because they render reliably on GitHub.

### Premium homepage and replicated logo

![Homepage — annotated diagram](docs/images/navmi-pure-veg-website-demo-1.svg)

- **What you see:** Deep-green/ivory/brass hero, thali imagery, live open-now status, honest Google rating
- **Logo:** Redrawn as clean vector from the real facade sign — green hand-lettered "Navmi", tall sweeping pink "v", blue-and-pink arcs above, spaced red "PURE VEG" — used in header, hero, footer and admin, never a pasted photo
- **Why it matters:** First impression must feel like the real, premium restaurant, not a template

### Menu with Add buttons

![Menu — annotated diagram](docs/images/navmi-pure-veg-website-demo-2.svg)

- **What you see:** Searchable/filterable menu, dotted-leader prices, Add + quantity steppers on every dish
- **Why it matters:** A visitor who wants to order never hits a dead end

### Cart and checkout

![Cart — annotated diagram](docs/images/navmi-pure-veg-website-demo-3.svg)

- **What you see:** Sticky cart bar, cart drawer, delivery / pickup / dine-in (table number), name/phone/address, subtotal + GST + packing + delivery + total
- **Why it matters:** Full price clarity before placing the order; sample charges are labelled for owner confirmation

### WhatsApp order handoff

![WhatsApp order — annotated diagram](docs/images/navmi-pure-veg-website-demo-4.svg)

- **What you see:** Order confirmation with one-tap "Send order on WhatsApp" to the restaurant number
- **Why it matters:** The order reaches the restaurant in the app staff already use — no new system to learn, no aggregator commission

### Owner admin

![Owner admin — annotated diagram](docs/images/navmi-pure-veg-website-demo-5.svg)

- **What you see:** Private owner-only admin — Orders with status workflow, enquiries, menu/prices/availability, offers, timings, phone, ordering pause
- **Why it matters:** Admin is the backbone: every edit reflects on the public site and cart immediately

## Features

- Public site: premium deep-green/ivory/brass design, Cormorant Garamond + Jost typography, slim sticky header, replicated vector logo, hero with live open-now status and honest rating (3.9 from 5,668 Google reviews at build time), popular dishes, about, sample offers, directions/map and Google listing links, FAQ, English/Hindi/Marathi toggle, mobile Call/WhatsApp/Menu bar, responsive on phone/tablet/desktop.
- Menu: 19 dishes from the public listing with prices, search and category filters; dishes priced "₹309+" are flagged as starting prices in menu, cart, confirmation, admin and WhatsApp text.
- Ordering: Add/quantity steppers on popular dishes and full menu, sticky cart bar, cart drawer with delivery/pickup/dine-in, totals with sample GST 5%, packing ₹20, delivery ₹40 (owner confirms/edits in admin), placed orders saved to owner admin, one-tap WhatsApp order message to the restaurant number, no online-payment promise — pay at restaurant or on delivery after confirmation.
- Enquiries: table booking and party/private-dining enquiry forms saved for the owner with status workflow.
- Private owner admin (owner account only, server-side gated): Orders tab, enquiries, menu items/prices/availability, offers, timings, phone number, ordering pause switch; admin edits reflect on the public menu and cart.
- Pitch section for the owner: missing website link on Google, self-management, ~₹10,000 founding price, honest running costs, WhatsApp automation as a paid add-on — clearly labelled demo pending owner approval.

## How it flows

- Customer: open site -> see logo/menu/open status -> Add dishes -> cart -> delivery/pickup/dine-in -> place order -> send same order on WhatsApp -> pay at restaurant/on delivery.
- Owner: open admin -> see new orders/enquiries -> update status -> edit menu/offers/timings -> public site updates immediately.
- Pitch: show demo on phone in a quiet weekday window -> owner confirms menu/charges/details -> 50% advance -> real site with domain in owner's name.

## Implementation notes

- Hosted as a full-stack Space (web app with server actions + database). This repository is a documentation snapshot: the Space source is not exportable to a single file, so no source code is claimed here. Declared actions and data model are listed in docs/IMPLEMENTATION.md so the system can be rebuilt faithfully.
- Public reads are separate from owner-only mutations; every admin read/write enforces owner identity server-side. Order totals are computed server-side from stored menu prices, not trusted from the browser.
- Messaging model: customer-initiated WhatsApp deep link by default (free); fully automatic sending needs WhatsApp Business API with per-message cost paid directly by the client — never promise unlimited free automation.

See [docs/IMPLEMENTATION.md](docs/IMPLEMENTATION.md) for build/data/action notes and [docs/FEATURES.md](docs/FEATURES.md) for the full feature checklist.

## Honest limits

- Demo/sample data only where labelled; no fake client claim, ratings, reviews, revenue or production claims. The restaurant has not approved this demo yet.
- No secrets, personal contact details or customer/order data in this repository.
- Running costs (domain, hosting, WhatsApp/SMS per-message) are paid directly by the client in the client's name; setup/support is charged separately.
- Fully automatic WhatsApp sending is a paid add-on with per-message cost, never unlimited free automation. No native app promise inside a ~₹10,000 package; a PWA/home-screen install comes first.

## Roadmap

- Owner review of demo, logo and ordering flow; confirm real menu, prices, charges, timings, photos and WhatsApp number.
- Domain + hosting in owner's name; add website link to Google Business Profile; genuine reviews only.
- Owner smoke test: place a full test order and confirm it appears in admin Orders.
- Optional later: WhatsApp API confirmations, online payment, PWA install — each priced honestly as an add-on.
