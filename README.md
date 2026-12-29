# Quonly open data

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25727947.svg)](https://doi.org/10.5281/zenodo.25727947)

Open, reproducible measurements of how machines read the web. Published by [Quonly](https://quonly.com).

| Dataset | Scope | Collected | File |
|---|---|---|---|
| SaaS AI-readiness benchmark | 40 SaaS homepages (20 US, 20 China) | 2026-12-08 | `data/us-saas-ai-readiness-2026-12.csv` |
| robots.txt AI crawler audit | 5,000 Tranco domains | 2026-12-22 | `data/robots-ai-crawlers-5000-2026-12-22.csv` |
| robots.txt AI crawler audit, earlier sample | 501 domains | 2026-12-22 | `data/robots-ai-crawlers-2026-12-22.csv` |
| Entity consistency test | 288 LLM responses | 2026-12-15 | `data/entity-test-2026-12-15.csv` |

All datasets are released under CC BY 4.0. See [Citation](#citation) and [Limitations](#limitations).

---

## Dataset 1: SaaS AI-readiness benchmark

Homepage machine-readability scores for 40 SaaS sites — 20 in the US market, 20 in the Chinese market — measured with the same 15 checks, one run per site.

Full write-up: [Why Chinese SaaS sites score 14 points lower on AI search](https://quonly.com/blog/saas-geo-benchmark-us-vs-cn)

### Headline numbers

| Dimension | US (20 sites) | China (20 sites) | Delta |
|---|---|---|---|
| Total | 87 | 73 | −14 |
| Technical | 93 | 90 | −3 |
| Structure | 84 | 56 | −28 |
| Content | 83 | 70 | −13 |

Technical readiness is level between the two samples. The gap sits almost entirely in structure — how the page is packaged for a machine to read.

### Pass rates

| Check | US | China | Delta |
|---|---|---|---|
| HTTPS | 100% | 100% | 0 |
| canonical | 100% | 50% | −50 pp |
| sitemap | 90% | 75% | −15 pp |
| Single H1 | 80% | 55% | −25 pp |
| JSON-LD | 90% | 35% | −55 pp |
| Organization | 80% | 25% | −55 pp |
| llms.txt | 80% | 55% | −25 pp |
| Server-rendered body | 95% | 80% | −15 pp |
| Image alt | 50% | 40% | −10 pp |
| FAQ markup | 0% | 0% | 0 |

### What is measured

15 checks per homepage: HTTPS, sitemap, AI crawler access, canonical, viewport, H1, meta description, Open Graph, JSON-LD, FAQ markup, hreflang, llms.txt, server-rendered body text, image alt coverage, page title.

Scores are weighted 35% technical, 30% structure, 35% content. The rules are mechanical and reproducible — no manual judgement, no paid APIs, one crawler User-Agent, no login.

---

## Dataset 2: robots.txt AI crawler audit

One `GET /robots.txt` per domain against 5,000 Tranco-ranked domains, one crawler User-Agent, no UA spoofing. Each domain gets a verdict per crawler: allowed, blocked by rule, or untested (the request never reached robots.txt because a CDN or WAF refused it).

Full write-up: [We fetched robots.txt from 5,000 top domains](https://quonly.com/blog/robots-txt-audit-5000-sites)

### Headline numbers

| Finding | Value |
|---|---|
| Domains blocking at least one AI training crawler | 19.1% (587 of 3,079) |
| Of those, also blocking a retrieval crawler | 71.7% (421 / 587) |
| Share of the full sample blocking training and retrieval | 13.7% |
| robots.txt requests refused | 492 |
| Refusals by response code | 480×403, 7×429, 2×418, 2×401, 1×451 |
| Refusals by edge provider | Cloudflare 223 (18.9% of Cloudflare-hosted), Akamai 114 (50.9% of Akamai-hosted), unidentified 83 |
| Domains unreachable | 1,429 |
| Of those, no A record at all | 986 |
| Domains that never yielded a usable robots.txt | 1,921 (38.4%) |

The last row is 492 refusals plus 1,429 unreachable — 38.4% of the sample either is not a website or actively refuses the request. Every ratio on this page is computed **after** excluding those rows from the denominator.

### Why the distinction matters

Training crawlers (GPTBot, ClaudeBot, CCBot) collect data for model training. Retrieval crawlers (OAI-SearchBot, Claude-SearchBot, PerplexityBot) fetch a page at the moment a user asks a question, and decide whether your page can be cited in the answer. Blocking the first does not block the second — Anthropic and OpenAI document them as separate user agents with separate behaviour.

11 sites in the sample (0.4%) do the opposite: they allow every training crawler and block a retrieval crawler. If the goal is to protect content, blocking the citation path while leaving training open achieves nothing. The confusion runs in both directions.

### Verdict vocabulary

- `blocked` — an explicit `Disallow` rule matched the crawler's User-Agent
- `allowed` — robots.txt served and no rule matched
- `untested` — no robots.txt response (DNS failure, timeout, or refusal at the edge). Never scored as `allowed`.

### Earlier, smaller sample

A 501-domain run preceded this one and handled 403 differently: every 4xx counted as "no restrictions" per RFC 9309. Its retrieval-block share was 13.0%, against 13.7% here. The two are not comparable as a trend — the denominators differ, and so does the 403 rule.

File: `data/robots-ai-crawlers-2026-12-22.csv`

---

## Dataset 3: Entity consistency test

288 LLM responses: 12 brands × 4 engines × 2 prompts × 3 runs, collected 2026-12-15. Measures whether a model describes the same brand consistently across repeated runs, and where it disagrees.

File: `data/entity-test-2026-12-15.csv`

---

## Method

All measurements are mechanical and reproducible. No manual judgement, no paid third-party APIs, no authenticated requests. One crawler User-Agent per run unless stated otherwise. Raw responses are retained alongside the derived scores so any row can be re-checked.

Dataset 2 samples the Tranco daily top-1m list (list date 2026-12-21), taking the first 5,000 domains in rank order — no replacement, no hand-picking. Domains that are plainly infrastructure (`*.arpa`, `doubleclick.net`, `cloudfront.net` and similar) are excluded before sampling.

## Limitations

- **Homepages only** for Dataset 1. Blog, docs and pricing pages can behave very differently.
- **One run per site, one User-Agent.** Some sites serve different HTML to different crawlers or regions.
- **Sitemap check is `/sitemap.xml` only.** A site publishing its sitemap elsewhere is scored as failing.
- **Dataset 1 is representative picks, not a random sample.** Dataset 2 is rank-ordered and not hand-picked.
- **Edge refusals are recorded as `untested`, not `blocked`.** We cannot tell bot management from a policy decision.
- **Unreachable and edge-blocked sites sit outside every denominator.** If those sites skew toward blocking everything, the retrieval-block share is understated. That bias cannot be corrected from outside; it can only be labelled.
- **robots.txt is a declaration, not enforcement.** It says who is permitted, not who was actually stopped.
- **Scores exclude content quality, backlinks and brand signals.** They predict neither rankings nor citation counts.
- **Version note:** Dataset 1 scores come from Audit v1, the 15-check build. The live audit at quonly.com runs 20 checks, so those scores are not directly comparable to what the tool reports today.

## Citation

Quonly, open data (December 2026). https://quonly.com/data

If you cite a specific dataset:

- SaaS AI-readiness benchmark — https://quonly.com/blog/saas-geo-benchmark-us-vs-cn
- robots.txt AI crawler audit — https://quonly.com/blog/robots-txt-audit-5000-sites

## License

Data is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use it, quote it, just credit Quonly and link back.
