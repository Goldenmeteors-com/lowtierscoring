---
name: "gm-lower-tier-scoring"
description: "Golden Meteors lower-tier account scoring: for any prospect NOT already handled as a Tier A / custom-pitch retailer, score it 0-100 against ONE brand's fit rules (all 20 brands in one skill), assign Tier B / C / D / Hold, and return the outreach route (rep call, automated sequence, or none) with a one-line evidence trail."
---

# GM lower-tier account scoring (one skill, every brand)

Companion to `gm-retailer-pitch` (Steven's Tier A skill) and `lead-scorecard` (list-level scoring and HubSpot load).
- **Tier A** = the named, brand-quality retailers. They get a custom deck and a 3-touch email through `gm-retailer-pitch`. Not covered here.
- **This skill covers everyone else**: the rest of the leads. It answers one question per lead: *is this account worth a rep's time, an automated sequence, or nothing?*

Input: **one lead + the brand it is being considered for** (or a list, scored lead by lead). A lead is scored against one brand at a time. If a lead might fit several brands, score each and keep the best as Primary and the next two as Also Fits.
Output per lead: **Score, Tier (B / C / D / Hold), Route, Why (one line), Flags.**

## 0. Hard rules (apply before any scoring)
1. **Never score or route for Blind Barber (leaving) or Manasi 7.** Output "Hold: brand not active".
2. **Royal Fern: Hold.** The brand is churning. Score only if the rep explicitly asks.
3. **Claus Porto and Musgo Real are separate brands.** Score them separately.
4. **USA only: Eight & Bob and L'OBJET.** Canadian leads get Hold for these two. Other brands cover the US and Canada.
5. **Drop these (reason on an Excluded list, never silently):** closed stores; mass chains and drugstores (Walmart, Target, Costco, Walgreens, Rite Aid, Jean Coutu and similar); Sally-type distributors; other agencies and distributors; online-only marketplaces; unrelated businesses.
6. **Existing GM customers for this brand are excluded.** A retailer that already buys *another* GM brand is a warm cross-sell: boost it (+15) and note which brand.
7. **Never claim a fit you cannot cite.** Every point must come from something on the record (name, category, website, reviews, brands carried, HubSpot or Monday data). No evidence, no points. State "unknown" and move on.
8. **Anything a rep or client can see:** facts and citations only. No verdicts on people and no job recommendations. Never name other retailers inside outbound copy.

## 1. The score (0-100, keep every column visible)
| Factor | Max | How |
|---|---|---|
| Account type | 30 | Use the brand's ladder in section 3 |
| Brand fit signals | 25 | Keywords and brands carried that match the brand's profile. 1 strong signal = 10 · 2 = 17 · 3+ = 25 · weak only = 5 |
| Quality / premium | 15 | Curated or boutique language, niche or prestige brands carried, rating ≥4.7 (+4) or ≥4.4 (+2), a site that looks like a real shop |
| Traffic / size | 10 | log10(reviews+1)/log10(2000) x 10. No reviews: use location count, followers or staff as the proxy |
| Multi-door | 10 | 2-4 doors = 6 · 5+ doors or a group HQ = 10 |
| Contactability | 5 | Named buyer/owner email 5 · role inbox 3 · form or phone only 1 |
| GM relationship | 5 | Buys another GM brand = 5 · earlier lead or stale GM account = 2 |

Geography is not scored. It only breaks ties (NY metro, resort towns and affluent towns first).

## 2. Tiers and routes (starting thresholds: calibrate on a 50-lead sample before a full run)
| Score | Tier | Route |
|---|---|---|
| 65 and above | **B** | Rep follow-up: HubSpot record with owner = the brand's rep, a short custom note, and a call or Calendly ask. Candidate for a lighter `gm-retailer-pitch` run if the rep wants one. |
| 45-64 | **C** | Automated outbound (Smartlead sequence, per-brand). Use the sample-request form as the intent filter. A rep sees the lead only after a positive reply. |
| 25-44 | **D** | Automated outbound, same as C (Adam, Dec 10: "we reach out to C and D tier leads"). Lower priority than C, so it goes in later waves. Reps see it only after a positive reply. |
| below 25, or a hard rule hit | **Hold / Exclude** | No outreach. Listed with the reason. |

**Positive-reply upgrade:** a Tier C or D lead that replies yes or fills the sample form moves to Tier B and goes to the rep.

**Intent form (Josephine's idea, Dec 7):** use a different sample-request form per brand or category with BANT-style questions (timeline, budget, "will you sell this at your shop?"). Time-wasters do not fill it out. Place it in every step of the Tier C sequence.

## 3. Brand-by-brand guidance
Each entry gives the **best-fit account types in order (with account-type points)**, **signals that raise the score**, **signals that lower it**, and the **owner**. Rep owners come from `gm-retailer-pitch`; fit signals come from `lead-scorecard`. Where an item is my inference and not from Steven's skills, it is marked *(inferred, confirm with Steven or Josephine)*.

### Haircare and grooming
**Philip B. (Genel + Steven)**
- Types: hair salon / blowout bar 30 · salon and spa 28 · scalp or head spa 28 · spa 20 · luxury hair retail or concept 22 · barber 12
- Raise: carries Oribe, Kérastase, Davines, R+Co, Bumble, Olaplex, Aveda; color, extensions, treatments; high-end salon positioning
- Lower: pure barbershop; chain value salons; beauty schools (keep, flag)
- Note: the largest bad-fit risk is pharmacies. Philip B. should score pharmacies low unless they run a curated hair aisle with prestige brands.

**Blind Barber** — Hold, brand leaving (rule 1).

### Nails
**Nailberry (Jill)**
- Types: nail salon 30 · salon and spa 26 · beauty boutique / concept store 22 · independent or premium pharmacy 18 · spa 18 · hotel spa retail 16
- Raise: non-toxic, vegan, "10-free" language; manicure, gel or dip; stocks clean beauty; sells retail polish
- Lower: nail bars that do services only with no retail shelf; "cheap" price signals; chain nail salons with no retail
- Intent filter: ask "can you sell a premium polish at your shop?"

### Skincare and spa
**Susanne Kaufmann (Jill)**
- Types: day spa 30 · hotel or resort spa 30 · boutique hotel with retail 24 · wellness retreat 22 · luxury beauty retail 20 · medspa 12
- Raise: organic, holistic, sauna, body treatments; resort town; luxury hotel group
- Lower: nail-only; barber; discount spas

**Skin Design London (Jill)**
- Types: facial/esthetician studio 30 · day spa 26 · medspa/derm with retail 22 · beauty retail 18
- Raise: HydraFacial, peels, esthetics, professional-grade skincare, treatment-room language
- Lower: massage-only; nail-only

**Royal Fern** — Hold, brand churning (rule 2). If asked: medspa, derm, laser, anti-aging.

**AYOND (Jill)**
- Types: wellness/recovery studio 30 · day spa 26 · sauna/float/cryo 28 · hotel spa 22 · massage 20
- Raise: sauna, float, recovery, massage, wellness retail

### Bath, home, gifting
**Claus Porto (Jill)**
- Types: independent apothecary or gift boutique 28 · luxury hotel or resort retail 26 · lifestyle or concept store 24 · barbershop (men's line) 18 · spa 18 · premium pharmacy 16
- Raise: hand care, gifting, apothecary language, heritage or design emphasis, carries other premium bath brands
- Lower: mass home goods; discount gift

**Musgo Real (Jill, scored separately from Claus Porto)**
- Same ladder as Claus Porto, but weight men's grooming harder: barbershops 26 · men's boutiques 24 · apothecary 24

**Björk & Berries (Jill)**
- Types: natural/Scandinavian body-care boutique 28 · apothecary 26 · spa 24 · lifestyle boutique 22 · fragrance concept store 20
- Raise: natural, Nordic, clean, wellness; carries niche natural brands

**L'OBJET (Josephine, USA only)**
- Types: interiors/design store 30 · luxury home or gift boutique 28 · boutique hotel retail 22 · concept store 20 · florist or garden shop 12
- Raise: candles, décor, tableware, designer furniture, curated home
- Lower: general gift, party, craft stores. Canadian leads: Hold.

### Fragrance
Common fragrance ladder (use unless a brand section overrides it): independent perfumery / niche fragrance boutique 30 · beauty concept store (luxe or clean) 28 · lifestyle or fashion concept store 24 · men's boutique 22 · apothecary or premium pharmacy 18 · gift and design shop 16 · department store or chain 15 (HQ buying office, not per door) · general gift 8.
Fit signals for all fragrance brands: carries niche brands (Byredo, Le Labo, D.S. & Durga, Diptyque, Maison Margiela Replica), fragrance bar, discovery sets, in-store sampling.

**27 87, ARQUISTE, BORNTOSTANDOUT, DOSIGOH, Obvious, Room 1015 (Josephine)**
- Use the common ladder.
- Arquiste: lean historical, architectural, design-led and lifestyle concepts. *(inferred, confirm with Josephine)*
- DOSIGOH: Korean brand. A Korean or K-beauty store, or a beauty concept store with Asian brands, raises fit. *(inferred, confirm with Josephine)*
- Obvious: also owned by Alfonso. Route the lead to whichever rep has the live relationship.
- Room 1015: standard ladder. Mood and design shops fit well. *(inferred)*

**D'ORSAY (Jill)**
- Common ladder, with fragrance boutiques, beauty concept stores and fashion concept stores first.

**Eight & Bob (Josephine, USA only)**
- Types: men's fragrance / men's boutique 30 · hotel gifting 24 · luxury gifting 22 · perfumery 22 · barbershop 16
- Cross-sell-only in salon and barber lists. Never Primary there. Flag Josephine as the cross-sell rep.

**Réservation Parfums (Steven + Alfonso)**
- Men's niche fragrance: men's boutique 30 · perfumery 28 · barbershop/lounge 20
- Same cross-sell-only rule in salon and barber lists.

**19-69** — I could not find an owner or a fit profile in Steven's skills. Score it on the common fragrance ladder and flag "owner unconfirmed". *(confirm with Steven or Josephine)*

## 4. Pharmacies: the rule (settled on the Dec 7 call)
- Pharmacies are **valid targets, not auto-excluded**. Steven: "we sell to anyone with a working credit card". Josephine: not every pharmacy; some are rough.
- Drugstore chains (Walgreens, Rite Aid and similar): **exclude**.
- Independent or premium pharmacy / apothecary: **account type 18**, and then it must earn points on quality. Raise: a curated beauty or skincare section, prestige or niche brands, a real website, 4.4+ rating with reviews. Lower: no beauty section, convenience-store look, no brands shown.
- Per brand, pharmacies are strongest for Claus Porto, Nailberry, Björk & Berries and Susanne Kaufmann. Weakest for Philip B., D'ORSAY, and the niche fragrance brands.
- When in doubt: Tier C (automated, intent form). Do not give a rep a pharmacy lead without a positive reply.

## 5. Procedure
1. Read the record(s). Map name, website, category, description, location, reviews, rating, brands carried, contact quality.
2. Apply the hard rules (section 0). Excluded leads go on the Excluded list with a reason.
3. Score against the chosen brand (sections 1 and 3). If the list is for no one brand, score all active brands and keep the best.
4. Assign the tier and route (section 2).
5. Write the **Why** line: "Independent perfumery · carries Diptyque, Byredo · 412 reviews · NY metro · named buyer · fits 3 brands".
6. Flag: duplicates (same domain across lists), brand conflicts, USA-only conflicts, existing GM customer, missing contact.
7. **Sanity check before returning:** randomly pick 10 Tier B and 10 Tier D leads and re-read them. If B looks weak or D looks strong, adjust the thresholds and say so.

## 6. Output format
Return a table, one row per lead: Company · Website · Brand (Primary) · Also Fits · Score · points per factor · Tier · Route · Owner · Why · Flags.
Then a 5-line summary: counts per tier, top 3 reasons leads were excluded, flags needing a human, thresholds used, what to calibrate.
Do not write to HubSpot, Monday or Smartlead unless the user says so. Scoring is read-only.

## 7. Known gaps (be upfront about these)
- Thresholds (65/45/25) are starting values, not calibrated on GM results.
- Per-brand ladders for Arquiste, DOSIGOH and Room 1015 are partly inferred. Confirm with the brand's rep.
- No email-activity data yet: the Dec 4 audit found HubSpot email history unusable. Once email access is granted, add "has the account replied or bounced before" as a signal.
