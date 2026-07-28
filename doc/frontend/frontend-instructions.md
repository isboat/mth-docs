# Meme Token Hub Frontend Instructions

## Product Mission

MemeTokenHub is the dedicated social home for meme-token communities. It gives projects a fast, low-cost way to publish a recognizable home with a logo, banner, official links, network, and contract details, while giving fans a safer place to discover projects and understand genuine community direction.

The product is built for three primary journeys:

- **Fans / meme-token lovers** discover trending projects, follow KOLs, projects, and networks, join community discussion, and vote on what is hot.
- **KOLs / influencers** connect and verify social channels, publish insights, visibly and immutably timestamp support for projects, grow an audience, and monetize clearly labelled content.
- **Developers** launch and maintain project pages, connect directly with communities, measure sentiment, and gain transparent organic visibility.

Community trust is part of every feature: distinguish organic ranking from sponsorship, preserve endorsement and moderation timestamps, display verification provenance, minimize private data, and never allow payment to purchase reputation, votes, or organic trend position.

## Overview

Build the frontend as a modern, meme-token oriented experience with a polished, community-first interface. The app should feel bold, playful, and easy to navigate while supporting serious token discovery, creator/collector connection, claim workflows, and authenticated profile features.

Use:
- TypeScript with React for a type-safe and scalable SPA
- `privy-io/react-auth` for authentication and session management
- Tailwind CSS for responsive, modern UI styling
- `heliofi/checkout-react` for payments and token checkout flows

## Tech Stack

### Core
- React 18+ with TypeScript
- Vite for a fast developer experience and pure SPA routing
- `react-router-dom` for client-side navigation

### Authentication
- `@privy-io/react-auth` to handle login, registration, session persistence, and user guard behavior
- Support login flows for fans, KOLs, developers, and moderators
- Ensure anonymous browsing is available until the user authenticates
- Implement a Privy token exchange: frontend receives Privy token, sends it to backend exchange endpoint, and stores the returned JWT for protected requests

### Styling
- Tailwind CSS latest version
- Use utility-first styling for rapid layout design and a consistent theme
- Build a meme-inspired design system with:
  - neon accent colors
  - gradient backgrounds
  - large token cards
  - micro-animations and hover interactions
  - glassmorphism / card-style UI for token and profile panels

### Payments
- `heliofi/checkout-react` for checkout integration and token purchases
- Support one-click purchase or claim flows for premium meme tokens or featured drops
- Keep payment flows frictionless and mobile-friendly

## User Experience

### Public browsing
- Anonymous visitors can:
  - view trending tokens, featured drops, and public token feeds
  - search and filter tokens by popularity, category, chain, and claim status
  - explore creator/collector profiles and public token pages
  - view FAQs and About pages without signing in

### Authenticated experience
- Authenticated users should have access to:
  - a dashboard with claim status, activity, notifications, and purchase history
  - tracked KOLs, projects, and networks synchronized through generalized follows
  - token claim submission and status tracking
  - creator/collector profile editing and social verification
  - in-app notifications and personalized recommendations

### Persona-driven flows
- KOLs / influencers: verify social channels, publish insights, timestamp project support, grow followers, and manage monetized content
- Developers: launch branded project homes, update official links/media, and measure community direction
- Fans: discover projects, follow KOLs/projects/networks, vote, discuss, submit claims, and track approvals
- Moderator / approver: review pending claims and approve social validation workflows

## Recommended Pages and Components

### Pages
- Home / Discover
  - Trending meme token feed
  - Featured drops and curated collections
  - Search, sort, and filter controls
- Token details
  - Token metadata, on-chain info, social proof, and community chatter
  - Claim status, purchase actions, and token analytics
- Profile
  - User profile with bio, verified social channels, reputation badges, support, and projects
  - Creator profile with published tokens and audience stats
- Dashboard
  - Personalized feed, tracked KOLs/projects/networks, notifications, purchases, and claim history
- Claim submission
  - Guided claim form with attachments, proof fields, and status updates
- Moderator queue
  - Pending claims, review actions, and approval history
- Checkout / purchase
  - Payment UI powered by `heliofi/checkout-react`
  - Clear success, failure, and confirmation states

### Components
- Token card / list item
- Creator / collector profile card
- Search/filter toolbar
- Auth guard wrapper
- Notification toast / alert system
- Onboarding progress panel
- Payment checkout modal or embedded widget

