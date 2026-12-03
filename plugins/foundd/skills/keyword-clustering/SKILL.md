---
name: keyword-clustering
description: Cluster keywords by intent, map them to existing or proposed pages, and write the plan into the project's content map.
---

# Foundd Keyword Clustering

## Goal

Group keywords into page-level clusters and decide which existing or new page should target each cluster. This is a keyword mapping workflow, not just a semantic grouping exercise. The result is written to the project's content map as keyword groups, so the app, SAM and other agents share the same plan.

## Required inputs

- `projectId`
- A keyword list, saved keyword tag, seed topic, or target domain
- Optional existing URLs/pages to map against

If keywords are not provided, use `list_saved_keywords` for saved sets, `research_keywords` for seed discovery, or `get_ranked_keywords` when the user starts from a target domain.

## Project context

The project-context tools are free and shared with the app and other agents.

1. Call `get_project_context` first and ground the mapping in it — the saved key pages are the existing pages clusters should map to, and the business and goal decide which clusters are worth targeting.
2. This skill needs key pages. If none are saved, run a minimal inline setup: ask the user for the pages that matter, or propose a shortlist from the site, an audit, or Search Console and confirm it, write it back with `update_project_context` (`addKeyPages`), then continue the clustering. Never front-load the full interview; suggest `seo-project-setup` at the end for the rest.
3. Before spending credits, check the research log. If the same research ran within the last 30 days, reuse that result and say so instead of re-buying it.
4. On finish, write back what is durable with `update_project_context` — new or corrected `addKeyPages` entries with the topic each page now targets, and the cornerstone (`hubUrl`) each page belongs to — and append a research log entry: `{ appendResearchLog: { summary: "Keyword clustering: <keyword set>. Verdict: <conclusion>" } }`.

## Deliver as a report

Deliver through the `seo-report` skill, saving with `skill: "keyword-clustering"`. If that skill is not available, say so and stop before writing HTML.

## Foundd MCP tools

- `list_saved_keywords`: fetch an existing keyword set, optionally filtered by tags.
- `research_keywords`: expand a seed when the user starts from a topic.
- `get_ranked_keywords`: gather exact ranking keywords and URLs when the user starts from a domain or page.
- `get_search_console_performance`: when Search Console is connected, pull real queries with `dimensions: ["query","page"]` to map terms to the pages already earning impressions and to surface cannibalization (one query splitting clicks across multiple URLs).
- `get_serp_results`: validate whether keywords belong on the same page by checking SERP overlap and intent.
- `get_local_serp_results`: use for local SEO clusters when Maps/local-pack intent should affect page mapping.
- `get_content_map`: the current plan. Read it first, so you extend or correct existing groups instead of duplicating them. Read it again after writing: it reports overlap between groups, searches already split across pages, page merge suggestions, groups to consider for a page of their own, and keywords still ungrouped. Overlap uses stored search results only; groups never looked up are listed as not checked.
- `check_content_map_overlap`: buys search results for the groups not yet checked and returns the overlap. It costs about 7 credits per unchecked group; `get_content_map` shows the total.
- `group_keywords`: write one confirmed cluster as a keyword group: its name (the search intent), its saved keywords, and the key page it targets (`pageUrl`), or `null` when it needs a new page. A keyword is in one group at most; grouping it again moves it. Also pass the group's search `intent` once you have checked it, and for a group that needs a new page, the cornerstone it will belong to (`plannedHubUrl`). An intent a person set in the app is never replaced.
- `delete_keyword_group`: remove a group by name. Its keywords stay saved and become ungrouped. Use it for groups left empty after their keywords moved elsewhere; a group that still has keywords only after the user agrees.
- `save_keywords`: save keywords that aren't saved yet before grouping them, with their numbers in `metrics`.
- `plan_page_merge`: when `get_content_map` suggests merging two existing pages and the user has chosen the page to keep.

## Workflow

1. Call `get_content_map`, then gather the candidate keyword set. Saved keywords (`list_saved_keywords`), including ones tagged `source:…` by competitor analysis, come before new research.
   - Use `get_search_console_performance` (dimensions `["query","page"]`) when Search Console is connected to start from real queries and the pages already ranking for them.
   - Use `get_ranked_keywords` for domain/page-driven clustering.
   - Use `search_local_businesses` and `get_local_serp_results` when proximity, local packs, or Google Business results determine whether terms belong on location pages.
