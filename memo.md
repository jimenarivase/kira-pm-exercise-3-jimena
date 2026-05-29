# Kira Familia — The First USD Yield Account for Remittance Recipients

**Feature:** Kira Familia — a programmable USD account with 7% APY, delivered to the remittance recipient, not just the sender.

**Author:** Jimena Rivas
**Date:** May 29, 2026

---

## The Problem Nobody Is Solving

In 2024, Mexico received $64.7 billion in remittances — a record. 164.7 million transactions. Average transfer: $393.

Everyone in the industry celebrates this number. Nobody talks about what happens next.

Within 48 hours of arrival, 90%+ of that money is converted to pesos. Not because recipients want to — because they have no other option. No bank account in USD. No way to hold dollars. No yield. Just: dollars in, pesos out, inflation eats the rest.

A family in Oaxaca receiving $400/month from a relative in Los Angeles is effectively forced to convert at whatever the bank rate is that day, losing 3-5% immediately on top of the 4.47% average send cost. They never had a choice.

**The real cost of a remittance isn't the wire fee. It's the forced conversion.**

---

## The Feature: Kira Familia

A USD virtual account with 7% APY, created by the *sender* for the *recipient* — delivered as a simple link, no bank account required on the recipient's end.

**How it works:**
1. Sender in the US opens a Kira account (standard onboarding)
2. Sender creates a "Familia" account for their recipient — enters name, phone number, Mexico address
3. Kira issues a virtual USD account for the recipient, backed by stablecoins + US Treasury bills
4. Recipient gets a WhatsApp message with a link to access their balance
5. Recipient can: hold in USD (earning 7% APY), convert to pesos when they choose, or spend via a virtual card

**What makes this only possible at Kira:**
- Virtual USD accounts already exist in the product
- 7% APY on stablecoins is already live
- Cross-border rails already built
- KYB/KYC infrastructure handles recipient onboarding via lightweight verification_link flow

No legacy bank can do this. Wise can send money but can't offer yield to the recipient. Remitly delivers to cash pickup points. Only Kira has all three layers: rails + accounts + yield.

---

## Why This One — And What I Rejected

### Rejected: "Cheaper remittance fees"
The obvious play. Wise, Remitly, and a dozen others have been racing to zero on fees for a decade. The cost is already down to $4.47 per $100 from $12.69 in 1999. There's no moat here — it's a race to zero that Kira can't win on unit economics against incumbents with 10x the volume.

### Rejected: "B2B cross-border payments for SMEs"
Real problem, real market — but it's Kira's current core and doesn't stretch the product vision. The exercise asks for something that makes people say "I can't believe this didn't exist before." B2B rails are table stakes for a fintech infrastructure company.

### Why Kira Familia wins:
It's the only idea that:
1. Uses Kira's unique combination of assets (yield + accounts + rails)
2. Serves a market nobody else has reached (recipients, not senders)
3. Creates a moat through the relationship — once a family is on Kira Familia, every future transfer goes through Kira
4. Has a clear path to $1B+ in assets under management

---

## The Impact Math

**Mexico remittances: $64.7B in 2024**
- Average transfer: $393
- Frequency: ~monthly per family
- Estimated recipient households: ~10 million in Mexico

**Conservative scenario (Year 3):**
- 500,000 Familia accounts activated
- Average balance held in USD before conversion: $800 (2 months of average transfers)
- Total AUM: $400M
- Yield revenue at 7% APY, Kira keeps 2%: **$8M/year in yield revenue**
- Plus: send fee on $393 × 12 × 500,000 = $2.4B in annual send volume
- At 0.5% margin: **$12M/year in transaction revenue**
- **Total Year 3 revenue from Kira Familia: ~$20M**

**What has to be true for this to work:**
1. Recipients trust a digital USD account — solvable via WhatsApp-first UX and family trust chain (sender vouches for the product)
2. Regulatory approval to hold recipient funds in stablecoins in Mexico — complex but achievable via existing Kira compliance rails
3. 7% APY is sustainable — currently backed by US T-bills, rate-sensitive but defensible at 4-5% even in a lower rate environment
4. Sender acquisition cost is manageable — distribution via existing Kira B2B clients who serve migrant communities

---

## What Would Have to Be True for This to Fail

1. **Banxico regulation** tightens on stablecoin-backed accounts for Mexican residents — highest regulatory risk
2. **WhatsApp Business API** access is restricted — solvable with SMS fallback
3. **Recipients don't hold** — they convert immediately anyway. Mitigant: gamification, auto-save rules, education via the sender

---

## The 10-Year Vision

In 10 years, Kira Familia is not a remittance product. It's the first savings account for 10 million Mexican families — denominated in dollars, earning yield, accessible via WhatsApp. The remittance is just the acquisition channel.

The feature that starts as "send money home cheaper" becomes "the dollar savings account for Latin America."

That's not a feature. That's a bank.

---

## Benchmark Sources Consulted
- Banxico: Remesas 2024 data — $64.7B, 164.7M transactions, $393 average
- Milenio / Banxico: Average send cost $4.47 per $100 in 2024 (down from $12.69 in 1999)
- Kira term sheets (Exercise 1): 7% APY on stablecoin accounts confirmed as live product
- Kira API docs (Exercise 2): verification_link flow enables lightweight recipient onboarding
- World Bank: Global remittance flows to LATAM exceed $150B annually
