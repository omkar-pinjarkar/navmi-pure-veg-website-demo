# Navmi Pure Veg Website Demo — Implementation Notes

## What this repository is
Documentation snapshot of a full-stack Space (hosted web app with server actions + database). The Space source is not exportable to a single file, so this repo documents the system faithfully instead of claiming source code. Rebuild from the data model, actions and flows below.

## Stack shape
- Responsive web frontend (phone / tablet / desktop), premium design system: deep green, ivory, brass; Cormorant Garamond display + Jost UI type; letterspaced navigation; dotted-leader menu; subtle hover/entrance micro-interactions.
- Server actions + database for menu, offers, settings, enquiries and orders.
- Logo redrawn as vector strokes from real facade-sign photos found in listing images (night neon, daytime gable, interior sign); a different similarly-named restaurant was excluded during research. Footer keeps owner-approval-pending note.

## Data model
- `menu_items` — name, category, price, starting-price flag, availability, popular flag, description/photo reference.
- `offers` — title, details, validity/sample labelling.
- `settings` — restaurant name, phone/WhatsApp number, timings, address, ordering paused flag, sample charge values (GST %, packing, delivery).
- `enquiries` — type (table / party), name, phone, date/time, guests, notes, status.
- `orders` + `order_items` — customer name/phone/address, order type (delivery/pickup/dine-in + table number), itemised lines with price snapshot, subtotal, GST, packing, delivery, total, status, timestamps.

## Actions (declared)
- Public: get site content (menu, offers, settings, open-now status), submit enquiry, submit order (server computes totals from stored prices; starting-price flag carried through), build WhatsApp order message link.
- Owner-only (server-side owner check on every call): list/update orders, list/update enquiries, CRUD menu items/offers, update settings/timings/phone/charges, pause ordering.
- Non-owner admin access is rejected server-side and the UI shows a private gate.

## Ordering flow
1. Customer adds dishes (steppers), sticky cart bar shows count + subtotal.
2. Cart drawer: order type, details, itemised totals with sample-charge note.
3. Place order: server validates items/availability, snapshots prices, computes GST/packing/delivery, saves order.
4. Confirmation shows order number, no-online-payment note, and WhatsApp button with prefilled order text to the restaurant number.
5. Owner sees the order in admin Orders and moves status; menu/price/availability edits reflect publicly at once.

## Verification done at build time
- Audit passed desktop + mobile, no overflow or console errors.
- Probe drove Add -> stepper -> sticky cart -> drawer totals -> place order -> confirmation with WhatsApp button; server order action invoked directly and totals checked.
- Owner-admin Orders UI follows the verified admin pattern; non-owner rejection confirmed. Owner smoke test with a real test order is still the final proof before pitching.

## Cost / messaging honesty
- Default WhatsApp handoff is a free customer-initiated deep link.
- Fully automatic WhatsApp sending requires WhatsApp Business API, per-message cost paid directly by the client; never promise unlimited free automation.
- Domain/hosting/running costs are paid by the client in the client's name; setup/support charged separately (~₹10,000 founding pitch, 50% advance).
