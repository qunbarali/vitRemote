# vitRemote Internet Access Architecture

## Status
This document defines the target design for internet access. The current application remains LAN-only until the Android, web client, Firebase project, and TURN infrastructure are implemented and tested. This branch does not claim that remote access is already working.

## Goals
- Pair an Android device to an authenticated account.
- Let an authorized viewer request and establish a remote session from another network.
- Reuse the existing MediaProjection/H.264 encoder and AccessibilityService input implementation.
- Keep video and interactive control traffic off Firebase databases.
- Require explicit device-owner consent for each session by default.
- Keep LAN mode available as a local fallback.

## Target architecture
1. Firebase Authentication authenticates Android device owners and web viewers.
2. Cloud Firestore stores account-owned device records, device metadata, invitations, session metadata, and audit events.
3. Cloud Functions create/authorize sessions, validate device ownership and invitations, issue short-lived session grants, and mirror participant authorization into Realtime Database.
4. Firebase Realtime Database carries short-lived WebRTC signalling only: offer, answer, ICE candidates, and presence. It never stores video frames or remote-control events.
5. WebRTC carries encrypted H.264 video and a data channel for input commands.
6. STUN/TURN enables connectivity across NATs and restrictive networks. TURN is required for reliable connectivity when peer-to-peer paths fail; it is a separately operated service and may incur bandwidth costs.
7. Firebase Cloud Messaging may notify an offline/idle Android device of a pending connection request. A notification does not bypass Android user consent or MediaProjection requirements.
8. Firebase Hosting serves the browser dashboard.

## Session flow
1. Android signs in and registers a device record under the authenticated UID.
2. A viewer signs in and selects a device that the owner has shared with them.
3. The viewer calls a trusted Cloud Function to request a session.
4. The function verifies caller identity, device ownership/invitation, device availability, rate limits, and session policy; it creates a short-lived session record and participant ACL.
5. Android receives a pending-session notification or observes its own pending-session queue.
6. Android displays the requester and requires local approval unless the owner has explicitly enabled a narrowly scoped trusted-viewer policy.
7. The two clients exchange SDP and ICE candidates through Realtime Database.
8. The peers establish a DTLS-SRTP encrypted WebRTC connection. H.264 video travels on the video track; control commands travel on a reliable, ordered data channel.
9. Both sides can end the session. The backend marks it closed and removes signalling data after a short TTL.

## Firestore data model
All IDs are opaque random identifiers; never use email addresses, phone numbers, or device serial numbers as document IDs.
- users/{uid} — minimal profile and account preferences.
- users/{uid}/devices/{deviceId} — displayName, platform, appVersion, createdAt, lastSeenAt, online, fcmToken (protected; never readable by other users), consentMode.
- deviceShares/{shareId} — ownerUid, deviceId, viewerUid, createdAt, revokedAt, permissions.
- sessions/{sessionId} — ownerUid, viewerUid, deviceId, status, createdAt, expiresAt, approvedAt, endedAt, permissions. Create/update only through trusted Cloud Functions.
- auditEvents/{eventId} — minimal security events; avoid recording screen content, typed text, or secrets.

## Realtime Database signalling model
/sessionAccess/{sessionId}/{uid}: true is written only by trusted server code.
/signalling/{sessionId}/offer, answer, offerCandidates/{candidateId}, answerCandidates/{candidateId}, and /presence/{uid} are short-lived signalling records. Rules restrict each session to its two authenticated participants. Cloud Functions must set an expiry and clean up stale signalling records.

