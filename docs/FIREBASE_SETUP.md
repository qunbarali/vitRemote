# Firebase and TURN Setup Checklist

This checklist is for the future internet-access implementation. Do not deploy the app with permissive test rules.

## 1. Create Firebase project
1. Create a dedicated Firebase project for vitRemote (separate development and production projects are recommended).
2. Select Firestore and Realtime Database regions close to expected users and review data-residency requirements.
3. Enable Firebase Authentication and choose supported sign-in providers. Email/password or Google sign-in are reasonable initial choices; avoid anonymous authentication for device ownership.
4. Create Firestore and Realtime Database.
5. Apply the restrictive templates in this directory only after corresponding Cloud Functions and participant-ACL flow are implemented and tested in Firebase Emulator Suite.
6. Enable App Check for supported clients after registering Android and web app identities.
7. Configure billing alerts and usage budgets. Cloud Functions deployment and TURN relay traffic may require paid services.

## 2. Register Android and web apps
- Register Android package com.vvtool.vitremote.
- Download google-services.json into app/ for local builds.
- Register a Web app and store its public Firebase configuration in the web build environment.
- Never commit service-account JSON, Admin SDK private keys, TURN shared secrets, or production credentials.
- Firebase client API keys are identifiers, not authorization secrets; rules, Authentication, App Check, and server-side authorization remain mandatory.

## 3. Cloud Functions
Implement callable/HTTPS functions for:
- registerDevice: authenticated owner registers a device with a generated opaque device ID.
- heartbeatDevice: updates last-seen/online state after verifying ownership.
- revokeDevice: owner revokes a device and invalidates pending sessions.
- createShare / revokeShare: owner grants or removes named viewer access.
- requestSession: validates viewer share and device state, creates a short-lived session, and writes participant ACL to RTDB.
- approveSession / rejectSession: device owner confirms or rejects the pending request.
- endSession: participant ends a session; server marks it closed and schedules cleanup.
- issueTurnCredentials: validates active session and returns short-lived TURN credentials.

All functions must validate Firebase Auth, App Check where available, input schemas, ownership, rate limits, session expiry, and permissions. Use Admin SDK only in server code.

## 4. TURN service
Choose a maintained TURN provider or deploy coturn. Configure UDP and TCP relay support, plus TLS where needed; short-lived REST credentials generated server-side; strict bandwidth and allocation limits; monitoring and abuse controls; and cost alerts. Never ship a static TURN secret in APK, website source, or repository.

## 5. Local verification
Use Firebase Emulator Suite for Authentication, Firestore, Realtime Database, and Functions. Add automated tests proving:
- Anonymous and unauthenticated reads/writes are denied.
- A user cannot read another user's device or FCM token.
- A viewer cannot request a session without an active share.
- A participant cannot read or write another session's signalling.
- A revoked or expired session cannot signal.
- Only server code can create participant ACLs and change session lifecycle.
- Session creation and signalling are rate-limited and cleaned up.

## 6. Secrets and configuration
A working Firebase environment requires the project owner to create the Firebase project and local configuration. Do not paste Admin SDK service-account private keys into chat or commit them to GitHub. Use GitHub Actions secrets or a managed deployment identity for CI/CD.
