# open_kadai — Requirements & Specification (MVP)

> **"Your voice becomes a product. For free."**
> 「あなたの声がプロダクトになります。0円で。」

---

## 1. Project Overview

### Vision

A platform that connects **unsolved social problems** with **developers who want to contribute**.

The world is full of problems that don't get solved — not because they're impossible, but because there's no profit in solving them. Meanwhile, thousands of developers want real team experience, meaningful portfolio projects, and a way to give back.

**open_kadai** bridges this gap.

### Mission

- Anyone can post a problem they face — even if they're not technical
- Developers volunteer to build open-source solutions — gaining real team experience
- Everything is built in public, fully open-source, with zero monetization
- The relationship between problem-posters and developers is **equal** — no money changes hands

### Key Messages

| English | 日本語 |
|---------|--------|
| "Developers who want to contribute to society for free — there are many of them." | 「無料でも社会に貢献したいと思ってる開発者がたくさんいます」 |
| "Problem-posters and developers are equals. No money, so no power imbalance." | 「開発者と課題を出す人は対等。金銭関係がないから対等」 |
| "Your voice becomes a product. For ¥0." | 「あなたの声がプロダクトになります。0円で。」 |
| "Build in Public. Everything in the open." | 「Build in Public。全てオープンに。」 |

---

## 2. Core Principles

### 2.1 Zero Monetization

- **No ads.** No premium plans. No paywalls. Ever.
- Projects born on this platform must be **fully open-source** (MIT or Apache 2.0)
- Platform operating costs are covered by donations only (GitHub Sponsors / Open Collective)
- This is a structural design choice: by removing money, we attract people driven by genuine goodwill
- Users agree to a **pledge** at signup/posting time

### 2.2 Fully Open Source & Build in Public

- The platform itself is open-source
- Every project created through this platform must be hosted on a public GitHub repository
- Development progress, discussions, and decisions are all public

### 2.3 Radical Simplicity for Non-Technical Users

- Posting a problem must take **under 30 seconds**
- No jargon. No technical requirements in the posting flow
- The platform meets people where they are — office workers, teachers, social workers

### 2.4 Equality

- No employer-employee relationship. No client-vendor dynamic
- Problem-posters provide the "what" and "why"; developers decide the "how"
- Communication happens through the platform to protect both parties

### 2.5 The "Hobby Circle" Model (趣味のサークルモデル)

Developer participation follows the model of a **casual hobby circle**, not a work contract:

- **Join freely.** No application, no interview, no commitment. Just click "Join."
- **Leave freely.** Life gets busy? Just stop. No notice required, no guilt, no penalty.
- **Contribute at your own pace.** One PR a month, one hour a week, one-time fix — all valid.
- **No obligations.** There are no deadlines, no deliverables, no SLAs. This is not a job.
- **No liability.** Software is provided "as is" under the MIT license. Contributors bear no legal responsibility for bugs or issues.

This mirrors how real open-source communities work. Most OSS contributors submit a PR and move on. A few stay longer. Projects survive because **people who want to contribute, do** — not because they're forced to.

> Think of it like a university club: free entry, free exit, ghost members welcome. The people who show up are the ones who genuinely want to be there.

**Expectation management for posters:**
Because developers are volunteers with no obligations, **project completion is not guaranteed.** This is clearly communicated to posters at the time of posting:

> "Developers on open_kadai are volunteers. They contribute because they care — not because they're paid. Your project may take time, or development may pause. But your voice is heard, your problem is visible, and someone may pick it up at any time."
>
> 「open_kadaiの開発者はボランティアです。報酬ではなく、想いで動いています。プロジェクトには時間がかかることもあり、開発が一時停止することもあります。でも、あなたの声は届いています。あなたの課題は公開され、いつでも誰かが手を挙げるかもしれません。」

---

## 3. Target Users

### 3.1 Problem Posters (課題投稿者)

**Who they are:**
- Office workers with small workflow frustrations
- Teachers, social workers, NPO staff facing systemic issues
- Citizens who see community problems that software could address
- Anyone — technical or not

