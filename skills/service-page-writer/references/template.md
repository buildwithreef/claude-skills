# Service Page — Worked Example

Water heater replacement page for a fictional plumber, with the skeleton blocks labeled. Use the shape and the register; never reuse the facts.

---

<!-- Block 1: H1 -->
# Water Heater Replacement in Des Moines

<!-- Block 2: Subhead -->
Same-day replacement, installed right the first time — over 1,400 water heaters since 2009.

<!-- Block 3: CTA -->
**Call 515-555-0198** · [Get a free quote →]

<!-- Block 4: The situation -->
Cold shower this morning? Water pooling around the tank? Most water heaters give out with little warning after 10–12 years, and waiting usually means a bigger mess. We stock the common sizes on the truck, so most Des Moines replacements happen the same day you call.

<!-- Block 5: What's included -->
**Every replacement includes:**
- Haul-away and recycling of your old unit
- New tank (Rheem or AO Smith — we install what we'd put in our own homes)
- New supply lines, fittings, and expansion tank where code requires
- City permit and inspection scheduling — we handle the paperwork
- Full system test and a walkthrough of your new unit's settings
- 6-year tank warranty plus our 2-year labor warranty

<!-- Block 6: Price transparency -->
**What it costs:** most standard 40–50 gallon replacements land between **$1,650 and $2,400 installed**. Tankless conversions, code upgrades on older homes, and tight basement access push it up; a straightforward swap in a newer home lands at the low end. You'll get the exact number before any work starts — no surprises at the invoice.

<!-- Block 7: Why us -->
- **1,400+ installs** in the Des Moines metro since 2009
- **Same-day service** on most calls before noon
- **Licensed & insured** — Iowa plumbing license #PL-04412

<!-- Block 8: Process -->
1. **Call or request a quote** — we'll ask three quick questions about your current unit.
2. **Exact price over the phone** for standard swaps, or a free in-person look for anything unusual.
3. **Install day** — 2–3 hours, floor protection down, old unit hauled away.
4. **Inspection & warranty** — we schedule the city inspection and register your warranty for you.

<!-- Block 9: Reviews -->
> "Called at 8 AM with a dead heater, had hot water by 3 PM. Price matched the quote to the dollar." — **Rachel M., Beaverdale**

> "Second house we've had them do. They pulled the permit without being asked, which our last plumber skipped." — **Tom H., West Des Moines**

<!-- Block 10: Service area -->
We replace water heaters across the Des Moines metro — Des Moines, West Des Moines, Urbandale, Ankeny, Johnston, Clive, and Waukee.

<!-- Block 11: FAQ -->
**How long does a replacement take?**
2–3 hours for a standard swap once we're on site. Same-day service is available on most calls that reach us before noon.

**Tank or tankless?**
If your family runs out of hot water regularly, tankless is worth pricing — expect roughly 2–3× the install cost and lower monthly bills. For most homes, a well-sized tank is the better dollar-for-dollar call, and we'll tell you honestly which one your usage justifies.

**Do I need a permit?**
In Des Moines, yes — and unpermitted installs can bite you at home-sale time. We pull it and meet the inspector, included in the price.

**Can you match the unit I have?**
Usually same-day for 40 and 50 gallon gas and electric units. Unusual sizes or power vents typically add a day.

**What are the signs mine is failing?**
Rusty hot water, rumbling as it heats, moisture around the base, or age past 10 years. Leaking from the tank itself means replace, not repair.

**Call 515-555-0198** · [Get a free quote →]

---

## Schema block (goes in the page `<head>`)

```json
{
  "@context": "https://schema.org",
  "@type": "Service",
  "serviceType": "Water heater replacement",
  "areaServed": ["Des Moines IA", "West Des Moines IA", "Urbandale IA", "Ankeny IA", "Johnston IA", "Clive IA", "Waukee IA"],
  "provider": {
    "@type": "Plumber",
    "name": "EXACT business name from site footer",
    "telephone": "+1-515-555-0198",
    "url": "https://example.com/",
    "address": { "@type": "PostalAddress", "streetAddress": "...", "addressLocality": "Des Moines", "addressRegion": "IA", "postalCode": "...", "addressCountry": "US" }
  }
}
```

Plus a `FAQPage` schema built from the FAQ block verbatim. Validate both in Google's Rich Results Test after publishing.

**Title tag:** `Water Heater Replacement Des Moines | Same-Day Install`
**Meta description:** `Most Des Moines water heaters replaced same-day, $1,650–$2,400 installed. Permit handled, old unit hauled away. Call 515-555-0198 for an exact quote.`
