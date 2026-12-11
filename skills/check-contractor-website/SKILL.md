---
name: check-contractor-website
description: Check a contractor's or other local trade business's public website for the basics that bring calls and quote requests (secure connection, license number shown, tap-to-call phone, a way to request a quote, address, business details for Google, page title and description, phone-friendly setup, load time). Use when the user asks to check, review or audit a contractor's website, asks why a trade business's website is not bringing calls, or wants a short fix list for a homepage.
---

# Check a contractor's website

This skill uses the `free_website_check` and `list_plans` tools of the Obsidian Matrix Website Check server (see `mcp.json`). Both tools are read-only. The check is free and needs no account or key.

## When to use it

- "Check example-roofing.com."
- "Why isn't my plumbing website getting calls?"
- "What should this HVAC company fix on its homepage first?"
- An agency or web designer wants a quick, shareable look at a client's homepage.

It is built for trade businesses: general contractors, roofers, electricians, HVAC, plumbing and similar. It reads one public homepage. It is not a full SEO audit, a security scan or a page-speed lab test.

## Steps

1. If no website was given, ask for it. Check one website per call.
2. Call `free_website_check` with the plain address as `target_url`, for example `{"target_url": "example-roofing.com"}`.
3. If `reachable` is false, say the homepage could not be loaded, ask the user to confirm the address, and stop. Do not guess results.
4. Start with the score: "`passed` of `total` checks passed."
5. List the checks that need work, most costly first. A sensible order: phone number not tap-to-call, no way to request a quote, no license number shown, no secure connection, not phone-friendly, slow to load, no address, no business details for Google, page title or description.
6. For each one, say what was seen (`what_we_saw`) and why it matters (`why_it_matters`) in one or two plain sentences. Use only what the tool returned. Do not add findings of your own.
7. Mention what passed in one line.
8. Give the `report_page_for_a_person` link so the owner can open the same results.

## Say these limits when they matter

- It looks at the public homepage only. Nothing is installed or changed on the website.
- It does not verify a license with a state board. It only looks for a license number in the page text.
- It promises no search ranking.
- It can miss text that sits inside a picture or that the page loads late with a script. If the owner says an item is on the page, believe the page and say the automated check may have missed it.
- Results can be up to 7 days old; `checked_at` shows when the homepage was read.

## If the user asks what else is available

Only when the user asks about prices, a written fix list, or having the site re-checked every month, call `list_plans` and give the plan names and prices exactly as returned. Do not suggest a paid plan unprompted. Obsidian Matrix LLC checks and reports; it does not repair or build websites.

Questions go to Obsidian Matrix LLC: (925) 436-8195 or admin@obsidianmatrixllc.com.
