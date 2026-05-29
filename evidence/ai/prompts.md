# AI Prompts & Reasoning Log — Exercise 3

## Tool used: Claude (claude.ai)

---

## Prompt 1 — Landscape scan
**Goal:** Map the remittance space and identify where the real unmet need is.

> "Map the remittance market in LATAM. Who are the incumbents? What have they solved? What have they NOT solved? I want to find the gap that a stablecoin-native fintech infrastructure company like Kira could own."

**Claude output:**
- Incumbents (Wise, Remitly, Western Union) have solved: send cost, speed, digital UX
- What nobody has solved: what happens to the money AFTER it arrives
- Key insight: recipients are forced to convert to local currency immediately because no product gives them a USD account with yield
- The "last mile" of remittances is where value is destroyed, not the sending leg

---

## Prompt 2 — Steelman the counter-arguments
**Goal:** Pressure-test the idea before committing to it.

> "Steelman the case AGAINST Kira Familia. Give me the 3 strongest reasons this feature fails."

**Claude counter-arguments:**
1. **Recipients don't want to hold USD** — they need pesos to pay for groceries, rent, utilities. Counter: the feature doesn't force holding, it gives optionality. Even holding for 30 days creates yield.
2. **Regulatory risk in Mexico** — Banxico may restrict stablecoin-backed accounts for Mexican residents. Counter: Kira's existing compliance rails and the fact that 99.1% of remittances already arrive electronically suggests regulatory appetite exists.
3. **Trust barrier** — Carmen won't trust a WhatsApp link from an unknown company. Counter: the trust chain runs through Eduardo (the sender), not Kira. Eduardo vouches for the product to his family.

**Verdict after steelman:** Regulatory risk is the biggest real concern. The other two are UX/distribution problems that can be solved.

---

## Prompt 3 — Rejected alternatives
**Goal:** Explicitly name and reject strong alternatives to show conviction.

> "Give me two other strong feature ideas for Kira that I should seriously consider before committing to Kira Familia. Make them genuinely good alternatives, not strawmen."

**Claude alternatives:**
1. **B2B FX hedging for LATAM SMEs** — Mexican exporters paying Colombian suppliers face 3-5% FX risk on every transaction. Kira could offer programmable FX locks using stablecoin rails. Strong idea, but: serves existing Kira clients, not a new market. Doesn't create a consumer moat.
2. **Instant payroll for gig workers in LATAM** — Pay Rappi drivers in real-time in USD stablecoins instead of waiting for weekly bank transfers. Strong idea, but: requires deep B2B partnerships with gig platforms. Longer sales cycle, lower margin than direct consumer.

**Why Kira Familia wins over both:** It's the only idea that creates a direct consumer relationship at scale, uses all of Kira's existing product layers, and has a clear acquisition channel (the sender brings the recipient).

---

## Prompt 4 — Impact math stress test
**Goal:** Verify the revenue model holds under pressure.

> "Stress test this math: 500,000 Familia accounts, $800 average balance, 2% yield kept by Kira = $8M/year. What assumptions are most fragile?"

**Claude analysis:**
- Most fragile: the $800 average balance. If recipients convert within a week (not 2 months), average balance drops to $100-200 and yield revenue falls to $1-2M.
- More robust: transaction revenue ($12M) is based on send volume, not balance held — less sensitive to recipient behavior.
- Key question to answer: what's the incentive to hold? Answer: gamification, auto-save rules, and the 7% yield clearly communicated in the app.
- Revised conservative case: even at $200 average balance, total Year 3 revenue is $13-14M — still material.

---

## Prompt 5 — The 10-year vision
**Goal:** Push the idea to its logical conclusion.

> "If Kira Familia works as described, what does it become in 10 years? What's the big bet underneath the feature?"

**Claude output:**
The remittance is an acquisition channel, not the product. In 10 years:
- 10M families have USD accounts via Kira Familia
- Those accounts become the foundation for: credit (collateralized against USD balance), insurance, investment products
- Kira becomes the first bank built for the Latin American diaspora and their families — on both sides of the border
- The insight: remittances are the highest-trust financial transaction in the world (family sends to family). Whoever owns the relationship owns the customer forever.
