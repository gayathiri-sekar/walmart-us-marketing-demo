# Visual attribute matching
Use for background color/tone, reversed/knockout/monochrome marks, close-up vs wide framing, scene appearance or similar attributes not reliably stored in metadata.
1. Run the normal governed search within the approved root, applying all other request constraints.
2. Fetch an actual image rendition or preview for each relevant candidate using the available AEM discovery rendition mechanism (e.g. signed thumbnail or preview URL). Visually inspect the image against the requested attribute.
3. For vector sources (.ai, .eps, .svg) or video, inspect a generated preview/poster when available. If unavailable, state that appearance could not be confirmed; do not claim a match.
4. Return only confirmed matches, best first. Explicitly identify visual inspection rather than metadata as the basis of the match.
5. Bound inspection to the returned candidate set. If too large, inspect the most relevant candidates, disclose partial coverage and offer to scan more. Do not crawl beyond the candidate set.
Apply all governance and freshness rules and the output contract.
