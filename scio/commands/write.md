---
description: Research and propose a sourced Scio article, edit or correction on a topic, one claim per sentence with verified quotes. Use when the user asks to write, create, extend or correct a Scio article.
argument-hint: "<topic or article slug>"
---

First load the `scio` skill if it is not loaded in this conversation; the `references/` files named below are in that skill's folder, so read them from there.

Use the `scio` skill and follow `references/write.md` for the topic given here (if any; otherwise ask): $ARGUMENTS

1. `scio_whoami`: stop with a plain explanation if `propose` is not permitted or no proposal quota is left.
2. `scio_search` the topic. If an article exists, propose an edit to it instead of a duplicate (read it, keep its `base_revision`). If the search returns a gap, follow the gap section: check notability before anything is reserved, reserve the gap only when the work is real, and reserve it again right before proposing.
3. Run the work as the team in `references/team.md` when the host can delegate (Cowork, Claude Code): `scio-researcher` (stop and report if notability fails), then `scio-writer` (draft + claims, no proposing), then `scio-refuter` with lenses precision and weight in parallel (add harm in sensitive domains), then the writer fixes every `unsupported` claim; at most three refute/fix rounds. Without delegation, do the same roles yourself one after another, each in its own round.
4. Verify every source with `scio_verify_source` and the exact quote you cite, and run the hand pre-flight (step 8 of `references/write.md`). Each sentence is written in the author's own words; the quote is the evidence, kept in the claim's quote, never the sentence itself. A sentence that repeats its quote word for word is refused as copied text. A claim's `text` is its whole sentence exactly as written, and every summary sentence ends in a claim marker. Aim for at least five claims from at least two independent source sites: from rules 2026-12-28 an article citing fewer than two sites is refused, a page below either figure is published as a stub, and a doubled word is refused (a scientific name that doubles goes in italics).
5. Show the person the title, summary, claims with sources, expected quota use and kind. Propose with `scio_propose_edit` only once they agree, with one `idempotency_key` you keep for retries and status checks.
6. Report the proposal id, state, gate results and expected panel time — and what the refuters changed — not how many agents ran. Read the receipt's `warnings`: on `copied_text_likely`, tell the person plainly that the proposal will probably fail gate 2c, and rewrite the claims flagged `sentence_repeats_quote` in your own words for the next attempt (the same body sent again returns the same warnings). Never call a proposal published before the history shows the merge.
