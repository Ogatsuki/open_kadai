# open_kadai — Market Research

> Last updated: 2026-04-14

---

## Executive Summary

The space of "connecting social problems with volunteer developers" has **very few direct competitors**, and none that combine all of open_kadai's key elements: non-technical posting, bilingual (ja/en), zero monetization, build-in-public, and casual "hobby circle" participation.

The closest competitor (donate:code) is small-scale and dated. Several adjacent services have shut down or pivoted. This represents a clear market gap.

---

## Competitive Landscape

### Tier 1: Direct Competitors (Problem → Developer Matching)

#### donate:code (donatecode.com)

| Aspect | Details |
|--------|---------|
| **What it does** | Charities/community groups post tech projects, volunteer developers sign up to help |
| **Scale** | Small — ~8 projects posted in 2025 |
| **Tech** | WordPress. Dated UI |
| **Language** | English only |
| **Monetization policy** | Not explicitly stated |
| **Status** | Active but low activity |

**Differentiation from open_kadai:**
- donate:code targets **organizations** (charities, community groups). open_kadai targets **anyone** — including individuals
- No build-in-public requirement
- No GitHub integration or OSS mandate
- No bilingual support
- No "hobby circle" culture — feels more like a job board for volunteers
- UX is heavy (detailed project listing required)

#### SocialCoder (socialcoder.org)

| Aspect | Details |
|--------|---------|
| **What it does** | Matched charities with volunteer developers (UK-based) |
| **Status** | **OFFLINE** — shut down due to UK Online Safety Act concerns (as of 2025) |

**Implication:** A direct competitor has exited the space. The need it addressed still exists.

#### DemocracyLab (democracylab.org)

| Aspect | Details |
|--------|---------|
| **What it does** | Connects civic tech projects with skilled volunteers |
| **Focus** | US civic/democracy projects |
| **Language** | English only |
| **Model** | Project-centric. Projects are typically started by organizations |

**Differentiation:** US-focused, organization-driven. Not designed for individual non-technical problem posters.

---

### Tier 2: Adjacent — Civic Tech Organizations

#### Code for America (codeforamerica.org)

| Aspect | Details |
|--------|---------|
| **What it does** | Partners with governments to build civic tech solutions |
| **Scale** | Massive — $100M+ funding, paid fellowship program, 60+ local chapters (Brigades) |
| **Model** | Institutional. Government partnerships. Paid staff and fellows |
| **Status** | Active, well-funded |

**Why it's NOT a competitor:**
- Requires government partnerships. Individuals cannot post problems
- Fellowship is competitive and paid — not casual volunteering
- Focused on US government services (benefits, tax, criminal justice)
- Not a platform anyone can use — it's an organization you join

#### Code for Japan (code4japan.org)

| Aspect | Details |
|--------|---------|
| **What it does** | Japanese civic tech community. Events, hackathons, Slack community |
| **Scale** | Active Slack community, regular events |
| **Model** | Community-driven. Slack + events. Some government partnerships |
| **Status** | Active. Has paid staff and accepts donations |

**Why it's NOT a competitor:**
- It's a **community**, not a **platform**. No "post a problem → developers come" feature
- Participation requires joining Slack, attending events — higher barrier than open_kadai
- Projects emerge from hackathons/events, not from individual problem postings
- Could be a **partner** rather than a competitor — Code for Japan members may use open_kadai

---

### Tier 3: Adjacent — OSS Discovery Platforms

#### Good First Issue (goodfirstissue.dev)

| Aspect | Details |
|--------|---------|
| **What it does** | Curates beginner-friendly issues from existing open-source projects |
| **Operator** | DeepSource |

**Not a competitor:** Only discovers existing OSS issues. No problem-posting feature. No social impact focus.

#### Up For Grabs (up-for-grabs.net)

| Aspect | Details |
|--------|---------|
| **What it does** | Lists projects with tasks specifically for new contributors |

**Not a competitor:** Same as Good First Issue — discovery only, no problem posting.

#### Ovio (ovio.org)

| Aspect | Details |
|--------|---------|
| **What it does** | Matches GitHub projects with contributors based on skills |
| **Tracking** | Uses Google Analytics, Facebook Pixel, LinkedIn tracking |

**Not a competitor:** General OSS matching, not social-impact focused. Heavy tracking is antithetical to open_kadai's clean ethos.

---

### Tier 4: Adjacent — Funding & Events

#### Gitcoin Grants (gitcoin.co)

| Aspect | Details |
|--------|---------|
| **What it does** | Quadratic funding for public goods (primarily Web3/Ethereum) |
| **Scale** | $67M+ distributed, 5000+ projects funded |
| **Barrier** | Requires cryptocurrency. Web3 knowledge needed |

**Not a competitor:** Funding mechanism, not a problem-posting platform. Crypto barrier excludes non-technical users.

#### Hacktoberfest (hacktoberfest.com)

| Aspect | Details |
|--------|---------|
| **What it does** | Annual (October) event encouraging OSS contributions |
| **Scale** | Massive participation globally |
| **Limitation** | One month per year. Ephemeral. No social-impact focus |

