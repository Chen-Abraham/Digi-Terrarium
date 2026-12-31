# Digi-Terrarium — Software

[Project overview](README.md) · [Hardware plan](HARDWARE.md)

**Updated:** December 31, 2026  
**Software engineer:** Zai  
**Status:** Proposed requirements and implementation plan. No application code, dependency build, deployed backend, or passing live test suite has been verified in this repository.

## 1. What the software must do

Two partners share one digital pet. Each screen shows the same authoritative pet state, while each device can have its own appearance preferences.

The first milestone is a browser proof of concept, independent of the final display hardware. It needs one pet image, a hunger indicator, a background color, and a “Complete activity” button. Placeholder artwork is sufficient.

| Area | First prototype requirement | Later or unresolved scope |
|---|---|---|
| Accounts and pairing | Two separate authenticated users join one couple | Final onboarding, invitations, recovery and unpairing experience |
| Shared pet | Read and update one persistent pet record | Species, accessories, animation and growth |
| Activities | One deliberately simple action with server-controlled reward | Activity catalog, proof/completion rules and repeat limits |
| Personalization | Store a basic background preference | Full pet, habitat and device customization |
| Reliability | Refresh, retries, concurrent actions and reconnection work correctly | Production monitoring, updates and support tools |
| Music | Excluded from the proposed first technical milestone | Desired Spotify sharing; feasibility and permissions unverified |

A hunger-decay schedule, streak system, or penalty for missed activities has not been selected. Do not invent these rules in the first implementation.

## 2. Proposed components

**Client interface:** displays the pet, accepts input, shows connection status, and requests changes.

**Backend:** authenticates users, checks couple membership, validates actions, and commits state changes. Clients must not be trusted to decide their own reward.

**Persistent database:** stores membership, pet state, preferences and accepted actions.

**Update channel:** tells connected clients that state changed. On startup or reconnection, fetch the current authoritative snapshot rather than relying only on missed notifications.

A server-authoritative design is the proposed starting point: the backend owns the accepted state, and both clients display it.

## 3. Tools and protocols — candidates, not final selections

A previous guide explored TypeScript, Vite and Supabase. Reuse that work as a candidate, but verify the dependency setup and backend behavior before adopting it.

| Item | Purpose | Decision status |
|---|---|---|
| VS Code | Suggested editor for Zai; another IDE is acceptable | Workflow proposal |
| TypeScript | JavaScript with type checking for the browser prototype | Candidate from previous guide |
| Vite | Browser development/build tooling | Candidate from previous guide |
| Supabase | Candidate hosted authentication, database and update services | Account, cost and deployment not verified |
| HTTPS | Proposed authenticated requests between clients and service | Define the actual API during implementation |
| WebSocket-based updates or managed realtime | Candidate way to notify clients of changes | Select after backend choice |
| Bluetooth | Possible nearby provisioning/companion connection | Not the long-distance transport; role undecided |
| Device UI stack | Renders the pet on physical hardware | Depends on display and processor selection |

A native mobile app, MQTT broker, and custom desktop application are not requirements for this first proof. No package versions, service subscriptions or installation commands are approved by this document.

## 4. Proposed minimum data model

| Record | Suggested fields | Purpose |
|---|---|---|
| Couple | ID, created time | Shared ownership boundary |
| Membership | Couple ID, user ID, membership status | Defines which two users can access the pet |
| Pet | ID, couple ID, appearance, hunger value, version, updated time | Canonical shared state |
| Activity action | Operation ID, couple ID, actor ID, action type, result, created time | Retry protection and auditable changes |
| Preferences | User/device ID, allowed appearance settings | Personal settings separate from shared pet state |

Enforce the membership limit on the server. Bind operation IDs to the authorized couple and actor; an operation ID is not a substitute for authentication. Do not record unnecessary relationship details.

## 5. Activity update flow

1. Client generates an operation ID for one intentional action and retains it for retries.
2. Client submits the operation ID and action type using its authenticated session.
3. Backend checks current membership, action validity and any agreed limits.
4. In one database transaction, detect a duplicate operation or apply the valid reward and increment the state version.
5. Return the accepted result. A duplicate retry returns the original outcome without rewarding again.
6. Notify the other session; clients reconcile against the authoritative state.

Two distinct valid actions must not overwrite each other. Reuse the same operation ID when retrying one action, and a new ID for a genuinely new action. A separate gameplay rule is needed if repeated new actions should also be limited.

For the first prototype, show the last known pet and a clear offline state. Proposed default: disable new reward actions while offline; recover uncertain requests using their original operation IDs. Offline queues can be evaluated later.

## 6. Zai's first implementation sequence

1. Define pet fields, the reward amount and allowed bounds explicitly as prototype rules.
2. Create the smallest browser screen and document its development setup.
3. Add authentication and server-enforced couple membership.
4. Store one pet; verify read access with two users.
5. Implement the atomic activity operation and duplicate protection.
6. Add live updates, reconnection and readable error states.
7. Run the acceptance tests below and record actual results.
8. Commit source, dependency lockfile, database migrations and an environment-variable example with placeholders only.

Do not commit credentials or privileged backend keys. Document which configuration is safe for a client and which must stay server-side. Device credentials, revocation, reset and user ownership must be designed before physical devices join the pilot.

## 7. Acceptance tests

| Test | Expected result |
|---|---|
| Partner A completes one activity | Accepted state appears in both authenticated sessions |
| Refresh either session | Same stored pet is restored |
| Both partners act simultaneously | Both distinct valid actions apply once, within the agreed bounds |
| Resend an identical operation | No second reward; original result is returned |
| Response is lost after a successful write | Retry resolves safely using the same operation ID |
| Disconnect and reconnect | Latest snapshot appears; stale state does not overwrite newer state |
| Unrelated user guesses a pet ID | Reads and writes are rejected |
| User signs out or membership is revoked | Further protected access is rejected |
| Backend rejects or times out | UI reports uncertainty/error without claiming a confirmed reward |

For each result record the code revision, environment, steps, expected/actual behavior, date and evidence. No tests above are currently marked passed.

## 8. Hardware handoff

Publish a small client/backend contract before firmware begins: authentication, snapshot format, allowed commands, operation IDs, version handling, errors and reconnect behavior. Prototype this contract with a simulator.

A browser application cannot run directly on an STM32 or ESP32 as firmware. The physical UI may need a separate embedded implementation. Reuse the state contract and behavior tests even if the rendering code changes.

## 9. Open decisions

- Final backend, hosting region/cost and client stack.
- Invitation expiry, partner replacement, account deletion and pet ownership after unpairing.
- Activity limits, hunger behavior and low-pressure interaction rules.
- Direct device Wi-Fi versus a companion-device bridge.
- Device enrollment, credential revocation and firmware updates.
- Music integration feasibility and whether it belongs in an eventual first release.

These decisions should follow prototype evidence and customer needs, not be treated as completed work.
