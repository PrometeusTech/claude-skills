Read this when the change touches a React Native / Expo app, or an endpoint one calls.

# Mobile tests

## What each layer can prove

| Layer | Proves | Needs |
|---|---|---|
| Unit tests of logic (Jest) | rules, formatting, reducers, queue and retry logic | nothing |
| Component tests (`jest-expo` + React Native Testing Library) | a screen's states and interactions, queried by role / label / text | nothing |
| API compatibility | the oldest supported build's requests and expectations against the new API | the backend's tests / contract (mobile-release-compat) |
| UI flows (Maestro or Detox) | navigation and flows on a simulator / emulator build | a built app and a simulator — usually not available in a cloud container |
| A person on a device | push, deep links from outside, screen reader, keyboard, camera, biometrics, real network changes, store build | a phone |

## Rules

- Keep logic out of components so the first two layers carry most of the weight.
- Component tests cover every state (loading, empty, error, offline, no permission), the largest
  font scale where layout can break, and both platforms' branches (`Platform.OS`).
- Offline and lifecycle are tested at the logic level: the write queued while offline is sent
  once on reconnect; a response arriving after logout is dropped; cached data from an older app
  version is migrated or discarded (mobile-offline-lifecycle).
- An API change is tested against **what an installed old build sends and reads**: removed or
  renamed fields, new enum values, new required parameters (mobile-release-compat).
- Anything that needs a simulator or a phone and was not run is listed as **"needs a device"**
  with the steps, in the evidence table. It is never reported as verified, and never replaced by
  "the web version works".

## Device checklist to hand to a person

Install the build → sign in → the changed flow on a small and a large phone → rotate / background
/ return → airplane mode during a write → notification tap with the app closed, in background and
open → link from another app → screen reader on the changed screen → largest text size → Android
back button.
