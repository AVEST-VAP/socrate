# How Socrate works

## Glossary

This is the single glossary of the project. Code identifiers use the English terms; the UI is in French.

**Integrated project**: an application that uses Socrate. It owns its reviews and decides who may take part. Identified by a `projectId`.

**Review**: the durable set of explanations, questions and feedback around one piece of product work, usually one pull request. It can span several pages and outlives redeployments. Identified by a `reviewKey`.

**Preview**: a version of the application reachable by reviewers before release. Its address and lifetime do not define the lifetime of the review.

**Deployment**: one precise publication of the application, registered by CI with a `deploymentId`, a commit, a build id and a URL. Two deployments may serve the same review at the same address. A deployment is immutable and can be revoked.

**Review revision**: the immutable state of the explanations and questions prepared for one version of the work, identified by the digest of the canonical manifest. Old feedback keeps its original revision.

**Zone**: a part of the application that a reviewer understands, such as "reminder settings", with an entry route and instructions.

**Change marker**: an optional "New", "Changed" or "Feedback wanted" hint attached to a zone or a visible element.

**Question**: a precise question that deserves the product's judgement. It is neither an exhaustive test plan nor a formal sign-off.

**Wording under review**: a sentence selected for product review, with its context and variant. The selection may be empty.

**Target**: the element, text or area designated by the author of a feedback. A target may disappear in a later version without invalidating the feedback.

**Thread** (feedback): a discussion, open or resolved, started by a targeted comment, a wording proposal or a general comment. A reply belongs to its thread.

**Wording proposal**: a suggested replacement that keeps the original text and its context. It never changes the app's code or translations.

**Capture**: the image of the tab taken when a target is designated, stored with the published feedback. It is neither a recording of the session nor a reconstruction.

**Reviewer**: a person already signed in to the integrated application who explores and comments a review.

**Author**: the real person who publishes a message. A business account the person is impersonating is recorded separately as `exploring`.

**Archiving**: the end of the active period of a review, followed by a retention period before purge.

## Life of a review