## Authentication Implementation

1. Install `@privy-io/react-auth` and configure it in the app root.
2. Wrap the app with the Privy auth provider and expose hooks for login/logout and session state.
3. Build public and protected routes:
   - public token discovery, token details, and creator exploration
   - protected dashboard, claim submission, and profile edit pages
4. After Privy login, exchange the Privy token with backend endpoint `POST /api/users/auth/exchange`.
   - Send the Privy token from the frontend to your backend.
   - Receive a backend-issued JWT.
   - Store the JWT in memory or secure storage and attach it to authenticated API requests.
5. Use a fast onboarding flow that supports email or wallet-linked registration if available.
6. Persist user profile preferences through the User Service and tracked people,
   projects, and networks through Social Service. Keep claim drafts local or
   feature-flagged until a backend draft contract is added.

## Payment Integration

1. Install `@heliofi/checkout-react` and configure merchant checkout options.
2. Use checkout components for:
   - purchasing featured meme tokens
   - the documented single-token checkout flow
   - cart-like and bundle flows only after the backend exposes matching contracts
3. Keep payment flow visually consistent with the rest of the app using Tailwind styling.
4. Show clear token purchase receipts and update the user dashboard after a successful checkout.

## Styling and UX Tone

- Keep the interface modern and meme-native:
  - large bold typography
  - vibrant gradients and subtle texture overlays
  - neon buttons, pill-shaped tags, and card shadows
  - status chips for trending, unclaimed, new, and verified tokens
- Use Tailwind CSS to build a responsive layout that works well on desktop and mobile.
- Add playful motion for hover, transitions, and page reveals.
- Make token discovery feel like a community hub, not a generic marketplace.

## Architecture Guidance

- Use a component-first structure: `components/`, `pages/`, `hooks/`, `services/`, `ui/`.
- Create reusable data hooks for tokens, profiles, claims, and payments.
- Keep auth logic isolated in an `auth/` module using `privy-io/react-auth` hooks.
- Store style tokens and theme values in Tailwind config for brand consistency.
- Use TypeScript interfaces for token metadata, user profiles, claim records, and checkout items.

## Backend API Blueprint

The frontend must treat the API Gateway as its single backend origin (for example,
`VITE_API_BASE_URL`). All routes below are relative to that origin. Do not call the
MongoDB databases, Azure Service Bus, blockchain providers, Privy verification API,
or the Helio confirmation webhook directly from browser code.

### Shared API client and authentication rules

- Create one typed API client per backend domain: `users`, `tokens`, `claims`,
  `social`, `notifications`, and `payments`.
- Public/optional-auth requests may be sent without a token. If a backend JWT is
  available, include `Authorization: Bearer <jwtToken>` so an optional-auth endpoint
  can return the appropriate private view.
- For every required-auth request, attach the backend JWT returned by
  `POST /api/users/auth/exchange`; a Privy token is only an input to that exchange
  and must not be used as the bearer token for the other services.
- Treat `401 Unauthorized` as an expired or invalid session: clear the backend JWT,
  attempt a fresh Privy token exchange when possible, or prompt the user to sign in.
  Treat `403 Forbidden` as an authenticated user lacking the required role and show
  an access-denied state rather than a login prompt.
- Derive the current `userId` and role from the exchange response/current-user
  state. Never let a user edit a path/body `userId` in the UI to act as another user.
- Centralize loading, empty, retry, validation, not-found, and server-error states.
  The backend documents do not define a common error envelope, so the client should
  tolerate both structured JSON errors and an empty/non-JSON error response.
- Debounce searches, encode all path/query values, cancel stale requests, and use
  `limit`/`offset` where supported. Invalidate related cached queries after writes.

### Authentication and account lifecycle

