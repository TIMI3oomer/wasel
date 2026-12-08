# 📦 Wasel (واصل): order book for Instagram & WhatsApp stores

**Wasel** is an Arabic-first order manager for small online shops that sell on Instagram and WhatsApp with **cash on delivery**. It puts every order, confirmation, courier and shekel on one screen, so fewer parcels come back and no courier cash goes missing.

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![RTL](https://img.shields.io/badge/Arabic-RTL_first-16233B)
![Status](https://img.shields.io/badge/status-prototype-E8A33D)

**[Live demo](https://timi3oomer.github.io/wasel/)**: open it, then *الإعدادات → تعبئة بيانات تجريبية* to load sample data.

## The problem

In Palestine, PayPal, Stripe and similar gateways are unavailable, so most online shops sell through social media with cash on delivery. Couriers collect the money first and settle with the shop later, and across MENA, COD merchants report 25–35% of orders coming back undelivered. Most shops track all of this in notebooks and chat threads.

## Features (v1)

- Add an order in seconds: customer, phone, city, items, total, courier
- **One-tap WhatsApp confirmation** with an editable Arabic template, sent before shipping
- Status flow: New → Confirmed → With courier → Delivered / Returned
- **Courier cash tracker**: how much each delivery company owes you, with one tap to mark it settled
- **Risky-customer flag** for phone numbers with 2+ returns
- Dashboard: orders this month, delivery rate, cash waiting with couriers, orders waiting for confirmation
- CSV export (with Arabic BOM for Excel), works offline, data stays on the device

## Run it

No build step. Open `index.html` in a browser, or serve the folder with `npx serve .`.

## Roadmap

- [ ] v2: accounts + cloud sync (Supabase), staff access, shareable order-form link for customers
- [ ] Built-in return-policy & receipt generator (Decree 21/2025)
- [ ] Arabic AI assistant for Instagram DM replies
- [ ] Courier integrations

## Built by

[Omar Almuhtaseb](https://github.com/TIMI3oomer) · Arcform Studio · [Portfolio](https://timi3oomer.github.io)