**What they get:**
- A real product built for their problem, for free
- Direct input into the development process
- Their voice heard and acted upon

**Technical profile:** Low. May not know what GitHub is. The UX must accommodate this completely.

### 3.2 Developers (開発者)

**Who they are:**
- Junior developers seeking real team/Git experience
- Career changers building a portfolio
- Experienced engineers who want to give back
- Vibe coders who can ship fast with AI tools

**What they get:**
- Real-world team development experience (Git, PR reviews, CI/CD)
- GitHub contribution history (green squares!)
- A meaningful portfolio piece with a social impact story
- Mentoring opportunities (experienced devs reviewing junior PRs)

**Technical profile:** Varies from beginner to senior. Must have a GitHub account.

---

## 4. User Stories

### Problem Poster Flow

```
1. Land on homepage → See value proposition in their language (ja/en)
2. Click "Post a Problem" → Simple 2-step form
3. Sign up with email + password → Agree to pledge
4. Submit problem → Done in 30 seconds
5. Receive email when a developer joins or asks a question
6. Reply to questions via the platform
7. Watch their problem become a real product
```

### Developer Flow

```
1. Land on homepage → See available problems
2. Browse/search/filter problems by category, status, language
3. Click "Join" on a problem → Sign up with GitHub OAuth
4. Agree to pledge (open-source, no monetization)
5. Collaborate with other developers on GitHub
6. Ask the problem-poster questions via platform comments
7. Ship the solution → Problem status moves to "Completed"
```

---

## 5. Functional Requirements (MVP)

### 5.1 Authentication

| Feature | Details |
|---------|---------|
| Poster signup | Email + password via Supabase Auth |
| Developer signup | GitHub OAuth via Supabase Auth |
| Dual role | A user can be both poster and developer |
| Pledge agreement | Required at signup — checkbox confirming open-source & zero-monetization principles |
| Email verification | Required for posters (ensures notification delivery) |

### 5.2 Kadai (課題 / Problem) Management

#### Posting (2-Step Form)

| Step | Field | Required | Notes |
|------|-------|----------|-------|
| 1 | Title | Yes | "What are you struggling with?" / 「何に困っていますか？」 |
| 2 | Description | Yes | "Tell us a bit more" / 「もう少し詳しく教えてください」 |
| 2 | Category | No | Dropdown: Education, Welfare, Government, Environment, Workplace, Community, Other |
| 2 | Images | No | Up to 3 images for illustration |
| 2 | Reference links | No | URLs for context |

- **Language detection:** The posting language (ja/en) is auto-detected or user-selected
- **Stored with language tag:** `original_language` field on the kadai record

#### Kadai Detail Page

Displays:
- Title & description
- Category badge
- Status badge (Open → In Development → Completed)
- Poster info (display name, avatar)
- Participant list (developers who joined)
- GitHub repository link (once development starts)
- Comment thread
- "Join this project" button (for developers)

#### Kadai Lifecycle

```
┌──────────┐   Developer joins   ┌─────────────────┐   Marked complete   ┌───────────┐
│   Open   │ ──────────────────► │ In Development  │ ──────────────────► │ Completed │
└──────────┘                     └─────────────────┘                     └───────────┘
     │                                  │    │
     │       Poster can close           │    │  No activity for
     └─────────────────────────────────►│    │  90 days (auto)
                                        ▼    ▼
                                  ┌───────────┐
                                  │  Closed   │
                                  └───────────┘
                                        │
                                        │  New developer joins
                                        ▼  (can be reopened)
                                  ┌───────────┐
                                  │   Open    │
                                  └───────────┘
```

- **Open:** Waiting for developers. Anyone can join.
- **In Development:** At least one developer has joined. GitHub repo linked.
- **Completed:** Solution shipped. Repo remains public.
- **Closed:** Poster decided to close, or auto-closed after 90 days of inactivity.
  - Closed kadais display a "Stale" badge when auto-closed due to inactivity
  - Any new developer can **reopen** a closed kadai by joining it — giving abandoned projects a second life
  - The code (if any) remains on GitHub regardless of platform status