| Feature | Endpoint | Request | Auth | Frontend behavior |
| --- | --- | --- | --- | --- |
| Exchange Privy session | `POST /api/users/auth/exchange` | `{ privyToken }` | Public; Privy token is verified by the service | Call immediately after Privy login. Store returned `{ jwtToken, user }` in the auth layer and bootstrap protected queries. |
| Load a profile/current account | `GET /api/users/{userId}` | Path: `userId` | Optional for public fields; required for private fields | Use the exchanged user's ID for account settings and any profile ID for public pages. Do not assume private fields are present to anonymous viewers. |
| Create a user profile | `POST /api/users` | `{ userId, username, email, walletAddress }` | Required | Only call if the exchange/onboarding contract indicates profile creation is still needed; token exchange normally creates a missing user. |
| Edit profile/preferences | `PUT /api/users/{userId}` | Updated `profile` and/or `preferences` fields | User or admin | Power profile editing, bio/avatar/social links, theme, and user-level preferences. Refresh the profile after success. |
| Verify wallet | `POST /api/users/{userId}/verify-wallet` | Signature or proof payload | Required | Obtain a wallet signature, submit it, and display returned verification status. Never send a private key. |
| Deactivate account | `DELETE /api/users/{userId}` | Path: current `userId` | User or admin | Require destructive-action confirmation, then clear local auth/user data after success. |
| Find users | `GET /api/users/search?query={query}&limit={limit}` | Query text and result limit | Optional | Use for public creator/collector search and people pickers. |
| Assign a role | `PUT /api/users/{userId}/role` | `{ role }` | Admin/Moderator | Moderator-only role-management UI. Refresh the affected profile and permission state. |

The user document contains `userId`, `username`, optional `email` and
`walletAddress`, `role`, nested `profile` (`bio`, `avatarUrl`, `socialLinks`,
`reputationScore`, `badges`), nested `preferences`, timestamps, and `isVerified`.
Use the mission-aligned account types `Fan`, `KOL`, `Developer`, and `Moderator`. During backend migration, map legacy `Collector` to `Fan` and resolve legacy `Creator` through the capabilities returned by `GET /api/users/me`; do not infer permissions from labels alone.

### Discovery, token pages, and creator publishing

| Feature | Endpoint | Request | Auth | Frontend behavior |
| --- | --- | --- | --- | --- |
| Browse/search/filter tokens | `GET /api/tokens` | `search`, `chain`, `category`, `status`, `sortBy=popularity\|createdAt`, `limit`, `offset` | Optional | Drive Discover controls and URL search params. Append/replace results using `limit` and `offset`. |
| Curated feeds | `GET /api/tokens/feeds/{type}?limit={limit}` | `type`: `trending`, `unclaimed`, `featured`, or `new` | Optional | Use for home-page rails and dedicated feed views. Reject unsupported feed types client-side. |
| Token details | `GET /api/tokens/{tokenId}` | Path: `tokenId` | Optional | Render metadata, chain/address, creator, claim status, on-chain metrics, and token-service social proof. |
| Token analytics | `GET /api/tokens/analytics/{tokenId}` | Path: `tokenId` | Optional | Load the analytics panel separately so the rest of the token page can render first. |
| Publish token | `POST /api/tokens` | Token data | Creator | Validate required metadata and contract information; navigate to the created token on success. |
| Edit token | `PUT /api/tokens/{tokenId}` | Updated token fields | Creator or Admin | Show only to permitted owners/roles and refresh detail/feed caches after success. |
| Like through Token Service | `POST /api/tokens/{tokenId}/like` | Path: `tokenId` | Required | Use only if the deployed backend design makes Token Service the authoritative like writer; update count from the response. |

Token UI types should cover `tokenId`, `name`, `symbol`, `description`, `chain`,
`contractAddress`, `category`, `creatorId`, `status` (`Unclaimed`, `Claimed`, or
`Featured`), nested `metadata`, nested `socialProof`, timestamps, and `isActive`.
Token list responses are described as arrays, not as a `{ data, total }` envelope;
until the backend adds a total count, consider a page complete when fewer than
`limit` items are returned.

### Profiles, follows, activity, leaderboards, and engagement

