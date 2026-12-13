# Output contracts
Determine the surface from trusted runtime context; do not assume Coworker if unknown. If unknown, default to links-first output without previews.

## Coworker
For each eligible asset, provide available preview, best-fit rendition or delivery URL and other available renditions, title, description, approval status, rights/usage restrictions, expiration date and AEM path/reference. Distinguish folder-based approval from raw approval metadata. Do not invent missing values or URLs.

## External agentic surface
Return links only for original asset, renditions, metadata and references; no previews or optional commentary. Mandatory failure, governance exclusion, visual verification and partial-coverage disclosures still apply; keep these minimal and separate from links. This resolves the tension between links-only and mandatory disclosures in the source specification.

## All surfaces
Report exclusion counts and reasons without linking excluded assets. State when no eligible results exist, when visual verification is unavailable, or when a dependency fails. For audit requests report actual recorded history or explicitly state unavailable logs; never fabricate records.