### 5.3 Participation

**The "Hobby Circle" principle applies here — see Section 2.5.**

- Developers can **freely join** any Open or In Development kadai — one click, no approval needed
- Developers can **freely leave** at any time — no notice required
- First developer to join can optionally become **Project Lead** (manages GitHub repo)
- Multiple developers can participate in one kadai simultaneously
- Participants are listed on the kadai detail page
- If all developers leave, the kadai reverts to "Open" status (waiting for new developers)
- After 90 days of inactivity (no commits, no comments), kadai is auto-closed with "Stale" badge
- A stale/closed kadai can be **reopened** by any new developer joining it

### 5.4 Comments (Public Thread)

- Attached to each kadai
- Visible to all users (public, in the spirit of build-in-public)
- Any authenticated user can post a comment
- Supports text content (Markdown in Post-MVP)
- When a comment is posted, the kadai poster receives an **email notification**

**Why public, not DM:**
- Same question doesn't get asked twice
- Transparency aligns with build-in-public principle
- Simpler to implement
- DM can be added Post-MVP if needed

### 5.5 Search & Filter

| Filter | Options |
|--------|---------|
| Text search | Title and description (full-text) |
| Category | Education, Welfare, Government, Environment, Workplace, Community, Other |
| Status | Open, In Development, Completed |
| Language | Japanese, English |
| Sort | Newest, Most participants, Recently active |

### 5.6 User Profile

| Field | Source | Editable |
|-------|--------|----------|
| Display name | Manual input or GitHub | Yes |
| Avatar | GitHub or uploaded | Yes |
| Bio | Manual input | Yes |
| GitHub username | GitHub OAuth | No (auto) |
| Email | Auth provider | No (hidden from public) |
| Preferred language | User selection | Yes |
| Joined kadais | Computed | No |
| Posted kadais | Computed | No |

### 5.7 Dashboard

Authenticated users see:
- **My Posted Kadais** (for posters) — with unread comment indicators
- **My Joined Kadais** (for developers) — with status and activity
- **Notifications** — unread comments/messages summary

### 5.8 Email Notifications

| Trigger | Recipient | Content |
|---------|-----------|---------|
| New comment on your kadai | Poster | "A developer asked a question about your problem. Your voice shapes the product — please check in!" |
| Developer joins your kadai | Poster | "Great news! A developer has joined your project. Your problem is being solved — for free." |
| New comment on joined kadai | Participants | "New activity on a project you're part of." |

- Sent via **Resend** (3,000 emails/month free tier)
- Users can opt out of email notifications in settings
- Email templates built with **React Email**

### 5.9 Internationalization (i18n)

| Aspect | Strategy |
|--------|----------|
| UI text | next-intl with JSON message files (ja.json, en.json) |
| URL structure | /ja/kadais, /en/kadais (locale prefix routing) |
| Default locale | Auto-detected from browser Accept-Language header |
| User-generated content | Stored in original language. Language tag on each kadai |
| Translation of user content | Post-MVP (AI-assisted translation) |
| Content filtering | Users can filter kadais by language |

### 5.10 Reporting & Moderation

- **Report button** on every kadai and comment
- Report reasons: Spam, Inappropriate content, Monetization violation, Other
- Reports stored in DB for admin review
- Admin panel is Post-MVP; initial moderation via direct DB access
- Repeated violations → account suspension (manual process in MVP)

---

## 6. Screen List

| # | Screen | Route | Auth Required | Description |
|---|--------|-------|---------------|-------------|
| 1 | Landing Page | /[locale] | No | Hero, value proposition, featured kadais, CTA |
| 2 | Kadai List | /[locale]/kadais | No | Searchable, filterable list of all kadais |
| 3 | Kadai Detail | /[locale]/kadais/[id] | No (join/comment requires auth) | Full kadai info, comments, join button |
| 4 | Post Kadai | /[locale]/kadais/new | Yes (poster) | 2-step simple form |
| 5 | Sign Up / Log In | /[locale]/auth | No | Email+password or GitHub OAuth |
| 6 | Dashboard | /[locale]/dashboard | Yes | My kadais, notifications |
| 7 | Profile | /[locale]/profile/[id] | No (edit requires auth) | User info, kadai history |
| 8 | Settings | /[locale]/settings | Yes | Notification preferences, language, profile edit |