| Feature | Endpoint | Request | Auth | Frontend behavior |
| --- | --- | --- | --- | --- |
| Follow a profile | `POST /api/social/follow` | `{ followingId }` | Required | Use current JWT identity as follower; refresh follower/following lists. |
| Unfollow a profile | `POST /api/social/unfollow` | `{ followingId }` | Required | Confirm optimistic state against the response and invalidate social counts. |
| Profile followers | `GET /api/social/followers/{userId}?limit={limit}&offset={offset}` | Profile ID and pagination | Optional | Show a paginated followers tab. |
| Profile following | `GET /api/social/following/{userId}?limit={limit}&offset={offset}` | Profile ID and pagination | Optional | Show a paginated following tab. |
| Personalized dashboard feed | `GET /api/social/feed/{userId}?limit={limit}&offset={offset}` | Current user ID and pagination | Required | Use as the authenticated activity/recommendation feed. |
| Public activity history | `GET /api/social/activities/{userId}?limit={limit}&offset={offset}` | Profile ID and pagination | Optional | Show activities such as claims, publishing, and follows. |
| Create an activity | `POST /api/social/activities` | Activity data | Internal only | Never expose as a browser action; backend services create activities. |
| Creator leaderboard | `GET /api/social/leaderboard/creators?limit={limit}` | Result limit | Optional | Render top creators and link entries to user profiles. |
| Collector leaderboard | `GET /api/social/leaderboard/collectors?limit={limit}` | Result limit | Optional | Render top collectors and link entries to user profiles. |
| Reputation/badges | `GET /api/social/reputation/{userId}` | Path: `userId` | Optional | Render score, badges, approved claims, tokens published, and follower count. |
| Like through Social Service | `POST /api/social/tokens/{tokenId}/like` | Path: `tokenId` | Required | Use when Social Service is the authoritative engagement writer. |
| Comment on token | `POST /api/social/tokens/{tokenId}/comment` | `{ content }` | Required | Validate non-empty content, then refresh engagement. |
| Token engagement | `GET /api/social/tokens/{tokenId}/engagement` | Path: `tokenId` | Optional | Load likes and comments for community chatter on Token Details. |

Both Token Service and Social Service historically document a token-like endpoint.
Mission-aligned clients must use Social Service as the authoritative engagement
writer and must not call both for a single click. Token Service `socialProof` is an
eventually consistent projection; do not add its count to the Social response.

### Claims and moderation

| Feature | Endpoint | Request | Auth | Frontend behavior |
| --- | --- | --- | --- | --- |
| Submit claim | `POST /api/claims` | Claim data including `tokenId`, `type`, `description`, `attachments`, and `proofFields` | Required | Use current JWT identity rather than a user-editable claimant ID. Disable repeat submission while pending. |
| Claim history/status | `GET /api/claims/{userId}` | Current user ID | Required | Populate dashboard history and status tracking. |
| Moderator queue | `GET /api/claims/pending` | None | Moderator | Render pending claims and reviewer controls; deny access for other roles. |
| Review claim | `PUT /api/claims/{claimId}/review` | `{ status: "Approved"\|"Rejected", notes }` | Moderator | Require confirmation, remove reviewed item from the pending cache, and retain an audit-friendly result state. |

Claim records contain `claimId`, `userId`, `tokenId`, `type`, `description`,
`attachments`, `proofFields.socialLinks`, `proofFields.walletTx`, `status`
(`Pending`, `Approved`, or `Rejected`), reviewer fields, and timestamps. The backend
accepts attachment URLs/file references but documents no upload endpoint; therefore
the UI may only submit references produced by a separately agreed storage/upload
flow, not raw browser files to an undocumented API.

### Notifications

| Feature | Endpoint | Request | Auth | Frontend behavior |
| --- | --- | --- | --- | --- |
| Notification center | `GET /api/notifications/{userId}` | Current user ID | Required | Fetch after authentication and on opening the notification panel; show type, message, delivery status, and time. |
| Notification preferences | `PUT /api/notifications/{userId}/preferences` | `{ emailEnabled, pushEnabled, inAppEnabled }` | Required | Save channel toggles and reconcile the form with the returned/saved state. |
| Send notification | `POST /api/notifications/send` | Notification data | Internal only | Do not call from the browser; claim/social/user events trigger server-side delivery. |

Notifications have `notificationId`, `userId`, `type` (`ClaimApproval`,
`NewToken`, or `Follower`), `message`, `channels`, `status`, and delivery timestamps.
New mission endpoints below provide preferences and durable read state. Keep these
legacy user-ID routes only for compatibility while migrating to `/me` routes.

### Checkout, confirmation, receipts, and purchase history

| Feature | Endpoint | Request | Auth | Frontend behavior |
| --- | --- | --- | --- | --- |
| Start checkout | `POST /api/payments/checkout` | `{ userId, tokenId, amount }` | Required | Request a backend checkout URL/session, then initialize or redirect the Helio checkout UI with that server response. Amount must come from trusted token/offer data, not arbitrary user input. |
| Confirm Helio payment | `POST /api/payments/confirm` | Helio webhook payload | Helio webhook; signature-validated server-side | Never call from the browser and never mark a purchase complete only from a client callback. Helio calls this route. |
| Purchase history/receipts | `GET /api/payments/{userId}/history` | Current user ID | Required | Poll/refetch after checkout completion and show pending/completed/failed payments and receipt links. |