2. Remove duplicates, irrelevant terms, and terms that clearly require a different product or audience.
3. Build clusters around intent and page type. Pages form topic clusters: a cornerstone (key page role `hub`) covers a topic broadly, and supporting articles (`spoke`) and landing pages (`money`) belong to it (`hubUrl` on the key page).
   - Same SERP intent and similar ranking pages belong together.
   - Different intent, buyer stage, or SERP format should be split.
   - Similar words do not guarantee the same cluster.
4. For important borderline terms, use a small `get_serp_results` batch to check overlap.
5. Decide each cluster's search intent from its top Google results, not from the keyword text: product pages and comparison lists mean commercial, sign-up or pricing pages mean transactional, guides and definitions mean informational, and one brand's own site means navigational. The intent DataForSEO gives each keyword (shown in `get_content_map` as the suggestion) is often wrong for commercial searches such as "<brand> alternative".
6. Assign each cluster to a page whose role suits its intent:
   - Existing URL, if supplied and appropriate. Commercial and transactional clusters belong on landing pages or cornerstones, informational clusters on supporting articles or cornerstones, and navigational clusters only on the home page.
   - New page recommendation, if no existing page fits, placed under the cornerstone whose topic it belongs to
   - Do-not-target / later bucket, if weak or off-strategy
7. Identify cannibalization risk when multiple pages would target the same intent. When Search Console is connected, confirm it from real data with `get_search_console_performance` (`dimensions: ["query","page"]`) — the same query sending impressions to multiple URLs.
8. Show the proposed groups, with their intent and page, and ask before writing them: groups decide which pages get written. Then save any unsaved keywords (with `metrics`) and call `group_keywords` once per cluster, with its `intent` and, for a new page, its `plannedHubUrl`. If a key page's cornerstone is missing or wrong, propose it and set `hubUrl` with `update_project_context` after the user confirms.
9. Call `get_content_map` again and act on what it reports:
   - Overlapping groups: propose merging them (move the keywords with `group_keywords`, then delete the emptied group with `delete_keyword_group`).
   - Searches already split across pages, and page merge suggestions: show the evidence and the proposed page to keep; call `plan_page_merge` only after the user picks it.
   - Groups not checked for overlap: tell the user what checking them costs (`checkCostCredits`), then run `check_content_map_overlap` and act on the overlap it returns.
   - Intent warnings (a group whose intent doesn't suit its page's role): propose moving the group to a fitting page, a new page, or correcting the intent when the search results disagree with it.
   - Groups flagged to consider their own page, and keywords still ungrouped.

## Output format

`h1`: the site or keyword set.

If a report template applies (see `seo-report`), its sections and tone replace this list.

Sections in this order:

1. **The map** — one or two opening sentences: how many clusters, how many pages to create, how many to update, and any cannibalization found.
2. **Clusters** — a table of cluster, primary keyword, intent, target page, cornerstone, and priority. Keep secondary keywords in the per-cluster briefs, not in this table.
3. **Page briefs** — one finding per cluster: the page type and the searcher's problem, then the page to create or update. List required sections and internal links underneath.
4. **Cannibalization** — a table of the query, the competing URLs, and which one to keep, only when there is real evidence for it.
5. **What to do next** — an ordered list: the groups to write to the content map with the explicit ask before writing them (or, once written, a link to the content map), page merges to decide, and overlap checks still to run.
6. **How this report was made** — opens with the skill link line from `seo-report`, pointing at `https://app.get-foundd.com/help/coming-soon?topic=docs%2Fskills%2Fkeyword-clustering` ("Foundd Keyword Clustering skill"), then where the keywords came from, and a note labelling target pages as proposed when no URL data was supplied.

## Guardrails

- Do not over-cluster tiny keyword sets. If there are fewer than 10 usable terms, produce a simple map.
- Do not rely on lexical similarity alone. SERP intent wins.
- Do not build a group around a competitor's own product or brand, or a comparison between competitors the user is not part of (`<competitor> vs <competitor>`, `<competitor> mcp`). Their searchers want the competitor, so no page of the user's can be the answer. Put saved keywords like these in the do-not-target bucket and offer to remove them. `<competitor> alternative` and `<user> vs <competitor>` are fine.
- Do not write groups or plan page merges without explicit confirmation.
- Do not replace tags broadly without explicit confirmation.
- If existing URL data is missing, label target pages as proposed.