---

## 7. Data Model

```mermaid
erDiagram
    USERS {
        uuid id PK
        text email
        text role "poster | developer | both"
        text display_name
        text github_username "nullable"
        text avatar_url "nullable"
        text bio "nullable"
        text preferred_language "ja | en"
        boolean pledge_agreed
        timestamp created_at
        timestamp updated_at
    }

    KADAIS {
        uuid id PK
        uuid poster_id FK
        text title
        text description
        text category "nullable"
        text status "open | in_development | completed | closed"
        boolean is_stale "auto-set after 90 days inactivity"
        text original_language "ja | en"
        text github_repo_url "nullable"
        text[] image_urls "nullable"
        text[] reference_links "nullable"
        timestamp created_at
        timestamp updated_at
    }

    KADAI_PARTICIPANTS {
        uuid kadai_id FK
        uuid user_id FK
        text role "lead | contributor"
        timestamp joined_at
    }

    COMMENTS {
        uuid id PK
        uuid kadai_id FK
        uuid author_id FK
        text content
        timestamp created_at
    }

    REPORTS {
        uuid id PK
        uuid reporter_id FK
        uuid kadai_id FK "nullable"
        uuid comment_id FK "nullable"
        text reason
        text details "nullable"
        text status "pending | reviewed | dismissed"
        timestamp created_at
    }

    NOTIFICATION_PREFERENCES {
        uuid user_id FK
        boolean email_on_comment "default true"
        boolean email_on_join "default true"
        boolean email_on_activity "default true"
    }

    USERS ||--o{ KADAIS : posts
    USERS ||--o{ KADAI_PARTICIPANTS : joins
    USERS ||--o{ COMMENTS : writes
    USERS ||--o{ REPORTS : submits
    USERS ||--|| NOTIFICATION_PREFERENCES : has
    KADAIS ||--o{ KADAI_PARTICIPANTS : has
    KADAIS ||--o{ COMMENTS : has
    KADAIS ||--o{ REPORTS : receives
    COMMENTS ||--o{ REPORTS : receives
```

---

## 8. Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| **Framework** | Next.js 15 (App Router) + TypeScript | Most popular React framework. High learning value for contributors |
| **Hosting** | Vercel | Free tier: 100GB bandwidth. Seamless Next.js integration |
| **Database + Auth** | Supabase (PostgreSQL) | Free tier: 500MB DB, 50K MAU. Auth + DB + Storage unified |
| **UI Components** | Tailwind CSS + shadcn/ui | Copy-paste components, no dependency lock-in. Easy for contributors |
| **i18n** | next-intl | Best App Router i18n library. Type-safe. Server component support |
| **Email** | Resend + React Email | Free 3,000 emails/month. Great DX with React templates |
| **Validation** | Zod | Runtime + type-level validation. Form ↔ API consistency |
| **Testing** | Vitest + Playwright | Unit/integration + E2E. Fast and modern |
| **CI/CD** | GitHub Actions | Free for public repos. Auto-test on every PR |
| **Linting** | ESLint + Prettier | Standard formatting. Contributor-friendly |

### Cost Projection

| Phase | Monthly Cost |
|-------|-------------|
| MVP (< 500 users) | **¥0** (all free tiers) |
| Growth (< 5,000 users) | ~¥10,000 (Vercel Pro + Supabase Pro + Resend) |
| Scale | Covered by GitHub Sponsors / Open Collective |

---

## 9. Security & Privacy

| Concern | Mitigation |
|---------|-----------|
| Email exposure | Emails never shown publicly. Used only for notifications. Protected by Supabase RLS |
| Poster identity | Display name only. No real name required |
| Data access | Supabase Row Level Security (RLS) on all tables |
| Auth security | Supabase Auth handles password hashing, session management, OAuth |
| Content moderation | Report system + manual review |
| GDPR/Privacy | Users can delete their account and all associated data |
| Spam prevention | Email verification required. Rate limiting on posts/comments |