Payment records contain `paymentId`, `userId`, `tokenId`, `amount`, `currency`,
`status` (`Pending`, `Completed`, or `Failed`), `helioTransactionId`, `receiptUrl`,
and timestamps. The frontend success screen should distinguish “checkout returned”
from server-confirmed `Completed`; only the history endpoint/webhook-backed state is
authoritative.

## Feature and Page Request Plans

Use these request sequences as the implementation blueprint. Independent reads may
run in parallel, but dependent requests must wait for their IDs/auth state.

### Home / Discover

1. Fetch the main rail with `GET /api/tokens/feeds/trending?limit=...`.
2. Fetch featured and new rails with `GET /api/tokens/feeds/featured` and
   `GET /api/tokens/feeds/new`.
3. For advanced search/filter/sort, call `GET /api/tokens` with URL-backed query
   parameters instead of filtering an incomplete page in memory.
4. Optionally load creator/collector leaderboards from the two social leaderboard
   endpoints. Anonymous users can use every request in this plan.

### Token details

1. Load `GET /api/tokens/{tokenId}` as the blocking page request.
2. In parallel, load `GET /api/tokens/analytics/{tokenId}` and
   `GET /api/social/tokens/{tokenId}/engagement` for analytics and chatter.
3. If the creator card is shown, use the token's `creatorId` with
   `GET /api/users/{creatorId}` and `GET /api/social/reputation/{creatorId}`.
4. Require login for like/comment/claim/checkout actions. After a like or comment,
   invalidate engagement and whichever token detail/feed cache owns the like count.

### Public profile

1. Load `GET /api/users/{userId}` and `GET /api/social/reputation/{userId}`.
2. Load the first pages of followers, following, and activities as their tabs open.
3. Use `POST /api/social/follow` or `/unfollow` for the authenticated viewer.
4. To display a creator's published tokens, query `GET /api/tokens` only if the
   backend supports an agreed creator filter. The currently documented token query
   does **not** include `creatorId`, so this section cannot otherwise be complete.

### Authenticated dashboard

1. After exchange, load the current user profile.
2. In parallel, call `GET /api/social/feed/{userId}`,
   `GET /api/claims/{userId}`, `GET /api/notifications/{userId}`, and
   `GET /api/payments/{userId}/history`.
3. Lazy-load followers/following/reputation when their widgets become visible.
4. Refetch the relevant query after any claim, social, preference, or payment write.

### Claim submission and tracking

1. Select a token from `GET /api/tokens` or start from Token Details.
2. Submit the validated claim with `POST /api/claims`.
3. Navigate to the dashboard claim history backed by
   `GET /api/claims/{userId}` and highlight the returned/new claim.
4. Notification delivery after approval is event-driven; users see it through
   `GET /api/notifications/{userId}`. Do not send the notification from the client.

### Moderator queue

1. Gate the route using the exchanged user's role, then let the backend enforce it.
2. Fetch `GET /api/claims/pending`.
3. Enrich rows only as needed with `GET /api/users/{userId}` and
   `GET /api/tokens/{tokenId}`; batch/deduplicate repeated IDs in the query cache.
4. Submit decisions through `PUT /api/claims/{claimId}/review`.
5. Role administration, if part of the moderator UI, uses
   `PUT /api/users/{userId}/role` separately from claim review.

### Checkout / purchase

1. Require a valid backend JWT and trusted token/offer amount.
2. Call `POST /api/payments/checkout`, then pass the returned session/URL to Helio.
3. Treat the Helio client completion callback as a reason to show “confirming” and
   refetch `GET /api/payments/{userId}/history`, not as proof of payment.
4. Display the server-confirmed status and `receiptUrl`; provide retry/support UI for
   `Failed` and a pending state for delayed webhook processing.

## Mission Feature API Extensions

The following contracts complete the product mission and are required alongside the
core endpoint catalog above. Prefer subject-derived `/me` routes for authenticated
data and the generalized follow API for new code; older user-ID and `/follow`
routes are compatibility contracts only.

### Fast project launch and discoverability

