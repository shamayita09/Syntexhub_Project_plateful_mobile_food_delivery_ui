# Plateful: Mobile Food Delivery App UI

A mobile food delivery app design with a clickable prototype. It covers onboarding, restaurant discovery, menu, cart, checkout and order confirmation.

**Open the prototype:** download the repo and open `index.html` in a browser (no install, no internet needed). On desktop it shows as a phone-sized frame.

## What is included

| File / folder | What it is |
|---|---|
| `index.html` | Clickable prototype with navigation and micro-interactions |
| `design-system.html` | Design tokens (color, type, spacing, radius) and component library |
| `assets/screens/` | PNG exports of all 8 screens (`01`–`08`), plus the original UX Pilot exports (`old-uxpilot-*`) |
| `assets/logo/` | Logo and app icon (SVG) |
| `assets/source/` | Original UX Pilot PDF export |

## Screens and flow

Onboarding (3 steps) → Home / restaurant list → Menu → Cart → Checkout → Order placed

Every screen has a clear way back, and a skip or log-in option is always available during onboarding.

## UX rationale

**1. Short path to an order.** Home to order placed takes five screens: pick a restaurant, add dishes, review the cart, confirm, done. Each screen has one primary action, shown as a large orange button, so users never have to guess what to tap next.

**2. Browse first, sign up later.** Onboarding is three short screens, each explaining one benefit (discovery, tracking, savings). "Skip" and "Log in" are always visible, so returning users are not slowed down.

**3. Scannable restaurant cards.** Rating, delivery time and delivery fee appear on every card in the same order, so users can compare restaurants at a glance. The cuisine chips and search box narrow the list without changing screens.

**4. The menu keeps the cart in view.** Items show a price and an Add button. After adding, the button turns into a quantity stepper, so quantity can be changed without opening the cart. A "View cart" bar with the item count and total stays at the bottom, so the user always knows what they will pay.

**5. No price surprises.** The cart and checkout show subtotal, delivery fee, service fee, discount, tip and total as separate lines. The "Free delivery on orders over ₹500" message is applied automatically, and a green tag explains why the delivery fee is ₹0. The total is repeated on the button ("Checkout · ₹1,242"), so the cost is visible when the user commits.

**6. Familiar choices, low effort.** Delivery time, payment method and tip use the same selectable card pattern with an orange outline for the selected option. The tip has quick presets (₹0, ₹20, ₹50, 15%), so users do not have to type anything.

**7. Feedback for every action.** Micro-interactions confirm what changed:
- buttons shrink slightly when pressed
- the cart count bumps when an item is added
- the heart fills and a short toast confirms saving
- screens slide in the direction of travel
- the order-placed tick pops in and a progress bar starts
- animation is turned off for users who set "reduce motion" on their device

## Visual language

- **Color:** a cream background keeps the screens warm and food-friendly. Orange is used only for actions and selected states. Green is reserved for ratings and savings. Dark ink is used for text and the cart bar.
- **Type:** Inter (with system fallbacks), in a small set of sizes.
- **Shape and spacing:** 20px screen margins, 8px spacing steps, and three corner radii (small, medium, large) plus fully rounded chips.
- **Components:** buttons, icon buttons, chips, pills, quantity stepper, restaurant card, selectable option, progress dots and bottom navigation, all documented in `design-system.html`.

## Notes

- Food images are shown as emoji placeholders so the prototype works offline. The original UX Pilot screens in `assets/` use food photography.
- Only Nonna's Kitchen has a full menu. The other restaurants are shown in the list only.
- The promo code `PLATE10` gives 10% off in the prototype.
- Search, Saved and Profile in the bottom nav are not built; they show a short message.

## Tools

Screens designed in UX Pilot. The prototype and design system are written in plain HTML, CSS and JavaScript, built with the help of Claude.

## Author

Shamayita Ghosh
Future Institute of Engineering and Management
Internship task: Mobile food-delivery app ui


