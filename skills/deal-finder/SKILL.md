---
name: deal-finder
description: Find the lowest prices, best deals, discounts, promo codes, and money-saving tricks for any product online or locally. Use whenever the user asks where to buy an item cheapest, wants to compare prices across multiple retailers, looks for discounts, coupons, student/member deals, second-hand/refurbished alternatives, or asks for a price comparison table.
---
# Deal Finder

A thorough price-comparison and deal-hunting workflow that searches multiple sources, uncovers discounts and buying tricks, and presents a structured comparison table with clear recommendations.

## When to Use

- The user asks where to buy a specific product (book, electronics, gear, software, subscription, etc.) at the lowest price.
- The user wants to compare prices across online stores, local retailers, or international sellers.
- The user asks for discounts, promo codes, cashback, student discounts, bundles, or tricks to get an item cheaper.
- The user wants to weigh new vs. second-hand, open-box, or refurbished options.

## Steps

### 1. Identify Product Identifiers and User Constraints
- Extract exact identifiers: brand, model number, edition, ISBN, size, color, or SKU so you compare identical items rather than outdated or wrong versions.
- Note the user's location (e.g., Belgium/EU) and currency, as shipping fees, VAT, and customs duties change the real total cost.
- Check if the user has a preference between new, refurbished, or used condition.

### 2. Search Broadly Across Multiple Source Types
Run multiple targeted searches using both `google_shopping.search` and `google.search` in parallel to cover different pricing channels:
- **Direct & Major Retailers:** Big-box stores, official brand stores, and major regional e-commerce sites (e.g., Bol.com, Amazon.com.be, Amazon.de, Amazon.nl, Fnac, Coolblue, Mediamarkt).
- **Specialist & Niche Stores:** Category-specific shops (e.g., academic bookshops, specialized gear shops, neighboring EU stores that ship affordably).
- **Price Aggregators & Deal Sites:** Regional price comparison engines (e.g., Tweakers Pricewatch, Idealo, Pepper/Dealabs) to spot historical lows and hidden merchants.
- **Second-Hand, Open-Box & Refurbished Markets:** Reputable resale platforms (e.g., AbeBooks, Vinted, 2dehands.be, Back Market, Amazon Warehouse/Second Chance, local student or community groups).

### 3. Hunt for Discounts and Money-Saving Tricks
Check for actionable ways to lower the effective checkout price:
- **Account & Loyalty Perks:** Newsletter signup vouchers (often 5-10% off), loyalty cards (e.g., Fnac card), or free-shipping thresholds.
- **Demographic & Academic Discounts:** Student, teacher, or institutional pricing (e.g., UNiDAYS, Student Beans, campus bookstores).
- **Cross-Border EU Shopping:** Compare neighboring country storefronts (such as `.de`, `.nl`, or `.fr` domains) where base prices or VAT rates are lower and shipping within the EU is cheap or free.
- **Timing & Cashback:** Active seasonal sales, bundle deals, or cashback portals.
- **Hidden Cost Check:** Always verify shipping fees, return policies, and potential customs/import handling fees (flagging non-EU sellers when the user is in the EU).

### 4. Build the Comparison Table
Present the findings in a clean Markdown table sorted from lowest to highest total estimated cost. Include columns for:
- **Seller / Platform** (with clickable markdown link to the product or search page)
- **Condition** (New, Used, Refurbished, Open-Box)
- **Base Price**
- **Shipping & Extra Costs** (note free shipping thresholds, import risks, or delivery time)
- **Discount / Trick** (applicable coupon, membership perk, or note)

### 5. Summarize Top Options
Below the table, provide 2 to 4 concise, actionable takeaways tailored to different priorities:
- **Cheapest Overall:** The absolute lowest total price (including used/refurbished if viable).
- **Cheapest Brand-New:** The best deal for a factory-new item.
- **Fastest / Easiest Local Option:** Best balance of price, speed, and easy local returns.
- **Extra Saving Tip:** Any specific coupon, cross-border trick, or local marketplace tip worth trying before buying.

## Gotchas

- **Do not ignore shipping and customs:** A low base price from a UK, US, or Chinese seller can become more expensive than a local store once shipping, VAT, and carrier customs clearance fees are added. Always factor in or explicitly warn about total landed cost.
- **Verify exact edition or model:** Books (different ISBNs/editions) and electronics (regional SKUs, storage sizes) often share similar names. Confirm the listing matches the exact version requested.
- **Avoid fabricated coupon codes:** Only mention promo codes, student discounts, or loyalty perks that are verified or standard policies for that retailer. Do not guess random coupon strings.
- **Always link sources:** Provide clean Markdown links (`[Store Name](URL)`) for every listed seller so the user can jump straight to the deal.
