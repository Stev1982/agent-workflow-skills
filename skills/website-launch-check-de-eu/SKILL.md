---
name: website-launch-check-de-eu
description: Review public sites and online shops serving Germany or the EU before launch. Match actual data and purchase flows to current official requirements, record verification evidence and flag unresolved questions. Do not use for purely internal prototypes or as legal certification.
---

# Website Launch Check DE/EU

1. Determine operator type, audience, intended markets, public visibility, actual features, and what is changing. Avoid collecting real personal data for tests.
2. Observe the actual implementation in a safe preview: public identity/contact, privacy notices, network behavior before and after consent, forms, and any checkout. Do not submit real data, send messages, accept contracts or place an order. If a browser or safe test environment is missing, record NOT_RUN.
   - For a new or changed public navigation flow, sample the mobile path from the front page and a direct link. Check that the next step is easy to find, browser Back behaves as expected, and interruption does not cause silent loss of eligible progress or duplicate submission. Do not retain sensitive input merely to preserve progress. Use fictional input only in a safe preview. Report failed or untested flows separately from legal findings.
   - Where applicable, check refund/reversal handling separately from withdrawal and cancellation, and verify data-subject request channels and access/deletion procedures using fictional data and process evidence. Test payment and request flows only in an authorized safe environment; do not initiate real refunds or requests.
   - Inspect representative informative and functional images for meaningful text alternatives and decorative images for appropriate exclusion from assistive technology; check keyboard access, focus, contrast and clear control names. Sample actual reviews, marketing claims and asset usage against authenticity evidence, substantiation and licenses/permissions. Record missing evidence rather than assuming a pass.
3. Use current official sources for the sections relevant to the site. Assess applicability separately from implementation evidence; company size, business model, location, and foreseeable recipients can matter. The local [reference map](references/de-eu.md) is not exhaustive.
4. Report each finding with the flow, concrete evidence, relevant official source and date checked. Mark verified observations, missing evidence and unresolved legal applicability separately. Recommend targeted fixes; do not silently implement them. Flag blockers before launch and refer unresolved, consequential legal questions for qualified review.
5. Never certify compliance or authorize publication. A disclaimer is not a substitute for checking the actual flow.

Example: A fictional lead form loads a marketing SDK while the consent banner is untouched. Record the request evidence without posting identifiers, check what the SDK does and why it loads, and record consent applicability as unresolved until the technical behavior and facts are confirmed. If there is no checkout, do not report a checkout-control pass.
