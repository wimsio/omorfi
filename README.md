
<img  alt="image" src="https://github.com/user-attachments/assets/431ed763-98d8-4f44-9ad4-f7fa51cee4be" /></br>

- Title: "Ai Digital Content, Cardano & Blockchains"
- Subtitle: "Omorfi Platform — Functional, Technical and Operational Specification"
- Author: "Bernard Sibanda"
- Company: "Coxygen Global Pty Ltd"
- Date: "12-12-2026"
- License: "MIT Licence"
- Version: "Specification 1.0 · Omorfi Next source baseline v2.8.12"
- Lang: en

# Ai Digital Content, Cardano & Blockchains

## Omorfi Platform — Functional, Technical and Operational Specification

**Author:** Bernard Sibanda  
**Company:** Coxygen Global Pty Ltd  
**Date:** 12-12-2026  
**Licence:** MIT Licence (specification and covered software only; does not override creators' content rights)  
**Document edition:** 1.0  
**Application baseline:** Omorfi Next v2.8.12, Build 1  
**Website:** [https://omorfi.me/](https://omorfi.me/)  
**Classification:** Public technical/product specification with an explicit implementation-status audit.

> **Evidence and status notice.** This document is based on the latest packaged Omorfi Next v2.8.12 PHP, CSS, JavaScript, SQL and release notes, together with the owner's screenshots and report that the domain-root site recovered after restoring its shared `inc/` directory on 12 December 2026. A feature marked **Implemented in source** has an identified code path or schema; it is **not** a claim of independent production end-to-end acceptance. A feature marked **Gated** has checks or interfaces but needs external verification, payment, moderation or configuration. **Planned / unverified** means no demonstrated live integration. Source paths and independent references are catalogued in Section 33. [S01–S04]

# Table of Contents

1. [Executive overview](#section-01)
2. [Mission, scope and design principles](#section-02)
3. [Release baseline, evidence and status taxonomy](#section-03)
4. [Platform actors and user journeys](#section-04)
5. [Identity, registration and account security](#section-05)
6. [Experience, navigation, localisation and accessibility](#section-06)
7. [Public Reels and media discovery](#section-07)
8. [Video uploads, moderation and interaction](#section-08)
9. [Music, singles, albums and cover art](#section-09)
10. [Official English and French contest music](#section-10)
11. [Media editing, deactivation, Trash and revisions](#section-11)
12. [Creator Hubs & Studios directory](#section-12)
13. [Community Messenger and discussion rooms](#section-13)
14. [Contests, voting and settlement gates](#section-14)
15. [Marketplace, selling and creator jobs](#section-15)
16. [Membership plans and internal MORF credits](#section-16)
17. [Referrals, earnings and withdrawals](#section-17)
18. [Advertising, donations and platform revenue](#section-18)
19. [Creator, user and owner dashboards](#section-19)
20. [Notifications, contact, reporting and moderation](#section-20)
21. [KYC, DID, privacy and data governance](#section-21)
22. [Coxy Wallet, Cardano, Midnight and other chains](#section-22)
23. [System architecture and module boundaries](#section-23)
24. [Data entities, media storage and audit history](#section-24)
25. [Security requirements and threat controls](#section-25)
26. [Deployment, domain-root migration and PWA updates](#section-26)
27. [Performance, scalability and reliability](#section-27)
28. [Quality assurance and acceptance tests](#section-28)
29. [Known gaps, risks and production readiness](#section-29)
30. [Roadmap and phased integrations](#section-30)
31. [Operations, governance and change control](#section-31)
32. [Glossary](#section-32)
33. [References and evidence inventory](#section-33)
34. [MIT licence and intellectual-property boundaries](#section-34)

<img  alt="image" src="https://github.com/user-attachments/assets/ad90ed1d-397b-49e8-badb-f45e7422998b" />

<a id="section-01"></a>
# 1. Executive overview

Omorfi is a mobile-first digital creative community and evolving creator-economy platform operated under the Coxygen Global Pty Ltd umbrella. Its primary product loop is **discover a short Reel, interact with the creator, explore music or a full commercial work, and participate in a moderated community**. The broader roadmap connects creators and audiences to verified marketplace transactions, memberships, education, contests, privacy-preserving identity and blockchain-based settlement. The platform has been developed in a progressive PHP/MySQL Next application rather than a single monolithic smart-contract product. [S01–S03]

The v2.8.12 source includes account registration and email verification, a Reels feed, original MP4 submissions, music singles and albums, approved media playback and entitlement-aware downloads, recoverable media Trash, bilingual official contest songs, searchable Marketplace and creator jobs, a moderated Messenger-style Community, referral qualification, administrator dashboards and a directory of 20 independent AI video/music tools. It also includes interface scaffolding for KYC, wallet discovery, contest escrow checks, MORF internal credits and subscription administration. The presence of these modules does not mean that live payment processing, automated cryptocurrency transfers, native DID issuance or real on-chain escrow settlement has been completed. [S02–S14]

The current public domain is `omorfi.me`. The owner reported a functioning application after moving the Next files into the domain root and restoring essential legacy `inc/` code; this establishes that the missing shared bootstrap caused the earlier HTTP 500 error. It does not establish full production acceptance for all routes or for previously installed `/next/` PWAs. [S13]

**Strategic objective.** Omorfi should grow as a trusted, creator-centric discovery, participation and eventual commerce platform. It should not claim verified financial or blockchain functionality until those boundaries are actually connected, security-reviewed and independently reconciled.

<a id="section-02"></a>
# 2. Mission, scope and design principles

## 2.1 Product mission

The mission is to lower barriers for musicians, video creators, educators, filmmakers, schools and community organisers to publish work, receive meaningful engagement, find useful AI creation services, and ultimately monetise eligible products. Short Reels are promotional discovery assets. Music pages are dedicated listening destinations. Marketplace listings represent paid full works, licences, digital packages or professional services.

<img  alt="image" src="https://github.com/user-attachments/assets/ddb627d4-8d8a-4fc3-9c61-1bed5add72ef" />

## 2.2 Scope of this specification

This specification describes the application represented by the v2.8.12 source package and the root-migration event reported on 12 December 2026. It identifies existing interfaces, entity relationships, security gates, migration dependencies and acceptance requirements. It also records the intended meaning of features whose implementation is incomplete or conditional. It is not a proof of regulatory compliance, a contract audit or an independent security penetration-test report.

## 2.3 Product principles

**One registration.** An email-verified account receives basic Creator access without a second Creator-profile registration. Higher-risk roles, including Seller and Contest Organiser, remain separately approved. **Originality and creator rights.** New submissions use locally uploaded original media, mandatory AI/originality labels, and existing reuse-licence declarations. **Moderation before exposure.** Submitted and replaced media returns to review. **Privacy by design.** The application should expose only necessary public metadata, especially for identity, payment and messaging. **Independent financial proof.** A user action or transaction hash is not itself settlement proof. **Honest status.** Internal credits and unverified integrations must never masquerade as exchange-traded assets or live on-chain capabilities. [S04–S12]

<a id="section-03"></a>
# 3. Release baseline, evidence and status taxonomy

## 3.1 Traceable release evolution

| Version group      | Notable source change                                                                                                          | Current posture                                                       |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------- |
| v2.8.3–v2.8.6      | Reels, reactions, profile/creator dashboards, Marketplace routes, legacy-video migration and ownership gates                   | Implemented in source; site-visible flows observed in screenshots     |
| v2.8.7–v2.8.8      | Music, earnings and KYC foundations; Messenger-style Community, groups, private chats and moderation                           | Implemented in source; live acceptance not comprehensively reproduced |
| v2.8.9             | Advertisement slots, mobile Reel navigation, theme refinement and external studio access                                       | Implemented in source; revenue settlement not automated               |
| v2.8.10 Builds 1–6 | MP3 singles and albums; PWA update footer; account, referral and notification improvements; official English/French recordings | Implemented in source; local tests and documented staging checklist   |
| v2.8.11            | Media editing and replacement; reversible Trash and revision history; subscription requests and MORF closed-loop credits       | Implemented in source; no automatic billing                           |
| **v2.8.12**        | Unified Creator Hubs & Studios directory, 20 seeded providers, ratings, reviews, suggestions and signed member redirects       | Implemented in source; affiliate partnerships not yet activated       |

## 3.2 Status language used throughout

| Status                    | Evidence standard                                                                                            | Interpretation                                                     |
| ------------------------- | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------ |
| **Observed**              | A user screenshot or explicit report of a successful live interaction                                        | Demonstrated for that limited scenario only                        |
| **Implemented in source** | An identified PHP/JS route and supporting schema or release notes                                            | The design/code exists; production behavior still requires testing |
| **Gated / partial**       | Route exists but relies on administrator approval, external receipt, a migrated table or a pending connector | It must not be presented as fully available for general use        |
| **Planned / unverified**  | Design direction, documentation or UI placeholder without independent end-to-end evidence                    | No production capability should be claimed                         |

The status terms are deliberately conservative because source syntax checks, standalone rendered fixtures and seeded data do not prove successful operation under live hosting permissions, sessions, financial transactions and browser policies. [S13–S14]

<a id="section-04"></a>
# 4. Platform actors and user journeys

Omorfi serves visitors who wish to watch and browse; verified members who wish to react, comment, discuss and review; creators who publish licensed media; paid members who request enhanced access; approved sellers and contest organisers; moderators who enforce community and content rules; and the Platform Owner who manages financial/affiliate settings and broad platform policy. These identities should be treated as combinations of account state, capability grants and membership entitlements—not a single unrestricted role.

<img  alt="image" src="https://github.com/user-attachments/assets/d0f8485c-d577-4014-90df-a74b3c3ece2d" />

**Figure 1 — Platform context and trust relationships.**

<!-- DIAGRAM:01-platform-context -->
```mermaid
flowchart LR
  V[Visitors: discovery] --> O[Omorfi PHP platform]
  M[Verified members] --> O
  C[Creators] --> O
  A[Moderators and owner] --> O
  O <--> DB[(MySQL / MariaDB)]
  O <--> ST[(Private media storage)]
  O <--> PWA[PWA shell and update control]
  O --> EXT[Independent AI studios]
  O -. future verification .-> F[Wallet / Escrow / Fiat providers]
```

## 4.1 Visitor to creator

A new visitor may inspect published Reels, public music listings and studio-card statistics. Registration gathers account information and establishes one member identity. Email verification promotes the member into the basic Creator experience; there is no required second Creator Profile registration. The member may then submit a Reel or single, join moderated chat, manage existing media and view personal statistics. Public posting remains conditional on applicable licence declarations and content approval.

## 4.2 Creator to commercial seller

Creating content does not automatically authorise sales. Commercial users may need an eligible Standard membership, KYC1 approval and the relevant seller or organiser capability. A full movie, album, tutorial or digital bundle belongs in Marketplace, whereas a Reel provides a short promotional path to it. The actual settlement, merchant fulfilment and any applicable financial verification are distinct from the listing workflow.

<a id="section-05"></a>
# 5. Identity, registration and account security

## 5.1 Registration and verification

The Creator account route is `index.php?p=hub`; although its visible navigation was consolidated under Creator Hubs & Studios, the underlying `p=hub` registration, sign-in and password-recovery functionality was intentionally preserved. Accounts require email verification before privileged user actions. Registration implements a minimum strong password length of 10 characters and an optional stronger password generator. A CAPTCHA and server-side request limits reduce automated abuse, while the site uses visible modal feedback for important actions rather than placing all notices outside the mobile viewport. [S02–S04]

## 5.2 Single Creator identity

An email-verified member obtains basic Creator access automatically. Profile picture, biography and additional presentation fields are optional; they are not a second identity-registration step. Owners who also publish content use an **explicitly linked verified administrator Creator account**. The owner login is an administrative identity and is not silently treated as verification of an unrelated member email. A legacy-account claiming process supports migration without issuing permissions merely because someone knows an email address.

## 5.3 Sessions, account recovery and cooldowns

The PHP application uses server-side sessions and a shared root participation/bootstrap dependency. Sign-in, sign-out and password recovery are separate flows; cooldown responses give users a retry period after repeated attempts. Role checks are server-enforced. Password changes and account recovery require their own verification controls and must not depend on a hidden success message. Account access during the root migration depends on retaining the original shared `inc/` and `api/` modules. [S03, S13]

**Figure 2 — Identity and membership gates.**

<!-- DIAGRAM:02-identity-permissions -->
```mermaid
flowchart LR
  G[Visitor] --> R[Register + CAPTCHA]
  R --> V[Verify email]
  V --> F[Free + Creator]
  F --> P[Independent payment verification]
  P --> B[Basic: downloads]
  P --> S[Standard: commerce eligibility]
  S --> K[KYC1 + separate role approval]
```

<img  alt="image" src="https://github.com/user-attachments/assets/431c13d2-df41-4daa-8bbc-350c40da7472" />

<a id="section-06"></a>
# 6. Experience, navigation, localisation and accessibility

## 6.1 Main navigation

The application exposes the principal areas Home, Reels, Music, Contests, Marketplace, Creator Jobs, Earn (MORF), Plans, Community and Creator Hubs & Studios. Account-dependent entries lead to Profile, My Entries, dashboards, owner tools and administration. The page router uses an allowlist of permitted `p=` values and passes the language through links. [S02]

## 6.2 English, French and theme support

English and French labels, flags, selected-language URLs and multilingual official-song destinations are included. The interface uses responsive dark/light themes with aurora backgrounds, MORF artwork, category icons and mobile-first controls. Dark panels must retain light readable text even in light theme; the source includes targeted contrast CSS from the Build 4 fix. This is a style implementation, not a formal WCAG conformance certification. [S02, E05]

## 6.3 Mobile feedback and progressive web app

The web manifest, service worker, public release version endpoint and footer **Update Version** action form the PWA update pathway. The footer identifies the running build; clients may compare it with the no-cache server version and request a service-worker update. A page-load indicator and modal notices improve the visibility of registration and moderation outcomes. Installed PWAs are sensitive to service-worker scope and cache lifetime, especially during a path move from `/next/` to `/`. [S13, E06]

<a id="section-07"></a>
# 7. Public Reels and media discovery

## 7.1 Feed presentation

The public Reels page displays a centred vertical player, navigation controls, audio control, creator identity, title, publication metadata and engagement actions. Adjacent navigation provides All, Popular, Contest, Music, Community and Jobs filters. The feed supports scrolling or swiping, previous/next navigation and cycling back to the beginning at the end. Screenshots supplied by the owner show an actively playing Reel and a populated sidebar, demonstrating the interface for the photographed scenario. [S02, S15]

## 7.2 Engagement and discovery metrics

Published Reels expose view counts, hearts, thumbs-up and moderated comment counts. The Popular filter sorts based on recorded Reel views in the application. Creator dashboards and libraries display per-item engagement. The view-counting service is intended to avoid inflating counts through every frame or repeated event; exact fraud-resistance on production traffic must be verified separately. Verified users are prevented from hearting, liking/rating or following their own content through frontend and server rules. [S05]

## 7.3 Short promotional content versus full products

The product boundary is deliberate: **Reels are teasers**, while complete music products, films, albums, tutorials, courses and licences belong in the Music area or Marketplace. A creator may associate an approved Reel with a Marketplace listing, offering the viewer a path to browse the full commercial work. This link does not by itself prove that a purchase was completed or that the creator owns the underlying rights.

<a id="section-08"></a>
# 8. Video uploads, moderation and interaction

## 8.1 MP4 submissions

The creator upload experience starts with category selection so the interface can route users into video or audio workflows. New video uploads use original MP4 files and appropriate rights/reuse declarations. The documented Reel limit is three minutes and 100 MB for new/replacement MP4s, with five new video slots per creator per calendar month; replacements do not consume an additional slot. New external YouTube/TikTok links are not accepted as original submissions, though a restricted legacy-playback/migration path was retained for previously published records. [S05]

## 8.2 Moderation and publication

A submitted video is initially pending, requires appropriate licence acknowledgement, and must be approved by an authorised moderator before appearing in the public feed. Replacement media is resubmitted for review. Video storage uses application-controlled keys, checks file structure/header metadata and prevents public listing of missing local assets. Content may be hidden, reported or marked sensitive, and public Reel playback respects those statuses. [S05]

## 8.3 Comments and reactions

Verified members can react and comment; guests receive sign-in prompts for protected actions. Comments are stored with visible/moderated states. A previously observed double-dialog problem was addressed by closing the native comment panel before displaying SweetAlert2 confirmation. Reactions should be protected from self-voting, duplicate calls, stale sessions and coordinated activity. Reports go to moderation rather than directly causing arbitrary deletion. [S05]

<img  alt="image" src="https://github.com/user-attachments/assets/af91be29-6c6c-49a0-83dd-e45f51e17b65" />

<a id="section-09"></a>
# 9. Music, singles, albums and cover art

## 9.1 MP3-first music model

Music is a first-class audio media type, not an MP4 video disguised as a song. When a creator selects Music, the form expects MP3 rather than MP4 and collects title, description, authorship/originality tag and cover art. Supported tags are `ai`, `ai-enhanced`, `original`, `ai-assisted`, `original-ai-improved` and `other`. These are creator declarations, not cryptographic provenance proofs. [S06]

## 9.2 Singles and bulk album creation

A creator may publish one single or create an album with a title, description, cover image, release type and multiple MP3 tracks. Track ordering and per-track metadata are stored in dedicated audio tables. The catalogue allows visitors to discover approved singles and albums and listen without downloading. The listening interface includes play counts, likes, comments, reports and filters, with owner-specific management available to the creator. [S06]

## 9.3 Artwork and streaming

Published cover artwork is served through `music_cover.php`, not an unsafe direct directory URL. This was added after a live music-cover `403 Forbidden` report and preserves restricted filesystem permissions for the uploads directory. Cover cards are square, permit enlarged previews and provide plan-gated original-image downloads. For old tracks whose covers are absent, the UI uses a known fallback. MP3 streams pass through `music_stream.php`, which should support appropriate Range responses for seeking; a `0:00 / 0:00` player indicates a transport/format failure to investigate. [S06]

## 9.4 Download versus playback

Music playback is distinct from an original-file download. The download endpoint checks that media is published, that the requester is authenticated and that an active plan authorises the particular asset. This is **entitlement gating, not digital rights management (DRM)**: publicly streamed media remains technically capturable by sufficiently capable clients. Rights holders must not be promised unbreakable copy protection. [S07]

<a id="section-10"></a>
# 10. Official English and French contest music

Omorfi Next includes a separate official contest-song library containing **four original English MP3s and four French MP3s**, plus two corresponding lyric sheets and one licence/rules document per language. These files were recovered from earlier Omorfi releases and placed in `assets/official-songs/`, with a manifest recording names and integrity hashes. The page supports language selection, inline audio listening and licensed MP3/lyrics downloads. [S08]

The previously established contest licence makes these particular tracks freely available for the contest; they are not retroactively placed behind the Basic or Standard subscription gate. An old English page showed further recordings numbered 5–10, but those files were not present in the recovered archive; an optional verified-file importer is supplied instead of fabricating missing recordings. The ownership and permitted reuse of all contest recordings must continue to follow their specific licence documents, not the MIT code licence.

<a id="section-11"></a>
# 11. Media editing, deactivation, Trash and revisions

## 11.1 Non-destructive editing

Users can update the title and allowed metadata of their own Reels, singles, album tracks and albums. They may replace MP4 or MP3 media, revise a cover or deactivate the publication. Replacements retain the original media identity and interaction history, while a new moderation step prevents unreviewed content from appearing under an already trusted entry. [S07]

## 11.2 Reversible Trash

The media lifecycle module uses tombstone records in `omx_media_trash` and private revision records in `omx_media_revisions`. Moving a Reel, single, album track or album to Trash removes it from public discovery without destructively erasing its database identity, historical reactions or records. Restore returns the item to **pending**, not immediately to published. Deleting one album track does not automatically discard all other tracks; however, its parent may need re-review for catalogue consistency. [S07]

**Figure 3 — Moderated lifecycle and reversible Trash.**

<!-- DIAGRAM:03-media-lifecycle -->
```mermaid
flowchart LR
  A[Create MP4 or MP3] --> B[Validate metadata, licence and file]
  B --> C[Pending human review]
  C -->|Approved| D[Published]
  C -->|Hold| E[Hidden]
  D -->|Edit / replace| C
  D -->|Deactivate| E
  E -->|Resubmit| C
  D --> T[Trash tombstone]
  E --> T
  T --> R[Restore]
  R --> C
```

## 11.3 Exceptional integrity constraints

Media with verified contest votes or linked donations cannot simply be replaced in a manner that would alter the public meaning of a vote or payment. The application blocks inappropriate MP4 replacements for these cases. Revision storage is not an unlimited legal archive; retention, storage quotas, deletion appeals and disaster recovery still need an adopted operational policy.

<a id="section-12"></a>
# 12. Creator Hubs & Studios directory

<img  alt="image" src="https://github.com/user-attachments/assets/f33daffd-f93e-41a9-8a7d-fb78f1f83c8d" />

## 12.1 Product definition

The v2.8.12 directory combines the former Creator Studio and visible Creator Hub navigation into **Creator Hubs & Studios** while retaining `p=hub` as the authentication route. This directory is a discovery and community-evaluation product for independent AI creation services. It does **not** generate AI video or music itself, embed proprietary third-party generation software or claim a commercial partnership. [S09]

## 12.2 Curated initial catalogue

The seeded catalogue contains **11 video tools**—Krea, Leonardo AI, Runway, Pika, Luma, HeyGen, Synthesia, InVideo AI, PixVerse, Kaiber and ACT3 AI—and **9 music/audio tools**—Suno, Udio, SOUNDRAW, AIVA, Beatoven.ai, Boomy, Mubert, ElevenLabs Music and Loudly. Each entry has descriptive metadata and access through a controlled outbound route. This is the catalogue seeded in the source, not a guarantee that each provider's plans, capabilities or affiliate scheme remains unchanged. [S09]

## 12.3 Ratings, reviews, suggestions and neutrality

Guests see service names, public descriptions and aggregate rating/comment counts. Verified members may read moderated review text, submit one review per service and suggest further services; submissions stay pending until an administrator approves them. Star averages reflect actual published member feedback; empty services are **unrated**, not given invented promotional stars. Negative but compliant experience reports should not be removed merely because they criticise a provider.

## 12.4 Authentication-protected links and affiliate disclosures

Provider destinations are resolved through a server-side, signed, session-bound redirect. An anonymous page does not embed raw destination/referral URLs in its cards, although any public provider can still be discovered independently. The owner may later configure a provider-domain affiliate URL after receiving partnership approval; those URLs are not active by default, must meet strict HTTPS/domain rules and require a disclosure on affected cards. Review scores must not be boosted because a provider pays a commission. [S09]

**Figure 4 — Studio discovery, reviews and outbound trust.**

<!-- DIAGRAM:05-studios-trust -->
```mermaid
flowchart LR
  G[Guest sees catalogue + public counts] --> M[Verified Omorfi member]
  M --> R[Read and submit reviews]
  R --> A[Admin moderation]
  M --> T[Signed server-side redirect]
  T --> P[Independent provider website]
  O[Owner-approved affiliate link] -. optional after approval .-> T
```

The directory must clearly state that Omorfi is an independent listing and evaluation venue, not an endorser or guarantor of provider security, billing, licensing, suitability or output quality. Users must follow each provider's own terms and exercise appropriate judgement.

<a id="section-13"></a>
# 13. Community Messenger and discussion rooms

## 13.1 Three-column conversation experience

Community is designed as a contemporary messenger rather than a static guestbook. Its desktop layout separates a searchable conversation list, a central message timeline and a discovery panel for groups; the same controls collapse into mobile navigation. The current source supports public topic rooms, custom groups, member lists, joining/leaving, message replies, timestamps and restricted private one-to-one messages. The application uses polling at approximately five-second intervals for near-real-time updates; it is not a WebSocket or end-to-end encrypted messaging service. [S10]

## 13.2 Posting, presence and moderation

Verified members may post and reply, with additional image-sharing controls in public groups. Guests can inspect allowed public information but cannot post. Basic presence indicators represent activity recency rather than a cryptographic proof that someone is actively viewing the page. Community moderators may hide abusive posts, respond to reports and temporarily mute members; private messages are not a public moderation stream, and a reported DM must be scoped to a recipient-authorised complaint. Blocking and reporting should be checked on the server before message delivery.

## 13.3 Discussion privacy and abuse resistance

The server validates membership, role, room access and message safety independently of the displayed buttons. Rate limits, mute states, block relationships and output escaping are particularly important for group invitations, images and private chats. Chat data requires a retention policy, audit access rules, spam controls and an incident response process. A future migration to WebSockets or push delivery must preserve the same authentication, moderation and access-control checks instead of treating a persistent connection as sufficient authority.

<a id="section-14"></a>
# 14. Contests, voting and settlement gates

## 14.1 Contest Studio and rules

Omorfi includes a structured Contest Studio for contest drafts and owner/moderator review. The source accepts title, description, rules, category, language, accepted media types, prize structure, entry fee, minimum paid entrants, dates, reward notes and visibility settings. Organisers require the appropriate capability, and commercial contest actions are additionally restricted by the Standard commerce entitlement. Legacy contests and the historical official-song creative competition are represented separately from future on-chain escrow-backed contests. [S11]

## 14.2 Payment and escrow are separate from publication

A scheduled or published contest must not be mistaken for a financially funded contest. The source's financial gate requires an independently verified escrow state, contract identifier, lock transaction, verified eligible identities and confirmed paid-entry records before financial stages can proceed. A user-supplied hash or browser “wallet connected” state is explicitly insufficient. The minimum-entry threshold and organiser-defined delay affect the transition into the running state; unverified receipts cannot create valid paid-entry count. [S11]

**Figure 5 — Contest finance: fail-closed verification.**

<!-- DIAGRAM:04-contest-trust -->
```mermaid
flowchart LR
  A[Organiser draft + rules] --> B[Moderator publication review]
  B --> C[Independently verified escrow]
  C --> D[Verified identities and eligibility]
  D --> E[Verified payment receipts and threshold]
  E --> F[Start after required delay]
  C -. missing proof .-> X[Blocked / awaiting escrow]
  D -. missing proof .-> X
  E -. missing proof .-> X
```

## 14.3 Voting integrity and contract scope

Voting eligibility, duplicate prevention, paid votes and settlement are not interchangeable. A test or classroom Compact `vote` or `escrow` file from a separate Coxy toolkit is **not** a production Omorfi contract. A real integration would require independent code audit, anti-sybil controls, chain selection, a funding/reconciliation adapter, signed receipts, contract upgrade policy, refunds, disputes and clear disclosures to participants. This is a **Gated / planned** financial layer, not established live custody or settlement. [S11, E07–E08]

<a id="section-15"></a>
# 15. Marketplace, selling and creator jobs

## 15.1 Marketplace catalogue

The Marketplace area separates listing discovery from completed payment. It includes listing categories, filters and search, product cards, seller-oriented details, favourites, a purchase-request/cart pathway, and creator job postings with applications. Digital goods may be music, full videos, films, courses, tutorials, licences, templates or services. An approved Reel can serve as a trailer to the full product. The presentation uses MORF internal quote information where applicable but must not present an unverified quote as settled cryptocurrency payment. [S12]

## 15.2 Seller eligibility and moderation

Selling is a higher-risk action than viewing or publishing a free Reel. The source applies an account capability model, membership access and KYC review where configured. Standard membership means eligibility to apply for commerce, **not** automatic seller approval. Products and jobs remain subject to moderation, and publication status should reflect approved offers rather than illustrative products. A submitted purchase request must not result in delivery unless the actual payment provider or administrator can independently reconcile the receipt.

## 15.3 Orders, payments and fulfilment

The data layer includes order, order-item, payment and payment-provider configuration entities. The existence of these tables and APIs is a foundation for future checkout, not evidence of a production transaction gateway. Refunds, taxes, licenced-download fulfilment, payout holds, merchant disputes and chargebacks require product and legal decisions before broad sales activation. Payment callbacks or webhooks must authenticate the provider, avoid replay, and update an order idempotently.

<a id="section-16"></a>
# 16. Membership plans and internal MORF credits

## 16.1 Plan catalogue

The source maintains the following membership policy. All users begin on Free; Basic and Standard are subscription requests requiring independent payment confirmation. Custom is a negotiated institutional arrangement. [S07]

| Plan         | Price per month | Internal service credits | Principal entitlement                                                              | Commerce                                             |
| ------------ | --------------- | ------------------------ | ---------------------------------------------------------------------------------- | ---------------------------------------------------- |
| **Free**     | $0              | 0 MORF                   | Browse public Reels/music and ordinary free community participation                | Not permitted                                        |
| **Basic**    | $5              | 500 MORF                 | Free features plus approved Reel/music/cover downloads and eligible contest access | Not permitted                                        |
| **Standard** | $10             | 1,000 MORF               | Basic features and possible commercial participation                               | Requires KYC1 and separate seller/organiser approval |
| **Custom**   | Negotiated      | Negotiated               | Organisation- or school-specific agreement                                         | Explicit contract and review required                |

The accounting statement is **1 MORF = US$0.01 of in-platform service-credit pricing**, not a quoted external token price. A $5 Basic plan consequently corresponds to **500** service credits, and a $10 Standard plan to **1,000**. These credits are implemented as closed-loop records; they are not public-chain MORF coins, exchange-listed assets, transferable digital securities, cash-redeemable balances or a guarantee of investment value.

## 16.2 Entitlement and activation flow

A Free member can request an upgrade. The request is recorded as pending and does not charge a card, activate a plan or issue credits. An authorised administrator independently checks payment evidence and records a unique reference before activating a one-month entitlement. The append-only service-credit ledger is designed to prevent duplicate issuance from the same reference. No automatic recurring billing, confirmed live processor or blockchain payment was demonstrated in the v2.8.12 source. [S07]

## 16.3 Download enforcement

The active Basic/Standard entitlement is checked by the server-side MP3, cover-art and MP4 download handlers, not solely by hiding a download button. The handler must additionally check publication and rights status. Original official competition songs are a deliberately free exception under their separate licence. Plans do not confer a right to redistribute copyrighted media beyond the underlying licence.

<a id="section-17"></a>
# 17. Referrals, earnings and withdrawals

## 17.1 Referral attribution

Each verified member can view and copy a personal referral URL from the top of the Earn pages. The platform owner also has a configured default referral code where a new member has no personal referral source. A referral establishes attribution and eligibility tracking; registration by itself is not sufficient to qualify for the proposed incentive. [S04]

## 17.2 Anti-spam qualification rule

A referred person must verify email, publish an original MP4 reviewed by Omorfi, and obtain **at least 10 hearts from distinct verified members OR 10 thumbs-up reactions from distinct verified members on the same Reel**. The two reaction types are not summed. The creator's own reactions, the referrer's own reactions, suspended/unverified participants and other excluded activity should not count. This makes the $1 USDCx reward an **eligible proposed reward**, subject to Platform Owner anti-fraud review, not an automatically paid bounty.

## 17.3 Earnings and withdrawal state

The Earnings page separates referral counts and statuses such as registered, qualified, approved, held and rejected. The source contains a manual crypto withdrawal-request model that asks for a self-custody receiving address, but no verified automatic USDCx or multi-chain payout engine is established. User balances, approved but unpaid rewards and actual paid transactions must remain separate in UI and accounting. With no payment connector, Omorfi must not send “payment completed” notices or make an on-chain payout claim.

<a id="section-18"></a>
# 18. Advertising, donations and platform revenue

## 18.1 Approved advertising inventory

Omorfi includes an advertiser submission workflow with designated placement selection and moderator/owner review. Planned inventory includes Home showcase, Reels sidebar, Marketplace sidebar and Creator Studio. Only approved creatives should appear, clearly identified as **Sponsored**; advertiser-provided arbitrary scripts and tracking pixels are not a part of the described implementation. Pricing, billing, impression certification and advertiser campaign settlement remain incomplete. [S04]

## 18.2 Donations and multi-chain options

Donation pages and administrative records support potential creator or platform donations across Cardano and other chains. Donation addresses and QR codes must be verified before publication, and a displayed destination or reported hash must not be treated as confirmed paid support. The source preserves a verification path and reporting records, but a comprehensive independently reconciled multi-chain donation ledger is not demonstrated. Account donation history can influence media-replacement restrictions to protect attribution integrity.

## 18.3 Revenue boundaries

Possible long-term income streams include subscriptions, approved creator commerce, advertising, organisation arrangements and affiliate partnerships with AI providers. Each requires its own financial records and disclosures. The Creator Hubs & Studios module may support approved affiliate referral destinations, but it neither guarantees commissions nor automatically calculates or collects them. These categories must remain clearly separated in financial dashboards.

<a id="section-19"></a>
# 19. Creator, user and owner dashboards

## 19.1 Member dashboards

An authenticated member dashboard contains statistics such as followers, posted Reels, contest entries and engagement received. The Build 3 implementation added clickable statistics that should open account-scoped detail lists rather than static counters. Member profile editing includes image, details and password management; avatar endpoints must check both file existence and authorised ownership. A missing historical avatar file is displayed with a fallback instead of relying on a broken image.

## 19.2 Owner content tools

The owner dashboard includes a linked official Creator identity, new-video form, **My Reels**, **My Entries**, music management, moderation queue and administrator statistics. The owner can upload and manage only content belonging to the explicitly linked verified administrator Creator account; the owner login is not an unrestricted API shortcut into other members' media. Review events and status modifications need audit trails. [S04, S07]

## 19.3 Administration and moderation

Administration covers overview metrics, user roles, capability approvals, category management, Reel/music moderation, Marketplace and jobs, adverts, payment gateways, donation destinations, notices, contact messages and relevant account states. User-facing and administrator dashboards are separate perspectives over the same underlying data. Screenshots shown during development illustrate an operational dashboard, but a visual statistic is only authoritative when it is actually derived from the live database.

<a id="section-20"></a>
# 20. Notifications, contact, reporting and moderation

## 20.1 Administrator notifications

The application includes an actionable notice inbox for new contact enquiries, Reels waiting for approval and music waiting for review. Read/unread state is tracked per administrator rather than globally, and resolved items can leave the active queue. Administrative notices should be generated from durable pending records so that the counter and inbox match; they are not proof that a human actually read or acted on the event. [S04]

## 20.2 Contact Us and member alerts

The Contact Us form gathers a subject, message and basic response details, with a CAPTCHA and anti-bot input. It is a communication mechanism, not an automated financial dispute procedure. User-facing outcomes such as account registration, password attempts, profile save, Reel comment and form submission should have mobile-visible success/error feedback. The source uses modal notices with fallback UI; the exact notification style should be tested across phones and assistive technologies.

## 20.3 Moderation policy

Reels, music, community messages, studio evaluations, marketplace listings and AI-provider suggestions are distinct content types with different review states. Administrators should have published criteria for harassment, copyright claims, deceptive submissions, scams, explicit content, self-interaction, spam and manipulated ratings. Reports require evidence, authorisation and appeal handling; moderators should not be able to create artificial rewards by silently adjusting engagement counts. A critical action must log actor, target, timestamp and reason.

<a id="section-21"></a>
# 21. KYC, DID, privacy and data governance

## 21.1 Two-level identity model

The policy distinguishes **KYC0**, a verified account with names, email and international-format phone, from **KYC1**, which can include address, ID document and selfie for commerce review. KYC0 members may participate in ordinary social activities and request eligible referral withdrawals according to policy, but cannot sell products merely because they have earned a reward. KYC1 is **not** an automatic right to trade: commercial capability and plan restrictions still apply. [S12]

## 21.2 Storage and operator access

Identity documents are highly sensitive. The application has server-side encryption primitives based on PHP Sodium and a private-storage model for KYC submissions. Secure deployment additionally requires key management, authorised staff access, backups, retention/deletion rules, consent notice, purpose limitation, incident response and proof of lawful processing. Whether those measures are fully configured on live hosting remains unverified. The South African Protection of Personal Information Act (POPIA) supplies the primary local legal framework to assess with qualified counsel. [E04]

## 21.3 DID / verifiable credentials outlook

DID, self-sovereign identity and verifiable credentials are product goals, not established live identities for every member. The W3C Verifiable Credentials Data Model v2.0 is a standardised data model for cryptographically verifiable claims; DID Core describes decentralised identifiers. Omorfi should consider using limited disclosed attributes to demonstrate eligibility without publishing full ID photographs or home addresses. No statement in this document certifies a W3C-compliant Omorfi DID issuance, presentation, revocation or on-chain verification flow. [E01–E02]

<a id="section-22"></a>
# 22. Coxy Wallet, Cardano, Midnight and other chains

## 22.1 Wallet entry points versus verified connectors

The existing Wallet & Privacy page describes the Coxy Wallet ecosystem and prospective connections to Cardano, Midnight and other chains. A marketing link or wallet-selection UI is not equivalent to a verified connector. A production bridge must establish consent, network and account identity, explicit signing approval, independently verifiable transaction receipts, and safe return handling. It must never request wallet seed phrases, private signing keys or recovery mnemonics. [S11–S12]

## 22.2 Cardano and Midnight integration

Cardano's CIP-30 describes a web dApp–wallet bridge pattern, but the Omorfi PHP application is not thereby automatically CIP-30 compliant. Midnight offers Compact contracts and privacy-oriented selective-disclosure designs; the linked Coxy Midnight Developer Toolkit is a separate local developer environment. It must remain outside `public_html`, and its classroom voting/escrow examples must not be promoted as live Omorfi financial smart contracts. [E07–E08, S16]

## 22.3 Financial and privacy model

Future use cases include token-based access, royalties, contest escrow, proof of creator rights, compliant merchant payments and selective-disclosure KYC. Each proposed chain requires separate network identification, cost and failure modeling, jurisdictional review, independent transaction reconciliation and key-management design. Internal MORF membership credits should not be conflated with a freely transferable Cardano or Midnight token; as of this release they are closed-loop Omorfi service-accounting entries. [S07]

<a id="section-23"></a>
# 23. System architecture and module boundaries

## 23.1 Application composition

Omorfi is a PHP web application with a central page router (`index.php`), a POST-action gateway (`api.php`), common account and database functions (`core.php` and the shared `inc/` bootstrap), domain-focused PHP include modules, static HTML/CSS/JavaScript assets, a MySQL/MariaDB database, and private or protected media storage. It is intended to run on a conventional PHP hosting stack such as LiteSpeed/Apache with PDO MySQL, GD, Sodium, Fileinfo and appropriate filesystem permissions. The PWA adds a web manifest and service worker, but is not a separate backend. [S02–S03, S13]

**Figure 6 — Major software and storage boundaries.**

<!-- DIAGRAM:06-architecture -->
```mermaid
flowchart TB
  B[Mobile browser / PWA] --> R[index.php router + api.php POST gateway]
  R --> A[Shared inc/ bootstrap: session, PDO, CAPTCHA]
  R --> M[Domain modules: Media, Music, Chat, Market, Plans, Studios]
  M --> DB[(MariaDB / MySQL)]
  M --> S[Controlled streaming + download endpoints]
  S --> F[(Private originals and revisions)]
  B --> C[Public CSS, scripts, icons and official song assets]
```

## 23.2 Public HTTP endpoints and private include modules

Public pages are selected by the allowlisted `p=` query parameter. Authenticated state-changing actions use a POST gateway with CSRF validation and per-action authorisation. Specific media-stream and cover endpoints accept narrow public identifiers and must verify publication and access. Internal include modules, SQL migrations, private keys, temporary upload areas and developer-only tools should not be directly web-readable; `.htaccess` provides one layer of request denial but server layout and PHP handler configuration remain material.

## 23.3 Separate external provider boundaries

Independent AI studios, subscription processors and blockchain services are outside the Omorfi trust boundary. A signed studio redirect can enforce Omorfi's member gate but cannot enforce a provider's pricing or terms. Wallet, fiat, eWallet and mobile-money integrations would need secure API boundaries, token handling, webhook integrity, replay protection and strict separation between a user request and a confirmed successful settlement.

<a id="section-24"></a>
# 24. Data entities, media storage and audit history

## 24.1 Logical domain map

The schema includes account/role records; video assets, Reels and reactions; audio tracks/albums, plays and comments; communities and DM relationships; contest specifications and payment/identity gates; Marketplace offers and orders; referral and service-credit ledgers; moderation, revision and notification records; and the independent AI-studio catalogue. [S14]

**Figure 7 — Simplified logical data relationships.**

<!-- DIAGRAM:08-data-boundaries -->
```mermaid
flowchart LR
  U[omx_users] --> V[omx_entries / omx_video_assets]
  U --> M[omx_audio_tracks / omx_audio_albums]
  V --> E[omx_reactions / omx_comments]
  M --> E2[omx_audio_likes / plays / comments]
  V --> R[omx_media_revisions / omx_media_trash]
  M --> R
  U --> C[omx_chat_*]
  U --> P[omx_memberships / credit_ledger]
  U --> S[omx_studio_reviews / suggestions]
```

## 24.2 Core entity reference

| Domain                   | Representative tables                                                                                 | Purpose                                                          |
| ------------------------ | ----------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| Identity and permissions | `omx_users`, `omx_account_roles`, `omx_account_state`, `omx_kyc_requests`                             | Account verification, roles, account state and KYC submissions   |
| Reels and interaction    | `omx_entries`, `omx_video_assets`, `omx_reel_views`, `omx_reactions`, `omx_comments`                  | Public videos, local assets, qualified views and reactions       |
| Music                    | `omx_audio_tracks`, `omx_audio_albums`, `omx_audio_plays`, `omx_audio_likes`, `omx_audio_comments`    | Music catalogue, streams and community response                  |
| Reversible lifecycle     | `omx_media_trash`, `omx_media_revisions`, `omx_video_legacy_sources`                                  | Trash tombstones, revisions and archived old links               |
| Messaging                | `omx_chat_groups`, `omx_chat_members`, `omx_chat_dm_messages`, `omx_forum_posts`, `omx_forum_reports` | Groups, private DMs, discussions and moderation                  |
| Contests                 | `omx_contest_specs`, `omx_contest_paid_entries`, `omx_contest_verified_votes`, `omx_contest_audit`    | Contest requirements, proof gates and audit trail                |
| Commerce                 | `omx_market_orders`, `omx_market_order_items`, `omx_market_payments`, `omx_market_job_applications`   | Offers, orders, receipts and jobs                                |
| Plans and credits        | `omx_memberships`, `omx_subscription_requests`, `omx_service_credit_ledger`                           | Eligibility, pending plans and append-only internal credits      |
| Affiliates and AI        | `omx_studio_services`, `omx_studio_reviews`, `omx_studio_suggestions`, `omx_studio_clicks`            | Provider directory, ratings, suggestions and minimal click audit |
| Alerts and revenue       | `omx_admin_notice_reads`, `omx_contact_messages`, `omx_referrals`, `omx_donation_receipts`            | Administrator notice state, referrals and reporting              |

## 24.3 Media-location policy

Original user MP3 and MP4 files should remain outside direct public listing where supported by the hosting arrangement; public playback should pass through narrow, checked endpoints. Uploaded cover artwork can be represented by application-generated keys and served by an access-aware cover endpoint. User-uploaded filenames should not become executable server paths. Backups must include the database, private asset directories, permitted historical revisions, encrypted KYC objects and original contest song bundles together so that an otherwise successful code restore does not leave orphaned records. [S05–S08]

<a id="section-25"></a>
# 25. Security requirements and threat controls

## 25.1 Identity and authorisation

Every protected endpoint should establish the requesting identity from the server-controlled session, rather than trusting an arbitrary `user_id` supplied by the browser. Mutating actions require CSRF checks, capability checks, ownership checks and applicable membership/KYC gates. Owner authority is a separate session concept and must be explicitly linked to a verified Creator profile for user-owned content edits. Side effects should be auditable, and a failed authorisation must not return another member's private records. OWASP ASVS is an appropriate independent verification baseline. [E03]

## 25.2 Upload and public-media threats

Uploads are high-risk because a malicious file can attempt code execution, file overwrite, parser exploits, malware distribution, storage exhaustion or confidential-data exposure. Permit a narrow extension list, inspect actual file formats, generate storage filenames, bound size/duration, re-encode images when required, block executable directories and use controlled asset handlers. Audio/video publication still needs copyright review, spam/abuse controls and content takedown processes. These practices align with OWASP's File Upload guidance. [E09]

## 25.3 Financial and affiliate threats

Potential fraud includes forged payment callbacks, replayed receipts, multiple membership activations from one transaction, false referral engagement, manipulated contest results, open redirects and malicious affiliate URLs. The system must bind a financial event to a unique trusted provider reference, verify the provider's signature independently, lock the relevant record during reconciliation, and log the result. Studio redirects must reject private IPs, non-HTTPS targets, embedded credentials and off-provider affiliate domains, while still applying signed, expiring session authorisation. [S07, S09]

## 25.4 Messaging, privacy and client-side risks

Contact details, private DMs and encrypted identity files are not equivalent to public community content. Staff access must be role-scoped; personal reports should not leak into the public catalogue. DOM output should be HTML-escaped, input lengths limited and security headers maintained. A third-party script should never be allowed to collect wallet recovery phrases; external studio services are links, not trusted extensions inside Omorfi's authenticated browser environment. A user-reporting and incident-notification process should exist before scale. [S10, E03–E04]

## 25.5 Operational security control matrix

| Control              | Current source position                                     | Production verification requirement                            |
| -------------------- | ----------------------------------------------------------- | -------------------------------------------------------------- |
| CSRF protection      | POST gateway checks CSRF token                              | Test session expiry and cross-origin form submission           |
| Access control       | Role, actor, ownership and plan checks in domain APIs       | Test all guest/member/owner privilege boundaries               |
| File validation      | MP4/MP3/header and restricted storage code paths            | Penetration testing and malware processing                     |
| Moderation           | Pending/public/hidden statuses and reports                  | Test bypass attempts and reviewer accountability               |
| Financial settlement | Fail-closed gates, manual verified plan reviews             | Real provider signature/replay and settlement reconciliation   |
| KYC confidentiality  | Sodium-based encryption and private path design             | Key custody, access logs, retention and breach response review |
| Studio links         | HTTPS provider-domain validation and signed member redirect | Test redirect replay, expiry and SSRF-style inputs             |
| PWA security         | Scoped worker and app version endpoint                      | Verify caches never store private POST/identity data           |

<a id="section-26"></a>
# 26. Deployment, domain-root migration and PWA updates

## 26.1 Hosting topology

The source package was originally assembled under a `next/` directory. By the time of this specification, the owner had copied the application into the domain root. The homepage initially returned HTTP 500 because the original site's required `inc/` directory had been moved into a backup. Restoring that shared directory resolved the reported error. This confirms the dependence of the new root application on the old shared session/database/bootstrap functions; **`public_html/inc/` must not be archived merely because the old public homepage was replaced**. The root `api/` CAPTCHA dependency is also material. [S13]

**Figure 8 — Reversible migration and PWA acceptance.**

<!-- DIAGRAM:07-pwa-root -->
```mermaid
flowchart LR
  N[Original /next/ layout] --> B[Private complete backup]
  B --> R[New application at public_html root]
  R --> P[Manifest + service worker update]
  P --> T[Account, media and mobile acceptance]
  T -->|Pass| A[Archive superseded old public code]
  T -->|Fail| X[Restore matched files + database]
```

## 26.2 Release and data migration rules

Application file deployment, database schema migration and production-data migration are distinct events. Versioned SQL files under `migrations/` must be applied **once** in a documented order, after complete backups, and are not to be replayed indiscriminately. MySQL DDL may commit independently of application transactions; do not depend on an automatic SQL rollback. Store uploads, original contest songs, historical MP3/MP4 media and private KYC files separately from public code backups. Before a release, record the running PHP version, enabled extensions, `.htaccess` status and a tested rollback procedure. [S13–S14]

## 26.3 Installed PWA compatibility

A PWA previously installed with `/next/` scope may retain old route assumptions and caches after the application moves to `/`. A service worker cannot silently expand its scope across a different origin/path without browser-compliant registration. The release footer's version check and **Update Version** button facilitate refresh when the correct worker is already controlling the page. Where old scope persists, users may need to open the root URL in the phone browser and remove/reinstall the old scoped app after data-safe instructions. Cache purges must not indiscriminately erase authentication sessions or offline records. [E06]

## 26.4 Root-domain acceptance before archiving

Confirm the root homepage, language switching, sign-in, registration CAPTCHA, email verification, owner authentication, Reel stream, music stream, official-song downloads, admin moderation, Marketplace, Creator Hubs & Studios, KYC restrictions, PWA scope and fallback display. Keep a protected archive of old site code and preserve active `inc/`, `api/`, config, media and databases. A URL loading successfully is not equivalent to all these acceptance checks passing.

<a id="section-27"></a>
# 27. Performance, scalability and reliability

## 27.1 Current scalability envelope

The present PHP/MySQL and five-second Community polling model can support a modest initial community when indexes, worker concurrency, storage throughput and database capacity are appropriately configured. It should not be presented as a proof of large-scale real-time messaging readiness. The dominant risks are media bandwidth, simultaneous PHP stream requests, chat polling amplification, expensive list queries, media revisions and administrator review backlogs. [S10, S14]

## 27.2 Priority performance improvements

Prioritise pagination and indexed access paths for Reels, public comments, creator lists, studio reviews and moderation queues. Serve static brand assets with long-lived hashed cache names, while keeping version metadata and sensitive APIs uncacheable. Protect original MP3/MP4 paths but consider efficient authorised web-server `X-Accel-Redirect`/`X-Sendfile`, CDN policy and byte-range handling before moving to a dedicated media tier. Avoid unbounded image/video processing inside a user-facing request; queue resizing, file inspection and thumbnail generation when workloads increase.

## 27.3 Suggested service-level indicators

Track 95th-percentile page latency, API error rates, stream-start success, median PWA update delay, playback stalls, upload rejection reasons, moderator backlog age, message delivery latency, database saturation, storage growth, and financial reconciliation mismatch counts. Targets should be set only after baseline load tests. For example, the team could aim to keep the main public pages usable on a mid-range phone over a mobile network, but this remains a goal until measured.

<a id="section-28"></a>
# 28. Quality assurance and acceptance tests

## 28.1 Source-level evidence versus live acceptance

The release documentation for v2.8.12 records successful PHP/JavaScript syntax checks, catalog and link-validation tests, member/guest separation checks, and ZIP integrity validation. It specifically states that live MariaDB, production account sessions, real redirects and mobile browser screenshots were **not** independently acceptance-tested during build. This distinction must be retained in any public or investor presentation. [S13]

## 28.2 Functional acceptance matrix

| Area         | Positive test                                       | Negative/security test                                       | Status needed                |
| ------------ | --------------------------------------------------- | ------------------------------------------------------------ | ---------------------------- |
| Accounts     | Register, verify email and sign in                  | Invalid CAPTCHA, rate limit, cross-account profile edit      | Staging + live sample        |
| Reels        | Upload, approve, swipe, comment and display views   | Broken MP4, self-like, hidden/pending visibility             | Staging + mobile             |
| Music        | Upload single/album and stream MP3 with cover       | Missing cover, invalid MP3, Free plan download bypass        | Staging + production media   |
| Trash        | Delete and restore a Reel/track preserving history  | Restore directly public or edit others' media                | Staging database             |
| Membership   | Submit pending request and verify payment reference | Duplicate reference, expired plan, unverified payment        | Isolated payment tests       |
| Marketplace  | Publish approved offer and process request          | Buyer without KYC/plan, forged webhook, early fulfilment     | Finance integration tests    |
| Chat         | Join group, send DM, report and mute                | Guest post, blocked-DM delivery, unauthorized report         | Staging multi-account        |
| AI directory | View 20 cards, member reviews and safe redirect     | Public review API, open redirect, manipulated affiliate host | Staging + provider checks    |
| Contests     | Save draft and show proper gate states              | Missing escrow/identity/payment permitting paid contest      | Independent integration lab  |
| Root/PWA     | Reload site and update build from footer            | Old `/next/` worker controlling wrong scope                  | Physical Android/iOS devices |

## 28.3 Test procedures and ownership

Each major release should have a signed change summary, migration inventory, back-up verification, automated syntax/security checks, staging evidence, mobile screenshots and rollback rehearsal. Moderation and finance tests should use dummy or testnet records only. Production acceptance must record who approved payment or a chain receipt, the verification source, and the event's immutable reference. Do not use private customer identity files in automated test fixtures.

<a id="section-29"></a>
# 29. Known gaps, risks and production readiness

| Risk / gap                                       | Severity   | Explanation and required action                                                                                                                                 |
| ------------------------------------------------ | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Live payment capture and recurring subscriptions | **High**   | Membership requests exist, but a verified public payment connector and reconciliation pipeline are absent. Keep automated upgrades disabled.                    |
| Contest escrow / on-chain DID verification       | **High**   | Source has explicit gates but no demonstrated full signed on-chain settlement; prohibit paid contest activation without independent proof.                      |
| Media copying despite plan gate                  | **Medium** | Ordinary audio/video streaming is not DRM. Avoid unconditional anti-download claims; offer licensing and eventual protected distribution where needed.          |
| Privacy of KYC ID images and keys                | **High**   | Private storage/encryption primitives exist. Verify actual key governance, retention, least privilege and compliance before collecting real documents at scale. |
| Service-worker root migration                    | **Medium** | `/next/` versus `/` scopes can strand installed PWAs. Test physical devices and maintain clear update/reinstall instructions.                                   |
| Community abuse and moderation scale             | **Medium** | Five-second polling, member posts and DMs need capacity testing, anti-spam and appeals.                                                                         |
| AI vendor policy changes                         | **Medium** | Listed providers may change capabilities, affiliate terms or allowability. Require periodic curation and clear non-endorsement.                                 |
| Storage growth from revisions and Trash          | **Medium** | Reversible history currently lacks an established purge policy and quota. Set compliant retention windows and private backups.                                  |
| Self-reported AI content labels                  | **Medium** | Labels describe creator declarations, not independently verified provenance. Provide reporting and dispute procedures.                                          |
| Public root migration dependencies               | **High**   | Shared `inc/` and `api/` are required. Keep them deployed and protected, with backup and root smoke tests.                                                      |

The platform can be presented as an evolving public content/community application. It must **not** be certified as a fully functioning multi-chain financial or escrow system based solely on the presence of menu items or database tables. [S07, S11, S13]

<a id="section-30"></a>
# 30. Roadmap and phased integrations

## 30.1 Phase A — Stabilise social and creator fundamentals

Consolidate root-domain links, registrations and account verification, PWA update behaviour, reliable MP3/MP4 playback, missing-avatar recovery, strong moderation, reliable referrals, Trash restore and creator editing. Confirm both EN/FR languages and all mobile viewport layouts. Establish observable metrics and verified backups before increasing traffic.

## 30.2 Phase B — Establish credible creator monetisation

Introduce a real payment processor with signed callbacks and anti-replay logic, test live plan activation and expiry, then add controlled Marketplace checkout and fulfilment. Specify sale taxes, licences, refunds, consumer protection and subscription cancellation before broad public charging. Verify that Standard eligibility never bypasses KYC1 or category-specific seller approval.

## 30.3 Phase C — Strengthen independent AI studio discovery

Operate the 20-provider directory as an impartial comparison service: audit listing accuracy, publish a transparent review policy, review suspected fake ratings and disclose approved affiliate destinations. Develop provider availability checks, pricing freshness notes, accessibility ratings, verified purchase markers and carefully documented user-submitted suggestions—without claiming affiliation where none exists.

## 30.4 Phase D — Privacy-preserving identity and on-chain settlement

Design DID/VC issuers, holders and verifiers, with minimal disclosure and consent. Isolate a vetted Coxy Wallet connection from the public web application, perform contract audits and independently reconcile Cardano/Midnight transactions. Implement real contest escrow and financial dispute handling only after signed contract acceptance, testnets and operational controls have passed. [E01–E02, E07–E08]

## 30.5 Phase E — Broader access and institutional products

Explore compliant Airtime, eWallet and mobile-money gateways, cross-border taxation and organisational Custom plans. Schools and institutions may need roles, privacy policies, content-licence templates and reporting that differ materially from consumer accounts. Any cross-border financial product must receive jurisdiction-specific legal and accounting review before deployment.

<a id="section-31"></a>
# 31. Operations, governance and change control

## 31.1 Accountable roles

The Platform Owner approves financial and affiliate settings and strategic policy. Moderators manage submitted media, community reports, evaluations and limited account actions. Creators are responsible for the originality and licensing of their submitted work. System administrators maintain deployment, backups and access logging; they should not require access to user wallet secrets. Separation of duties is desirable for payment verification and financial ledger changes.

## 31.2 Release procedure

Each release must identify source version and build, migration identifiers, affected endpoints, changed assets, account-policy changes, rollback instructions and evidence of staging tests. Security regressions take priority over cosmetic work. Require independent review when a change touches login, paid plans, crypto addresses, private KYC documents, escrow conditions, signed redirects or service-worker scope. The deployment should be reversible and should not erase persistent data during application-only rollback.

## 31.3 Content policy and licensing governance

The platform must provide a predictable copyright-complaint route, transparent AI labels, reporting and appeals, and a dispute process for revoked licences. Official contest-song permissions are governed by their own song/licence documents. Public member reviews about external AI services are user opinions and should be distinguished from sponsored descriptions and Omorfi's editorial statements. Third-party platform terms should be linked and periodically checked.

<a id="section-32"></a>
# 32. Glossary
| Term                       | Definition in the Omorfi context                                                                                                |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Account state**          | The registration, verification, suspension or other server-recognised status affecting member access.                           |
| **Administrator**          | An authorised operator who manages allowed platform settings, moderation or review queues.                                      |
| **Affiliate link**         | A provider-authorised referral destination that may attribute future provider purchases, subject to disclosure.                 |
| **AI-assisted**            | A creator-declared content label indicating some use of AI assistance; not an independent provenance certificate.               |
| **AI-enhanced**            | A creator-declared label for media enhanced using AI-based methods.                                                             |
| **Album**                  | A named grouping of MP3 tracks with shared metadata and optional cover artwork.                                                 |
| **API**                    | Application Programming Interface; an authenticated boundary through which software performs actions.                           |
| **Audit trail**            | Records of sensitive decisions and changes, including actor, target and time.                                                   |
| **Avatar**                 | A member's profile image, with a fallback when its file is missing.                                                             |
| **Basic plan**             | The $5/month membership entitlement associated with 500 internal MORF service credits.                                          |
| **CAPTCHA**                | A challenge intended to impede automated form submissions.                                                                      |
| **Cardano**                | A public blockchain ecosystem considered for future Omorfi wallet and transaction integration.                                  |
| **CIP-30**                 | Cardano Improvement Proposal describing a dApp-wallet browser bridge interface.                                                 |
| **Closed-loop credits**    | Internal service units used only for Omorfi platform accounting, without external redemption/trading.                           |
| **Compact**                | Midnight's smart-contract language for privacy-oriented programmable functionality.                                             |
| **Contest escrow**         | A mechanism for holding and conditionally settling contest funds; not live in Omorfi solely because a table exists.             |
| **Creator capability**     | The baseline permission allowing a verified account to use approved creator features.                                           |
| **Creator Hubs & Studios** | The moderated directory of external AI video/music services with user ratings and member redirects.                             |
| **Creator Job**            | A job or commissioned-work opportunity published through the Marketplace/jobs module.                                           |
| **Creator Profile**        | Optional public presentation information; not a second mandatory registration.                                                  |
| **CSRF**                   | Cross-Site Request Forgery, where a browser may be induced to submit an unintended action.                                      |
| **DID**                    | Decentralised Identifier; a model for identifying a subject without relying on a single central registry.                       |
| **DM**                     | Direct Message; a private conversation between members, subject to platform access restrictions.                                |
| **DRM**                    | Digital Rights Management; stronger copy-protection mechanisms not supplied by basic streaming buttons.                         |
| **Entitlement**            | A server-verified right to perform an action, such as download, derived from account policy and plan status.                    |
| **Escrow verification**    | Independent confirmation of contract state and funded assets, not acceptance of a user-entered hash.                            |
| **Free plan**              | Default membership without paid downloads or commercial selling permission.                                                     |
| **GDPR**                   | General Data Protection Regulation; relevant to processing qualifying EU-related personal data.                                 |
| **Guest**                  | An unauthenticated visitor with access to selected public information.                                                          |
| **Idempotency**            | The property that retrying the same financial event does not create duplicate credit or order effects.                          |
| **KYC0**                   | Omorfi's basic account/identity level using names, email and phone.                                                             |
| **KYC1**                   | A higher identity review level involving address, ID and selfie for commerce eligibility.                                       |
| **Licence**                | The rights and obligations governing reuse of software, music, video or generated content.                                      |
| **Marketplace**            | Omorfi's catalogue and moderated workflows for full digital products and services.                                              |
| **Midnight**               | A privacy-oriented blockchain with Compact smart contracts and zero-knowledge tooling.                                          |
| **MIT Licence**            | A permissive software/document licence requiring preservation of the notice and disclaiming warranties.                         |
| **Moderator**              | A permitted role that reviews content, reports or other limited platform actions.                                               |
| **MORF**                   | In the current Omorfi plan module, a non-transferable internal service-credit accounting unit.                                  |
| **MP3**                    | An audio file format used for singles and album tracks.                                                                         |
| **MP4**                    | A video container used for original Reel uploads.                                                                               |
| **Music Store**            | The public music listening and approved creator catalogue for singles and albums.                                               |
| **Original-ai-improved**   | A supported creator declaration label for original content subsequently improved using AI.                                      |
| **Owner**                  | The platform-level administrative identity, separate from an explicitly linked verified Creator profile.                        |
| **PDO**                    | PHP Data Objects, the database-access interface used by the app's shared bootstrap.                                             |
| **Pending**                | A state requiring moderation, payment review or another independent confirmation before approval.                               |
| **POPIA**                  | South Africa's Protection of Personal Information Act.                                                                          |
| **PWA**                    | Progressive Web App; the installed browser-based experience using manifest and service-worker capabilities.                     |
| **Reaction**               | A stored heart or thumbs-up interaction with media, subject to user and anti-fraud rules.                                       |
| **Referral qualification** | Anti-spam conditions that make a referred member eligible for proposed reward review.                                           |
| **Reel**                   | A short creator video/preview presented in the vertical discovery feed.                                                         |
| **Restore**                | Returning a trashed asset to the moderation queue without automatically republishing it.                                        |
| **Revision**               | A retained private record of previous media details or file references.                                                         |
| **Service worker**         | Browser-side background script responsible for scoped PWA caching/update behavior.                                              |
| **SSI**                    | Self-Sovereign Identity; design principles for user control over identity information.                                          |
| **Standard plan**          | The $10/month membership associated with 1,000 internal MORF credits and commerce eligibility checks.                           |
| **Streaming**              | Playback through a controlled endpoint without intentionally offering the original file for download.                           |
| **Tombstone**              | A reversible marker indicating that an item was moved to Trash.                                                                 |
| **USDCx**                  | The reward denomination referenced in historical contest/referral flows; automated payouts are not established in this release. |
| **Verified email**         | An account state established through the platform's email verification process.                                                 |
| **VC**                     | Verifiable Credential; a structured, cryptographically verifiable set of issuer claims.                                         |
| **Wallet connector**       | A consented interface between an app and a user's wallet, requiring separate security and network checks.                       |
| **Webhook**                | A server-to-server event from an external provider, which must be authenticated and reconciled.                                 |
| **ZK proof**               | Zero-knowledge proof, allowing a verifier to check a statement without requiring disclosure of all underlying data.             |

<a id="section-33"></a>
# 33. References and evidence inventory

## 33.1 Primary Omorfi source archive (as of 12 December 2026)

Primary evidence is the packaged source snapshot titled **`Omorfi-Next-v2.8.12-Creator-Hubs-Studios-Full.zip`**. File names below are relative to its `next/` root. These are implementation references, not claims of audited production behaviour.
| ID      | Source                                                                                                                                               | Relevant coverage                                                                |
| ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| **S01** | `README-START-HERE.md`; `next/OMORFI-v2.8.12-CREATOR-HUBS-STUDIOS-DEPLOY.md`                                                                         | Release identity and design intent                                               |
| **S02** | `next/index.php`, `next/assets/app.css`, `next/assets/app.js`                                                                                        | Public page router, navigation, Reels and main UI                                |
| **S03** | `next/core.php`, `next/api.php`, `next/verify.php`, shared live `public_html/inc/` dependency                                                        | Authentication, sessions, routing, CSRF and bootstrap                            |
| **S04** | `next/dashboard_*`, `next/admin_*`, `next/earnings_page.php`, `next/community_pages.php`                                                             | Member/owner dashboards, notifications, referrals and contact                    |
| **S05** | `next/video_core.php`, `next/video_api.php`, `next/video.php`, `next/comments.php`, `next/reel_embed.php`                                            | Original MP4, Reels, comments, views and moderation                              |
| **S06** | `next/music_core.php`, `next/music_api.php`, `next/music_store.php`, `next/music_stream.php`, `next/music_cover.php`                                 | Audio albums, cover access, streaming and catalogue                              |
| **S07** | `next/plan_core.php`, `next/plan_api.php`, `next/plans_page.php`, `next/media_lifecycle.php`, `next/media_download.php`, `next/media_management.php` | Plans, membership, credits, revisions, Trash and downloads                       |
| **S08** | `next/official_songs.php`, `next/assets/official-songs/manifest.json`, language-specific text/licence files                                          | Original official EN/FR music bundles and licences                               |
| **S09** | `next/studio_directory_core.php`, `next/studio_directory_api.php`, `next/studio_go.php`, `next/assets/creator-hubs-v2.8.12.*`                        | AI studio directory, member links, reviews, moderation and affiliate settings    |
| **S10** | `next/community_forum_core.php`, `next/community_forum_api.php`, `next/community_pages.php`, `next/assets/community-messenger-v2.8.8.js`             | Groups, DMs, reporting and chat updates                                          |
| **S11** | `next/contest_core.php`, `next/contest_api.php`, `next/contest_portal.php`, `next/wallet_page.php`                                                   | Contests, verification gates and wallet status                                   |
| **S12** | `next/market_core.php`, `next/market_api.php`, `next/marketplace.php`, `next/identity_core.php`, `next/identity_page.php`                            | Catalogue, commerce and KYC foundations                                          |
| **S13** | `next/OMORFI-v2.8.11-RELEASE-AND-DEPLOY.md`, `next/RELEASE-QA-v2.8.12.md`, `next/sw.js`, `next/version.php`, `next/tools/root_cutover_preflight.php` | Test limits, root migration, PWA status and deployment                           |
| **S14** | `next/schema.sql`, `next/migrations/*.sql`                                                                                                           | Logical schema, extension tables and migration history                           |
| **S15** | User-supplied Omorfi screenshots and root-migration success report, 12 December 2026                                                                 | Selected visible UI behaviour and reported root recovery                         |
| **S16** | [Coxy Midnight Developer Toolkit GitHub repository](https://github.com/wimsio/coxy-midnight-developer-toolkit?utm_source=chatgpt.com)                | Separate educational/local Midnight tooling; **not** proof of live Omorfi escrow |

## 33.2 Independent technical standards and official documentation

| ID      | Reference                                                                                                                                                                       | Usage and limitation                                                              |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| **E01** | W3C, [Decentralized Identifiers (DIDs) v1.1](https://www.w3.org/TR/did-1.1/?utm_source=chatgpt.com) (Candidate Recommendation, March 2026)                                      | Design reference for prospective decentralised identity; not Omorfi certification |
| **E02** | W3C, [Verifiable Credentials Data Model v2.0](https://www.w3.org/TR/vc-data-model/?utm_source=chatgpt.com) (Recommendation, May 2025)                                           | Design reference for credentials and minimal disclosure                           |
| **E03** | OWASP, [Application Security Verification Standard 5.0](https://asvs.owasp.org/?utm_source=chatgpt.com)                                                                         | Security verification requirements; no completed Omorfi ASVS audit is claimed     |
| **E04** | South African Government, [Protection of Personal Information Act 4 of 2013](https://www.gov.za/documents/protection-personal-information-act?utm_source=chatgpt.com)           | Framework for assessing South African personal-data processing                    |
| **E05** | W3C, [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/wcag/?utm_source=chatgpt.com)                                                                      | Visual contrast, keyboard access and accessibility targets                        |
| **E06** | MDN, [Using Service Workers](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API/Using_Service_Workers?utm_source=chatgpt.com)                                  | PWA lifecycle, scope, cache and update behaviour                                  |
| **E07** | Cardano CIPs, [CIP-0030 — Cardano dApp-Wallet Web Bridge](https://cips.cardano.org/cip/CIP-0030?utm_source=chatgpt.com)                                                         | Future wallet connector boundary; no implementation claim                         |
| **E08** | Midnight, [Developer documentation](https://docs.midnight.network/?utm_source=chatgpt.com) and [Compact language](https://docs.midnight.network/compact?utm_source=chatgpt.com) | Future privacy contract implementation and tooling                                |
| **E09** | OWASP, [File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html?utm_source=chatgpt.com)                                            | Uploaded MP3/MP4/image threat-control guidance                                    |
| **E10** | SPDX, [MIT License Identifier and Text](https://spdx.org/licenses/MIT.html?utm_source=chatgpt.com)                                                                              | Software/document licence reference; not a third-party media licence              |

## 33.3 Interpretation of references

Primary source paths establish **what the application source is designed to do**. Independent technical standards establish **what an external reference requires or describes**. Neither demonstrates that an individual user payment succeeded, a Midnight transaction settled, an identity was verified on chain, a provider affiliate partnership was approved, or a security audit passed. Those outcomes need separate signed evidence from their respective systems.

<a id="section-34"></a>
# 34. MIT licence and intellectual-property boundaries

**Copyright (c) 2026 Coxygen Global Pty Ltd.**  
**Author: Bernard Sibanda.**

This specification is distributed under the **MIT Licence**. Software components that carry their own MIT licence retain their notices. The MIT grant does **not** automatically apply to user-uploaded songs, film footage, artist artwork, third-party AI services, brand marks owned by others, customer personal data or the separately licensed Omorfi contest recordings.

```text
MIT License

Copyright (c) 2026 Coxygen Global Pty Ltd

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