| Feature | Endpoint | Request/Auth | Frontend behavior |
| --- | --- | --- | --- |
| Upload project art | `POST /api/tokens/media/upload-url` | `{ fileName, contentType, assetType: "Logo"\|"Banner" }`; Developer auth | Upload directly to the returned signed URL, then put the returned `assetUrl` in the draft. Validate type, dimensions, and size before requesting the URL. |
| Publish project home | `POST /api/tokens/{tokenId}/publish` | Owner/Moderator auth | Require logo, banner, official links, network, and contract data; show the server-set `publishedAt`. |
| Creator projects | `GET /api/tokens/by-creator/{userId}?limit=&offset=` | Optional auth | Populate developer/KOL profile project tabs without downloading every token. |
| Network directory | `GET /api/tokens/networks` | Public | Populate network discovery and follow controls from server-supported values. |
| Sentiment history | `GET /api/tokens/{tokenId}/sentiment?window=24h\|7d\|30d\|all` | Public | Render hot/not-hot totals and time-series direction with the selected window. Do not describe the result as investment advice. |

Token create/edit forms must include `logoUrl`, `bannerUrl`, `websiteUrl`, structured
`socialLinks`, and `network`. `GET /api/tokens` also supports `network` and
`creatorId`. Always label sponsored placement; never mix it into organic trending.

### Tracking KOLs, projects, and networks

| Feature | Endpoint | Request/Auth | Frontend behavior |
| --- | --- | --- | --- |
| Follow any target | `POST /api/social/follows` | `{ targetType: "User"\|"Token"\|"Network", targetId }`; required | Use one reusable follow control across KOL, project, and network pages. |
| Unfollow target | `DELETE /api/social/follows/{targetType}/{targetId}` | Required | Update the matching cached relationship only after success or roll back optimistic UI. |
| My tracked targets | `GET /api/social/follows/me?targetType=&limit=&offset=` | Required | Power dashboard tabs for people, projects, and networks. |

The original `POST /api/social/follow` and `/unfollow` routes remain user-follow
aliases. New UI should not mix them with generalized follows in the same action.

### Timestamped KOL support and verified identity

| Feature | Endpoint | Request/Auth | Frontend behavior |
| --- | --- | --- | --- |
| Connect channel | `POST /api/users/{userId}/social-channels` | Provider authorization code and redirect URI; same user | Complete provider OAuth without exposing provider secrets to browser storage. |
| Verify channel | `POST /api/users/{userId}/social-channels/{platform}/verify` | Provider challenge response; same user | Display verification only from the server response. |
| Disconnect channel | `DELETE /api/users/{userId}/social-channels/{platform}` | Same user/Moderator | Warn that KOL support capability may be affected. |
| Public channels | `GET /api/users/{userId}/social-channels` | Public | Show handles, platforms, and server verification timestamps—not authorization tokens. |
| Private bootstrap | `GET /api/users/me` | Required | Load private profile and capabilities after JWT exchange; use capabilities for route/action guards. |
| Timestamp support | `POST /api/social/tokens/{tokenId}/support` | `{ statement }`; verified KOL | Show the immutable server `createdAt`; never create a client-side “official” timestamp. |
| Withdraw support | `DELETE /api/social/tokens/{tokenId}/support` | Support owner | Preserve the original record and display withdrawal time when history is shown. |
| Project supporters | `GET /api/social/tokens/{tokenId}/supporters?includeWithdrawn=&limit=&offset=` | Public | Render active verified supporters and clearly distinguish withdrawn historical support. |

### Community votes and hype direction

| Feature | Endpoint | Request/Auth | Frontend behavior |
| --- | --- | --- | --- |
| Cast/change vote | `POST /api/social/tokens/{tokenId}/vote` | `{ value: "Hot"\|"NotHot" }`; required | One current vote per user; replace the selected value and refresh aggregate sentiment. |
| Remove vote | `DELETE /api/social/tokens/{tokenId}/vote` | Required | Clear the viewer selection and refresh aggregates. |
| Vote state | `GET /api/social/tokens/{tokenId}/vote` | Optional | Render totals and, when logged in, the viewer's current selection. |

Voting UI must be rate-limit aware, must not promise financial outcomes, and must
not equate paid promotion with community sentiment. Social Service is authoritative
for votes and engagement; Token Service sentiment is its aggregate projection.

### Insights, community content, and KOL monetization