1. **Preparation.** The developer or the coding agent adds a `.socrate/` folder to the app repository. A title, a before/now summary and at least one zone are required; change markers, questions and selected wordings are optional. See [integrate.md](integrate.md#the-socrate-manifest).
2. **Import.** For each preview build, CI sends `PUT /v1/projects/{project}/reviews/{review}/deployments/{deployment}` with the assembled manifest, the commit, the build id and the URL. The service validates the manifest, stores a revision (content-addressed by its RFC 8785 digest) and records the deployment's origin. Replaying the same import converges; the same id with a different payload is refused with `409 immutable_deployment`. The URL must match the project's `allowedOrigin` pattern.
3. **Review.** In the preview, the client asks the host backend for an identity assertion and exchanges it for a Socrate session. The toolbar appears without any prior click. Reviewers comment on an element, write a general comment, reply, resolve and reopen threads.
4. **Reading and answering.** The developer connects their coding agent once with `npx @meyer0x/socrate login`, approved in the preview. The agent lists the threads of the review, downloads the screenshots it needs, replies, and resolves a thread with a message and the commit that fixes it, in the developer's name. An automation without a person reads with a `review.read` token and follows the change log.
5. **Redeployment.** A new build is a new deployment, possibly with a new revision. Threads keep their original deployment and revision. A target that no longer exists stays explained by its screenshot and stored HTML excerpt.
6. **End.** Revoking a deployment ends reviewer sessions on it but keeps all data readable. Archiving the review makes it read-only and starts the retention period. Removing `.socrate/` from the app repository erases nothing in the service.

## Identity

Socrate has no user accounts. The host application vouches for its users.

- The host backend checks its own session, then signs a compact JWT with ES256, valid for at most 60 seconds, containing the real user (`sub`, `name`), the scope (`projectId`, `reviewKey`, `deploymentId`), the exact preview `origin`, the requested `capabilities` and, when the user impersonates a customer account, `exploring`.
- The service is configured per project with the expected issuer and its public JWK. There is no key discovery and no URL taken from the token.
- `POST /v1/auth/session` checks the signature, issuer, audience, dates, origin and deployment, consumes the token id once, and returns an opaque 256-bit bearer valid 5 minutes, stored as a hash. The browser keeps it in memory only.
- Capabilities are intersected with the project policy (`attestableCapabilities`). `thread.participate` allows publishing and replying. `thread.moderate` (the developer role) allows resolving and reopening any thread; authors can always resolve their own. A form field never grants a role.
- Every session request must carry the exact `Origin` of the session. Unregistered origins receive no CORS headers.

**Delegated agent tokens.** A coding agent acts in the name of a real person without any account outside the host. `npx @meyer0x/socrate login` starts a device authorization: the service returns a secret `deviceCode` kept by the tool and an 8-character `userCode` shown to the person. In a preview where they are signed in, the person types the code under **Connecter un agent**; the panel shows the agent, the machine and the project, and the person approves. The identity therefore comes only from the Socrate session of the panel, itself obtained from the host backend's assertion: the host has nothing to add, and no GitHub or other provider is involved.

- Approval freezes the real actor (never an impersonated account: approval is refused while `exploring`), the agent name and the capabilities of the session (`review.read`, `thread.participate`, `thread.moderate` if present), intersected with the project policy. The policy is checked again at every use.
- The token is 256 random bits, stored as a hash, valid 30 days without extension, for the whole project. It reads like `review.read`, replies, resolves and reopens with a mandatory message; it attaches images to its replies, and it never creates a thread, a proposal or an attachment, nor archives, purges or imports.
- It is refused with any `Origin` header: it serves tools, never a page. Start and exchange refuse `Origin` too.
- Residual risk: a script injected in a preview can obtain a session through the host's identity bridge, as the panel does, then approve without any click a code started by an attacker. The attacker then holds a 30-day token on the project, limited to reading, replying, resolving and reopening, instead of a 5-minute session. The person sees it under **Mes agents**, with the agent name and the machine name, and revokes it there; its messages show "via" and the agent name.
- Messages written with it record `via` (the agent name) and read "Claude via Name" in the panel; a resolution also records the commit and the latest non-revoked deployment of the review at the time of the write. The panel shows "Claude via Name" and "Corrigé par Claude · en ligne depuis 11 h 24" once a non-revoked deployment of the review carries that commit (`transition.liveSince`, computed at read), "· en attente de la prochaine preview" only while no deployment followed the resolution, and nothing more once a later deployment exists under another commit (`transition.liveState`: `live`, `pending`, `unknown`). The commit stays on hover; the deployment id is never shown.
- Mentions are text: `@Prénom Nom` shows **Pour moi** to that person in the panel, and nothing is sent outside. See [ADR 0013](adr/0013-mentions.md).
- A person hands a thread to their agent by writing `@agent` in a message. Nothing runs: `threads --for-agent` lists these threads when the agent is started, and a later message from a person cancels the instruction. See [ADR 0012](adr/0012-agent-handoff.md).
- The person lists and revokes their agents in the panel; the tool revokes its own token with `npx @meyer0x/socrate logout`. Revocation takes effect at the next request. A restore revokes every delegated token.
- Unknown codes typed in the panel are limited per person and project (5 failures in 10 minutes), pending codes per project (20). See [ADR 0009](adr/0009-delegated-agent-tokens.md).

Each submission (comment, reply, state change) is an intention with an idempotency key, frozen with the identity displayed at click time. If the response is lost, the client keeps the intention and retries with the same key; if the identity changed meanwhile, the retry is blocked rather than replayed under another user. The reviewer can explicitly abandon a pending retry; the UI says the earlier submission may already be published. When the signed-in user changes in the same tab, the host remounts the client (`key` on the component, or unmount and mount again).

## Captures

- A targeted comment needs a fresh image of the tab. The client asks for tab capture (`getDisplayMedia` with the current tab preferred) only when the reviewer starts targeting, and stops the tracks when the reviewer closes Socrate.
- Socrate's own controls are hidden from the captured frame. The client checks that the frame is fresh before using it, and converts CSS coordinates to image coordinates.
- Publication is a three-step protocol: reserve an operation in D1, `PUT` the bytes to R2 under an operation-specific key, then commit. Only the commit makes the thread visible. Expired reservations are cleaned without ever deleting a committed capture.
- The target records the URL, the route (and the host route when the element is in a same-origin iframe), the frame path, the rectangle, the viewport, the role, the text, a selector, a sanitized HTML excerpt with a bounded ancestor context and, when the element sits in a `dialog`, `[role=dialog]`, `[role=alertdialog]` or `[aria-modal=true]`, that container with its readable label and the control that opened it (`container`). Pins are relocated on later visits only when exactly one candidate matches; Socrate never picks the first of several matches.

### Targets

- **Editorial id.** An element carrying its own `data-socrate-id` (and instance) is found on any deployment when exactly one element has it.
- **Same deployment.** Without editorial id, the recorded ancestor context, then the positional selector confirmed by role and text or by the complete excerpt, each only with a single candidate.
- **Other deployment, by text.** The positional selector of another build designates nothing reliable. Socrate relocates the target only if exactly one element of the page, outside Socrate, has the same tag and role and an own text that starts with the whole own text of the recorded excerpt (text nodes, whitespace collapsed, case kept, 12 to 500 characters). Targets made from a selection (with a wording proposal) and targets without own text are never relocated this way. Hidden elements count as candidates; a unique candidate that is not rendered is not used. The uniqueness is checked again at each host mutation, so a twin appearing later removes the pin. Over 300 elements of that tag and role, Socrate gives up. The pin is drawn dashed and labelled "Position probable"; the list says "Voir sur la page · position probable". See [ADR 0010](adr/0010-readable-targets-after-redeploy.md).
- **Not found.** The list offers "Traiter ce retour", which opens the triage view on that thread. The rectangle and viewport are CSS pixels relative to the window at capture time, and the image is that window, so the scale is the image width over the viewport width (the device pixel ratio for a full-resolution capture) and scrolling needs no correction. In the editorial panel, "Voir où c’était" appears only after "Localiser la cible" failed: the capture cropped around the rectangle, with the reason (on the thread's own deployment the element is only not displayed right now; on another one the page has changed) and, when the target was in a dialog or panel, which one to open. Without capture, it shows the route, the targeted text and the excerpt.
- **Container opener.** `container.opener` is the control that opened the container, outside it: the single element whose `aria-controls` names the container, otherwise the last control activated (pointer, Enter or Space) outside it before targeting. It records the role, a one-line accessible name, a selector, `data-socrate-id` and `data-socrate-opener` when present. See [ADR 0015](adr/0015-container-opener.md).
- **Container name.** `container.label` is the first of `aria-labelledby`, `aria-label` and the first heading (`h1`-`h6`, `[role=heading]`) that is not a component name ("Dialog", "Modal", "Drawer"…). When all are generic, `container` is recorded without label. An older thread holding such a label is displayed as if it had none: "Dans une fenêtre ou un panneau".

### Triage view

"Traiter les N retours" in the list, or "Traiter ce retour" on a line, opens a full-window view, loaded on demand, in Socrate's own iframe: the host page does not navigate and nothing is added to the host. See [ADR 0011](adr/0011-full-screen-triage.md).

- **Queue.** All threads of the review in the chosen state (Ouvertes, Résolues). It is frozen when opened or filtered: a resolved thread stays in place, new threads join the end, and the position ("3/11") stays meaningful.
- **Capture.** The whole capture with the target framed; "Cible" or a click on the image crops around the target, "Ajuster" comes back. A general comment or a thread without capture gets a card without image. Only the active thread's image and its two neighbours are loaded, and bitmaps are released as they leave that window.
- **Conversation.** The usual conversation, with its rights: reply, resolve and reopen follow the same rules as elsewhere. Reply drafts live in the client, so they survive moving between threads.
- **Resolve and next.** "Résoudre et suivant" moves on only once the service confirmed the resolution. On failure the thread stays selected and shows the error. After the last thread: "Tout est traité", or "Fin de la file" with the number of threads skipped.
- **Back to the app.** "Voir sur la page" closes the view and goes to the recorded page (see [Going back to a target](#going-back-to-a-target)). If the target is not found, Socrate reopens its window through a marked opener, or points at the control that opened it, or says which window to open; its pin returns once the element is displayed.
- **Keyboard.** `J`/`K` or `↓`/`↑`, `R` to reply, `E` to resolve and move on, `Échap` to close. They follow the C shortcut setting and do nothing while typing; `Échap` always works, and in a field it first leaves the field.

### Moving, folding and hiding the toolbar

The toolbar may cover part of the app under review, so the reviewer can put it out of the way. The choices are kept for the tab's session (`sessionStorage`), like the width and side of the list.

- **Move.** Drag the toolbar from anywhere, buttons included, or focus its handle and use the arrow keys (`Maj` for larger steps). The position is a fraction of the free space, so the toolbar stays on screen after a resize, next to an open list and when folded. Its menu and messages open on the side that has room. While the list covers a narrow page, the toolbar goes back to the bottom band the list keeps for it. "Remettre la barre à sa place" in "Plus d'options" restores the original position.
- **Fold.** "Réduire la barre" keeps the handle, "Commenter", "Plus d'options" and "Agrandir la barre", in the bottom right corner unless the toolbar was moved. On a narrow screen this entry is in "Plus d'options".
- **Hide.** "Plus d'options → Masquer la barre" leaves a small tab at the edge of the screen. The tab, `Alt+Maj+S`, the C shortcut and a text correction bring the toolbar back.

### Own feedback

A reviewer comes back the next day to read the answers to their feedback, often written inside dialogs and drawers. See [ADR 0014](adr/0014-own-feedback.md).

- **Toolbar.** "Mes retours" appears once the signed-in person wrote the first message of at least one thread. Its badge counts their open threads whose last message is not theirs, the ones waiting for their answer: a reply from a person or an agent (their own agent included). Resolved threads leave the count. It is derived from the threads at each read (`ownThreads`, `ownReplies` and `replyTo` in `@socrate/contract`); nothing is stored and nothing is marked as read. Replying lowers the count; reading does not.
- **View.** The button opens the triage view on the "Mes retours" filter: the person's threads on every page and in every state, most recently active first (last message or last state change). Each line says the latest answer ("Réponse de Karim Benali · hier 17 h", "Résolu par Claude · …", "Résolu · …" for a resolution without message, whose author is not recorded) or "En attente de réponse". The main action is "Suivant"; "Résoudre" or "Rouvrir" stay secondary and do not move on, and `E` does nothing. Capture, framed target and container hint are those of the triage view. `Échap` closes the view, and the list if it was closed.
- **List.** A line shows the date of the thread's last activity, not its creation.

### Going back to a target

"Voir sur la page" and "Aller à la page" navigate the host only through its `navigation.go` adapter, same origin only. They never replay a click; the only click is on a control the host marked with `data-socrate-opener`.

- **Main document.** For a target of the main document (empty or absent frame path), Socrate goes to the pathname, query and hash of the recorded `target.url` when it has the preview's origin, otherwise to the route. A host dialog driven by the URL (`?modal=…`) therefore opens again. A value that is not a same-origin absolute path, such as `//host/…`, is never passed to `go`. The page counts as already displayed only when the full URL matches. Your `go` adapter must accept a query and a hash.
- **Iframe.** A target inside a same-origin iframe goes to the recorded host route.
- **Matching.** Pins, "Cet écran" and relocation keep comparing pathnames.
- **Container opener.** When the target is missing and its container's opener was recorded, Socrate looks for that control: by `data-socrate-opener`, then `data-socrate-id`, then the selector with the same role and accessible name, each time only a single rendered match. A control that still carries the recorded `data-socrate-opener` is clicked, and once the target appears Socrate scrolls to it and opens the thread. Any other control is never clicked: Socrate scrolls to it, frames it and says "Ouvrez « … » pour retrouver l’élément."; when the reviewer opens it and the target appears, the thread opens. The frame goes away with the hint. See [ADR 0015](adr/0015-container-opener.md).
- **Not found.** The thread opens in the list and stays shown whatever the page and state filters. When the target was in a dialog or panel whose opener is not found (or for an older thread), the open thread says which one to open ("C’était dans la fenêtre « … ». Ouvrez-la pour retrouver l’élément.").

- Messages can also carry up to four attachments: PNG, JPEG or WebP images up to 10 MiB, MP4 or WebM videos up to 50 MiB. Screen recordings in other formats are converted in the browser when possible.

## Isolation in the host page

- The client renders its UI in an `about:blank` iframe of the same origin, through a React portal, with its own styles and error boundary. A Socrate rendering error does not reach the host's React root, and host CSS does not leak in.
- The only permanent event interception is filtered to Socrate's own controls. Clicks on the host app are intercepted only while the reviewer is selecting a target.
- In production builds, the dynamic import, the styles, the manifest and the editorial attributes must disappear. The demo proves this on its build graph (`npm run measure:demo`).

## Data

D1 holds reviews, revisions, deployments, sessions, delegated agent tokens and pending device codes, threads, messages, proposals, targets, captures metadata, attachments metadata, idempotent operations and a change log. R2 holds screenshots and attachments. Migrations are numbered and checksummed; the Worker answers `503 not_ready` until its expected schema is applied and refuses a divergent schema with `schema_incompatible`.

The change log only says which threads changed; their values always come from the business tables. Each mutation writes its log entry in the same D1 batch.
