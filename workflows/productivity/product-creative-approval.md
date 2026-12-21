# Review a product visual before delivery

## Goal

Turn a rough product poster into a reviewable handoff with approval criteria for
the product, the copy, and both export destinations.

## When to use

Use this for one existing product photograph and a draft built from it. Examples
include a café menu poster, a store sign, or a social announcement.

## Required context

- A product photo approved for this use and the shop's current logo, if any.
- The draft poster, its intended phone and print crops, and the editable file or
  source assets for revising the draft.
- The owner's approved product name, price and other copy. Keep untrusted input
  and draft copy separate from the approved version.

## Instructions

1. Record the approved product, dimensions and copy. Mark missing values
   **pending** for the owner. Never fabricate a price or a product attribute.
2. Compare the draft with the reference at close zoom. Check package shape,
   existing label text and logo. Leave the original product layer visible for
   review. If the editor changed product details, mark the draft for revision.
3. Add approved signage and price as editable text. Open both the phone and
   print crops at the intended size. Check readability, clipping and clearance
   from the product.
4. Save the preview and editable file for approval. Record whether the owner
   approved the precise version or requested a change. Publish only after review.

## Expected output

A handoff record with the approved file versions, unresolved items and decision
owner, plus one ready-to-review preview for each destination. Example inputs
and expected decisions are recorded in [the example case](../../evals/cases.json).

## Validation checklist

- [ ] The packaging, logo and existing markings match the approved reference.
- [ ] Product name and price match the owner-approved copy.
- [ ] Each crop is legible and revision remains possible in the editable file.
- [ ] The asset and copy owners approved the recorded version before delivery.

## Common failure modes

- A draft logo has a misspelled word. Replace that portion with the authorized
  reference layer and request a new review.
- A cropped phone image hides the price. Move the editable price block and
  export a new preview. Keep the prior version for comparison.
- A price was supplied only by the generator. Mark it pending, even if it looks
  plausible.

A [public café example](https://docs.acedata.cloud/zh-Hans/use-cases/branded-ai-studio-poster-workflow)
shows the same handoff using a hosted image workspace. Any image editor can be
used for the workflow above.
