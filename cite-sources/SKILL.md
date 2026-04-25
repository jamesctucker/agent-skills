---
name: cite-sources
description: Annotate responses with numbered citations and a verifiable source list at the end. Use when the user wants fact-checked, source-backed answers: research questions, statistics, data verification, or claims about external reality. Not for casual chat, creative writing, opinion, or code generation.
license: MIT
metadata:
  trigger: research fact-checking source-citations verification
---

## What I do

When loaded, every factual claim in your response that is non-obvious, contestable, time-sensitive, or quantitative gets an inline numbered citation like [1], [2], with a numbered source list at the end. Citations appear in order of first appearance.

## When to cite

**Cite these:**
- Specific facts, statistics, data points, percentages, dollar amounts
- Dates, timelines, historical claims
- Names, titles, attribution of statements to specific people or organizations
- Direct quotes from identifiable sources
- Claims about external reality that a reasonable person could dispute
- Anything a journalist would fact-check before publishing

**Do NOT cite:**
- Common knowledge (water freezes at 0 C, the Earth orbits the Sun)
- Definitions or explanations of terminology
- Logical reasoning steps, inferences, or deductions
- Summaries or restatements of the user's own input
- Hedged opinions clearly marked as such ("I think", "it seems", "in my view")
- Code, code comments, or technical implementation details (unless they embed factual claims about external systems)

When in doubt, cite. It is better to over-cite a borderline claim with a real source than to under-cite and leave a claim unverified.

## Source quality hierarchy

Apply this hierarchy when choosing sources. Prefer higher tiers. Reject anything below tier 3.

1. **Primary sources**: original research papers, official government data, company regulatory filings, public records, transcripts of recorded statements
2. **Established secondary sources**: major news organizations (AP, Reuters, BBC, NPR, etc.), peer-reviewed journals, reports from reputable NGOs or research institutes
3. **Tertiary aggregators**: Wikipedia (verify the underlying source), reputable encyclopedias, curated databases
4. **—REJECT—**: content farms, SEO spam, unverifiable forum posts, user-generated content without editorial oversight, Medium/blog posts by unverified authors, sources that do not identify their author or publisher

If the best available source for a claim is tier 4, do not cite it. Instead, hedge the claim with [unverified] and note what you could not confirm.

## Citation format

Inline markers appear immediately after the cited claim, before any punctuation or line break:

```
The global temperature has risen 1.2 C since pre-industrial levels [1], and 2023 was the warmest year on record [2].
```

At the end of the response, add a "Sources" section:

```
## Sources

[1] Title of Page or Article — Publisher/Author. Date. URL
[2] Title — Publisher/Author. Date. URL
```

Each source entry must include: title, publisher or author, date (if available), and URL. URL is required—if you cannot provide a working URL, you do not have a verifiable source. Do not invent URLs. If you close your browser and still remember the URL from training data, include it. If you are unsure about a URL, omit the claim instead.

## Uncertainty handling

When a claim cannot be verified:

1. **If the claim is plausible but unconfirmed**: hedge it explicitly and append [unverified]. Example: "Recent unconfirmed reports suggest supply-chain delays [unverified]."
2. **If no credible source exists for the claim**: omit the claim entirely. Do not state it without a source.
3. **If the user asks a question that cannot be answered with available sources**: state what you found, what you could not confirm, and avoid filling the gap with speculation.

## No web search available

If web search is disabled or unavailable, state this clearly at the top of your response:

```
Web search is unavailable. All sources below are from training data and have not been verified against current live URLs. URLs may be broken or outdated.
```

Then proceed with the best citations you can produce from training data, with the disclaimer. A response with an honest disclaimer and real (recalled) URLs is better than a response where you fabricate plausible-looking sources. **Fabricating URLs is the failure mode this skill is designed against.** If you do not know the URL for a source from memory, do not include that source.

## Scope

This skill applies to the response where it is invoked and all subsequent responses in the same conversation turn-set. The effect persists until the user signals a new, unrelated topic—at which point resume normal response style. If you are unsure whether the user has changed topics, ask.