### Row Level Security (RLS) Policies

```
users:
  SELECT → public (profile info only, not email)
  UPDATE → own record only
  DELETE → own record only

kadais:
  SELECT → public
  INSERT → authenticated
  UPDATE → poster only
  DELETE → poster only

kadai_participants:
  SELECT → public
  INSERT → authenticated developers
  DELETE → self (leave project)

comments:
  SELECT → public
  INSERT → authenticated

reports:
  INSERT → authenticated
  SELECT → admin only
```

---

## 10. Post-MVP Roadmap

These features are explicitly **out of scope** for MVP but planned for future iterations:

| Feature | Description |
|---------|-------------|
| AI Translation | Auto-translate kadai titles/descriptions between ja↔en |
| Markdown in comments | Rich text support for technical discussions |
| Direct messaging | Private messages between users |
| Admin dashboard | Web UI for moderation, analytics, user management |
| Skill tags for developers | "React", "Python", etc. for better matching |
| Suggested tech stack | AI-suggested technology recommendations for kadais |
| Progress tracking | Milestone/roadmap display on kadai detail page |
| GitHub integration | Auto-sync repo activity, show PRs/issues on kadai page |
| Upvoting/prioritization | Community voting on which kadais to tackle first |
| Mentor matching | Pair experienced devs with beginners on projects |
| Mobile app | React Native or PWA |
| Accessibility audit | WCAG 2.1 AA compliance |

---

## 11. Naming & Branding

| Element | Value |
|---------|-------|
| Project name | **open_kadai** |
| Tagline (EN) | "Your voice becomes a product. For free." |
| Tagline (JA) | 「あなたの声がプロダクトになります。0円で。」 |
| Domain | TBD |
| GitHub org | TBD |
| License | MIT |

---

## Appendix A: Pledge Text

### English

> **open_kadai Pledge**
>
> By participating in open_kadai, I agree to the following:
>
> 1. All projects will be **fully open-source** under an OSI-approved license
> 2. I will not monetize any project created through this platform (no ads, no paid features, no commercial licensing)
> 3. I will communicate respectfully with all participants
> 4. I understand that problem-posters and developers are **equals** — this is not a client-vendor relationship
>
> Operating costs may be covered by community donations, but no individual or organization shall profit from projects on this platform.

### 日本語

> **open_kadai プレッジ（誓約）**
>
> open_kadaiに参加するにあたり、以下に同意します：
>
> 1. 全てのプロジェクトはOSI承認ライセンスの下で**完全にオープンソース**とします
> 2. このプラットフォームで生まれたプロジェクトで収益化は行いません（広告、有料機能、商用ライセンスなし）
> 3. 全ての参加者に対して敬意を持ってコミュニケーションします
> 4. 課題投稿者と開発者は**対等**であり、クライアントとベンダーの関係ではないことを理解します
>
> 運営費はコミュニティの寄付で賄いますが、個人や組織がこのプラットフォームのプロジェクトから利益を得ることはありません。

---

## Appendix B: Email Templates (Content Drafts)

### New Comment Notification (to Poster)

**Subject:** 💬 A developer asked about your problem — "{{kadai_title}}"

**Body:**

> Hi {{display_name}},
>
> A developer left a comment on your kadai: **"{{kadai_title}}"**
>
> "{{comment_preview}}..."
>
> Your input helps shape the product. It's being built for free — by developers who care.
>
> → [View & Reply]({{kadai_url}})
>
> — open_kadai

### Developer Joined Notification (to Poster)

**Subject:** 🎉 A developer joined your project — "{{kadai_title}}"

**Body:**

> Hi {{display_name}},
>
> Great news! **{{developer_name}}** has joined your project: **"{{kadai_title}}"**
>
> Your problem is becoming a real product — built by volunteers, fully open-source, completely free.
>
> → [See your project]({{kadai_url}})
>
> — open_kadai