## Security requirements (release blockers)
- Firebase Auth required for all cloud operations.
- Firestore and RTDB rules deny by default; no public read/write rules.
- Admin SDK credentials exist only in Cloud Functions, never in the Android APK or browser bundle.
- Device pairing uses short-lived, single-use codes; never use the existing six-digit LAN PIN as an internet credential.
- Session grants are short-lived, bound to uid, deviceId, sessionId, and permissions.
- Device owner approval is required by default. Trusted-device mode must be explicit, revocable, visible, and limited to named viewer accounts.
- WebRTC uses DTLS-SRTP; signalling is authenticated and session-scoped.
- TURN credentials are short-lived (REST-authenticated coturn or equivalent); never ship static TURN passwords in the app.
- Rate-limit pairing, session creation, PIN attempts, and signalling writes.
- Validate every data-channel command against an allowlist, coordinate bounds, message-size limits, and current session permissions.
- Add connection caps, timeouts, replay protection, and cleanup.
- Do not expose the existing raw HTTP/WebSocket server to the public internet.
- Do not log screenshots, video, clipboard contents, typed text, or credentials.
- Keep the local-only mode opt-in and clearly labelled; bind the LAN server to the intended interface where feasible.

## WebRTC media/control design
- Android: existing MediaProjection + MediaCodec H.264 encoder feeds a WebRTC video source/track. Select a maintained Android WebRTC artifact after confirming compatibility with minSdk 24.
- Browser: RTCPeerConnection receives the video track and renders it in a video element/canvas. WebCodecs is no longer the network transport; it may be used only for optional processing if justified.
- Control: one ordered, reliable data channel with a versioned JSON or compact binary protocol. Commands include pointer/touch, key/text, navigation and quality requests. No arbitrary shell, file access, or hidden input APIs.
- Backpressure: bound queued commands and media buffers; discard stale video frames rather than allowing latency to grow.
- Network recovery: ICE restart, bounded reconnect attempts, session expiry, and explicit UI state.

## Delivery phases

### Phase 0 — prerequisites and design (this branch)
- Architecture, data model, security rules, deployment checklist.
- Confirm Firebase project ownership and supported billing/region choices.
- Choose TURN provider and budget/usage alerts.

### Phase 1 — Firebase foundation
- Add Firebase Android and web SDK configuration.
- Implement Auth on Android and browser.
- Implement device registration, heartbeat, revocation, and owner-only Firestore rules.
- Implement callable session authorization and RTDB participant ACL.
- Add emulator-based rules tests and Auth/session function tests.

### Phase 2 — WebRTC transport
- Integrate Android WebRTC video track from H.264 encoder.
- Add browser peer connection and video rendering.
- Implement authenticated offer/answer/ICE signalling.
- Configure STUN and ephemeral TURN credentials.
- Keep LAN WebSocket path intact as fallback during migration.

### Phase 3 — remote control
- Port the existing command semantics to a versioned WebRTC data-channel protocol.
- Add per-session permissions and strict input validation.
- Require local approval and show persistent active-session notification/indicator.
- Add explicit stop/revoke controls.

### Phase 4 — dashboard and notifications
- Device list, online state, share/revoke, connection request, session status, audit history.
- FCM wake/request notification with Android background restrictions respected.
- Firebase Hosting deployment.

### Phase 5 — hardening and release
- Automated Firestore/RTDB rules tests, Cloud Functions tests, Android unit/instrumentation tests, browser tests.
- Test Wi-Fi-to-mobile-data, carrier-grade NAT, restrictive networks, TURN-only, network loss, rotation, background/foreground, and Android 7 through current supported versions.
- Verify bandwidth, latency, battery, memory, and Firebase/TURN costs.
- Remove debug signing from release; add a user-owned release signing process.
- Publish privacy notice, threat model, setup guide, and rollback instructions.

## Required owner-provided deployment inputs
A working deployment requires:
- A Firebase project ID and Android google-services.json.
- Web Firebase app configuration.
- Enabled Authentication providers.
- Firestore and Realtime Database instances and selected region.
- Cloud Functions deployment permissions and billing plan where required.
- TURN endpoint/provider and secret-management setup.
- A decision on whether sessions always require on-device approval (recommended) or whether explicitly trusted viewers may connect without per-session approval.

## Acceptance criteria
Internet access is not complete until an authenticated owner can pair a device, an authorized viewer on a different network can request and receive approval, WebRTC can connect through TURN-only networking, video and input work, unauthorized users are rejected by backend rules, sessions expire and clean up, and automated tests pass. A successful Gradle build alone is not sufficient.