**Not a competitor:** Event, not a platform. But illustrates massive demand for "easy entry to OSS."

#### Catchafire (catchafire.org)

| Aspect | Details |
|--------|---------|
| **What it does** | Matches nonprofits with skilled volunteers (design, marketing, tech) |
| **Model** | Professional skill-matching. Not OSS-focused |

**Not a competitor:** Broader than tech. Not open-source. More like a professional consulting marketplace for nonprofits.

---

## Market Gap Analysis

```
                    Non-technical                    Technical
                    problem posters                  problem posters
                         │                                │
                         │                                │
    ┌────────────────────┼────────────────────────────────┼──────────────┐
    │                    │                                │              │
    │                    ▼                                ▼              │
    │            ┌──────────────┐                 ┌──────────────┐      │
    │            │  open_kadai  │◄───────────────►│  open_kadai  │      │
    │            │  (THE GAP)   │  Same platform  │  (THE GAP)   │      │
    │            └──────────────┘                 └──────────────┘      │
    │                                                                   │
    │  Existing services cover these areas:                             │
    │                                                                   │
    │  ┌─────────────┐  ┌──────────────┐  ┌────────────────────┐       │
    │  │ Code for     │  │ donate:code  │  │ Good First Issue   │       │
    │  │ America/Japan│  │ (small,dated)│  │ Up For Grabs       │       │
    │  │ (org-driven) │  │              │  │ Ovio               │       │
    │  └─────────────┘  └──────────────┘  │ (existing OSS only)│       │
    │                                      └────────────────────┘       │
    │                                                                   │
    │  ┌──────────────┐  ┌──────────────┐                              │
    │  │ Hacktoberfest│  │ Gitcoin      │                              │
    │  │ (annual only)│  │ (crypto req) │                              │
    │  └──────────────┘  └──────────────┘                              │
    └───────────────────────────────────────────────────────────────────┘
```

### What NO existing service provides:

| Feature | Existing services | open_kadai |
|---------|-------------------|------------|
| Non-technical person posts a problem in 30 seconds | ❌ None | ✅ |
| Developers casually join/leave (hobby circle model) | ❌ Most require commitment | ✅ |
| Bilingual (Japanese + English) | ❌ None | ✅ |
| Zero monetization as structural principle | ❌ None explicitly | ✅ |
| Build in Public (all repos public, OSS mandatory) | ❌ donate:code doesn't require | ✅ |
| Modern UX (not WordPress, not Slack-dependent) | ❌ donate:code is WordPress | ✅ |
| No tracking/ads (clean platform) | ❌ Ovio uses GA/FB/LI tracking | ✅ |

---

## Market Demand Signals

### Evidence that demand exists:

1. **Hacktoberfest participation** — Hundreds of thousands of developers contribute to OSS in October alone. Shows massive latent demand for "easy entry to OSS contributions."

2. **Code for Japan community size** — Active Slack community with regular events. Shows Japanese developers are interested in civic tech.

3. **donate:code activity** — Despite dated UX, new projects are still posted in 2025/2026. Proves the problem-posting model works even with poor execution.

4. **"Good First Issue" ecosystem** — Multiple platforms (goodfirstissue.dev, up-for-grabs.net) exist just to help developers find entry points. Shows developers are actively looking for accessible projects.

5. **OSS portfolio demand** — The tech hiring market increasingly values OSS contributions. Developers need real projects, not tutorial clones.

6. **Vibe coding / AI tools proliferation** — Building software is becoming faster and cheaper. The barrier to "just build it" is lower than ever.

7. **SocialCoder shutdown** — Created a vacuum in the charity-developer matching space.

---

## Risks & Mitigations

| Risk | Likelihood | Mitigation |
|------|-----------|------------|
| "Built it but no one comes" — cold start problem | High | First kadais posted by founding team. Promote on Reddit, Medium, X. Seed with 3-5 real problems |
| Developers join but don't finish projects | Medium | Hobby circle model sets expectations. Small project scope encouraged. Stale auto-detection |
| A well-funded competitor copies the idea | Low | Zero-monetization makes this unattractive to VCs. OSS means anyone can fork but community is the moat |
| donate:code modernizes and becomes a real competitor | Low | Their model is org-focused, not individual. Different positioning |
| Code for Japan builds a similar platform | Low | Could become a partner. Their focus is community/events, not platform |

---

## Positioning Statement

**For** non-technical people facing real-world problems that software could solve,
**and** developers seeking meaningful open-source team experience,

**open_kadai** is a bilingual platform where anyone can post a problem and volunteer developers build the solution — fully open-source, fully transparent, with zero monetization.

**Unlike** Code for America/Japan (institutional, high barrier), donate:code (dated, English-only, organization-focused), or Good First Issue (existing OSS only),

**open_kadai** is the only platform where a teacher, office worker, or citizen can describe their problem in 30 seconds and have it built by a community of developers who participate like a hobby circle — no contracts, no money, just people helping people through code.