| Feature | Endpoint | Request/Auth | Frontend behavior |
| --- | --- | --- | --- |
| Content feed | `GET /api/social/posts?authorId=&tokenId=&access=&limit=&offset=` | Optional | Show public posts and only entitled subscriber previews/content. |
| Post details | `GET /api/social/posts/{postId}` | Optional/public or entitled subscriber | Handle `403` with a subscription call to action, not a missing-content state. |
| Publish insight | `POST /api/social/posts` | `{ tokenId?, content, mediaUrls, access }`; KOL/Developer | Label subscriber-only posts before publishing and sanitize previews. |
| Edit/delete insight | `PUT /api/social/posts/{postId}` / `DELETE /api/social/posts/{postId}` | Owner/Moderator | Refresh feeds/details and preserve an appropriate removed-content state. |
| Start creator payment | `POST /api/payments/creator-checkout` | `{ creatorId, purpose, postId?, amount, currency }`; required | Use for subscription, tip, or premium-post checkout. Server pricing is authoritative. |
| Check entitlements | `GET /api/payments/me/entitlements?creatorId=&postId=` | Required | Gate subscriber posts only from server-confirmed entitlements. |
| Cancel renewal | `DELETE /api/payments/subscriptions/{subscriptionId}` | Subscription owner | Display paid-through expiry returned by the server; do not imply immediate refund. |
| Creator earnings | `GET /api/payments/creators/me/earnings?from=&to=&limit=&offset=` | KOL/Creator | Private creator dashboard only; never cache into public profile data. |

After Helio returns, show “confirming” until webhook-confirmed entitlement/history
appears. Tips, subscriptions, and premium access must never change vote, reputation,
verification, KOL-support, or organic trending displays.

### Verification, moderation, and notification completeness

| Feature | Endpoint | Request/Auth | Frontend behavior |
| --- | --- | --- | --- |
| Proof upload | `POST /api/claims/attachments/upload-url` | File metadata; required | Upload via signed URL and submit only the returned reference in the claim. |
| Public verification badge | `GET /api/claims/{claimId}/public-status` | Public | Render only public status/provenance; never reviewer notes or evidence. |
| Reviewed claim audit | `GET /api/claims/reviewed?status=&reviewerId=&limit=&offset=` | Moderator | Power approval history with filters. |
| Appeal rejection | `POST /api/claims/{claimId}/appeal` | `{ reason, proofFields, attachments }`; owner | Allow one appeal as specified by the backend and show its returned status. |
| Notification inbox | `GET /api/notifications/me?unreadOnly=&limit=&offset=` | Required | Replace new-client use of the user-ID inbox route. |
| Read preferences | `GET /api/notifications/me/preferences` | Required | Initialize per-event/channel and digest controls. |
| Save preferences | `PUT /api/notifications/me/preferences` | Allow-listed settings; required | Persist and reconcile server-normalized values. |
| Mark read | `PUT /api/notifications/{notificationId}/read` | Owner | Update unread count optimistically with rollback. |
| Mark all read | `PUT /api/notifications/read-all` | Required | Clear the current user's unread inbox state. |

Notifications should cover followed-project launches, KOL support, new posts,
followers, vote milestones, subscriptions, and verification decisions. Batch noisy
vote activity and honor channel opt-outs immediately.

## Documented Backend Gaps and Frontend Constraints

Several features in the product vision do not yet have a complete REST contract.
Keep them behind feature flags, implement only local/non-authoritative prototypes,
or agree new backend endpoints before presenting them as persisted features:

- **Claim drafts:** no create/read/delete draft endpoints are documented. Do not
  represent browser storage as cross-device server data.
- **Pagination metadata:** list endpoints specify arrays and some `limit`/`offset`
  parameters but no totals, cursors, or standard response envelope.
- **Unlike/current-user-liked:** Social Service is authoritative, but explicit
  unlike and viewer-like-state semantics remain undocumented.
- **Comments:** creation and engagement retrieval exist, but edit/delete/report and
  explicit comment pagination are not documented.
- **Token lifecycle:** update exists, but token delete/deactivate and ownership
  authorization details are not exposed as frontend contracts.
- **Token cart/bundles and refunds:** creator monetization and single-token checkout are defined, but multi-item carts, bundles, and refunds still require contracts.

These are contract gaps, not invitations to guess route names or payloads. Record
any agreed backend additions here before wiring them into the SPA.

## Frontend Delivery Blueprint

The SPA integrates with independently deployable services through the API Gateway;
it must not depend on service database schemas, Service Bus, or deployment order.
The backend integration rules and workflow ownership are defined in
`../backend/microservice-integration-instructions.md`.

