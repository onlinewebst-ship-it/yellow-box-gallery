# Yellow Box Gallery — design concept

Two linked pages, prepared by **Online Web Studio Ltd** for **Pat Hotson**, December 2026.
This is a design concept, not the live site. Nothing here is a quote.

- **Storefront** — `index.html` · the shop homepage
- **Selling system** — `channels.html` · the admin screen behind it: one stock record, pushed to the shop,
  eBay, Etsy and Vinted

Both pages are labelled *Concept · not the live site* and carry `noindex, nofollow`.

## The two ideas behind it

**1. A shop and a hire business are two different businesses.** Search demand exists for the shop —
"upcycled furniture" 2,900/mo at difficulty 18, "Hornsea pottery" 5,400/mo at difficulty 18 — and
essentially none for art hire ("art for hire" 10/mo, "art rental" 50/mo). So the shop is built for search;
the hire arm is built for referral, through stagers, office managers and the shared-office venue.

**2. One record, four channels.** Every object is entered once and that record is the truth. The shop, eBay
and Etsy are fed from it. Vinted is not, and the design says so instead of pretending otherwise.

## What each channel actually supports

| Channel | Route | Reality |
|---|---|---|
| Shop | WooCommerce | The master record. |
| eBay | Sell Inventory API, via a connector | Needs a developer account, business policies opted in, an inventory location and category mapping. Listings created by the API **cannot be edited in Seller Hub** — revisions go back through the API. This is why a connector plugin beats a hand-rolled integration. |
| Etsy | Open API v3, seller app | Approved in minutes for your own shop, no review queue. Shipping profiles must exist first. Listings renew every four months. |
| Vinted | Nothing public | The Pro Integrations API is **allowlisted only**, capped at 500 active items, aimed at volume sellers. There is no CSV import in the UK. So: prepared listing text, pasted by hand. About thirty seconds. |

## The constraint built into the design

**Cost is a required field before an item can be published.** Without a recorded purchase price the VAT
margin scheme is unusable, and HMRC's stated consequence is VAT on the **whole selling price** instead of
one-sixth of the margin. The stock book currently has `Source`, `Date acquired` and `Cost` marked TO CONFIRM
on every row, so the form enforces what the spreadsheet does not.

## Placeholders

Prices, the £59 ashtray and the stock figures come from the real stock book. All photographs are
**AI-generated illustrations** (FLUX, via Replicate), not photographs of real stock — generated to match the
shop's actual lines: Hornsea and studio ceramics, mid-century glass, an oak clock, a phrenology head, the
workbench, a staged room. Package prices are proposals.

---

Online Web Studio Ltd · trading as Grimsby Web · Grimsby, North East Lincolnshire