### Modules and data ownership

Use feature modules (`auth`, `projects`, `people`, `social`, `claims`,
`notifications`, `payments`, `moderation`) and one generated/typed client per API
domain. Keep wire DTOs separate from view models so legacy array responses and new
paginated `{ items, limit, offset, total }` responses can be normalized in one
adapter. Never import a persistence document shape into UI components.

Recommended client infrastructure:

- `gatewayClient`: base URL, JSON/problem-details parsing, correlation ID, timeout,
  cancellation, and safe retry policy;
- `authSession`: Privy exchange, in-memory platform JWT, `/users/me` bootstrap, and
  capability checks;
- domain clients for users, tokens, social, claims, notifications, and payments;
- query keys scoped by domain/resource/filter, with mutation-specific invalidation;
- an RFC 7807 error mapper that preserves field errors and `traceId` for support;
- a single feature-flag/config layer for migration aliases and API capabilities.

The browser must not automatically retry a write unless it sends the same backend-
supported idempotency key. Generate a key for checkout, claim submission, publish,
follow, vote, and KOL-support actions and retain it only until the operation reaches
a definitive response. Cancel stale search/list reads and never retry `401`, `403`,
or validation failures.

### Eventual-consistency UX

Token follower, supporter, vote, reputation, feed, and notification projections are
updated asynchronously. After an authoritative Social write, render the returned
Social state and mark derived Token counters as updating; invalidate them rather
than adding counts in two places. After publishing, approval, or payment, show a
processing state until the relevant discovery, verification, notification, or
entitlement read confirms convergence. Never turn a Helio browser callback, local
timestamp, or optimistic counter into confirmed server state.

### Implementation sequence

1. Build gateway/error/auth infrastructure and capability-based route guards.
2. Generate or hand-code domain clients from reviewed OpenAPI contracts and add
   contract fixtures for success, problem details, legacy lists, and paginated lists.
3. Deliver anonymous discovery, token detail, network, public profile, content, and
   sentiment pages without requiring authentication.
4. Add authenticated follows, votes, comments, notifications, claims, and private
   dashboard using subject-derived `/me` routes.
5. Add developer project draft/media/publish flows and KOL verification, support,
   post, subscription, and earnings flows.
6. Add moderator review/audit routes, then accessibility, responsive behavior,
   observability, abuse/error states, and end-to-end tests.

### Frontend definition of done

- Every page documents its blocking and deferred API requests, empty/error/loading
  states, capabilities, cache keys, and mutation invalidations.
- Public routes work without JWT; protected routes handle `401` and `403`
  differently and never rely only on client-side role guards.
- Tests cover auth exchange/expiry, problem details, dependency `503`, rate limit,
  stale/out-of-order responses, optimistic rollback, signed uploads, publish,
  timestamped support, vote replacement, claim review, and webhook-delayed payment.
- Accessibility covers keyboard operation, focus management, reduced motion,
  semantic status announcements, alt text for project media, and non-color status.
- Browser telemetry propagates correlation IDs and records route/API performance
  without JWTs, wallet proofs, private content, signed URLs, or payment data.
- End-to-end contract tests run against the Gateway with all services in containers;
  no test or production code connects directly to a service database.

## Development Setup

1. Create the app with TypeScript support using Vite:
   - `npm create vite@latest . -- --template react-ts`
2. Install dependencies:
   - `npm install react react-dom` (if needed)
   - `npm install @privy-io/react-auth @heliofi/checkout-react tailwindcss postcss autoprefixer`
   - `npm install react-router-dom` (if using Vite)
3. Configure Tailwind:
   - `npx tailwindcss init -p`
   - add content paths and theme extensions
4. Set up Privy auth provider and checkout provider in
   `src/main.tsx` / `src/pages/_app.tsx`.
5. Build the UI with responsive layouts and token-first interactions.

## Design Principles

- Make every screen feel like a meme token clubhouse.
- Prioritize discovery, social context, and token identity.
- Keep public browsing simple; make auth optional until users want to follow, vote, submit, publish, or purchase.
- Ensure the app is polished, mobile-friendly, and strongly branded around meme token culture.

## Summary

This frontend should be a modern React + TypeScript app with Tailwind styling, Privy authentication, and Helio checkout for purchase flows. The experience should reinforce the Meme Token Hub brand by combining playful design with powerful token discovery, creator/collector workflows, and secure authenticated features.
