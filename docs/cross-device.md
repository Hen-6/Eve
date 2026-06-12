# Cross-Device Handoff — Eve (June 2026)

> **Status**: framework only. Implementation deferred per user decision.

The target scenario: Eve runs on the Mac. When the Mac sleeps, the iPhone
takes over. When both are awake, only one is "live" at a time — no
duplicated work, no conflicting state.

---

## Design space (light survey)

### 1. State sync

| Approach | Pros | Cons | Best for |
|---|---|---|---|
| **CRDT over LAN** (Yjs, Automerge) | Conflict-free merge, no central server, fast on LAN | Overkill for single user, requires both devices on same network (or Tailscale) | Privacy-first local sync |
| **Cloud relay** (PocketBase, FastAPI+SQLite) | Works across networks (cellular + home WiFi), realtime push via SSE/WS, single binary | You run a server, even a small one | Cross-network presence |
| **P2P over Tailscale + Syncthing** | End-to-end encrypted mesh, no relay trust | Need Tailscale, still need leader election on top | Privacy-focused cross-network |
| **iCloud Drive / CloudKit** | Zero infrastructure, Apple-native | Eventual, non-realtime, iOS background limits | Simple preference sync |

**Best for Eve**: cloud relay (PocketBase) as primary, mDNS/Bonjour for LAN optimization. Tailscale as an optional privacy alternative. iCloud Drive as a fallback for non-realtime state.

### 2. Process leadership / "who is live right now"

The cleanest pattern is a **TTL lease** on the relay (PocketBase record with expiry timestamp; the live device heartbeats the TTL). Combined with **OS power-state hooks**:

- macOS: `pmset -g`, `NSWorkspace.willSleepNotification`, lid-close events
- iOS: `UIApplication.willResignActiveNotification`, `scenePhase`

**Trigger flow**: Mac lid closes → Mac releases lease → iPhone wakes, sees no lease, acquires it. On Mac wake, Mac re-acquires if iPhone hasn't.

iOS constraints matter: **always-on microphone is not viable** on iOS. The iPhone's wake trigger must be the user opening the app, not a hot word.

### 3. Existing projects worth studying

| Project | What it teaches us |
|---|---|
| [pocketbase/pocketbase](https://github.com/pocketbase/pocketbase) | Single-binary realtime backend (REST + SSE/WS + auth + admin UI) — best fit for the Eve relay |
| [ueberdosis/hocuspocus](https://github.com/ueberdosis/hocuspocus) | Yjs server backend with awareness (the CRDT lane) |
| [local-first-web/state](https://github.com/local-first-web/state) | Automerge + Redux for local-first containers |
| [ailin546/filesync](https://github.com/ailin546/filesync) | Real-world Tailscale + Syncthing pairing |
| [pippyn/icloud3](https://github.com/pippyn/icloud3) | Home Assistant iCloud device tracker — same "is the other device present?" problem |
| [AgentStead/agentstead](https://github.com/AgentStead/agentstead) | Self-hosted AI agents with Convex realtime sync — closest analog to Eve's handoff problem |

---

## Recommended framework shape (interfaces only)

The framework should define the following five abstractions. Concrete
implementations come later.

```swift
// Core state container — the conversation history + pet state
protocol EveStateStore {
    func currentState() -> EveState
    func applyRemoteState(_ state: EveState) async throws
    func localStateChanges() -> AsyncStream<EveStateDelta>
}

// Who is in charge right now? One device is "live" at a time
protocol LeaderElection {
    var currentLeader: DeviceId { get async }
    func acquireLeadership() async throws   // blocks until won
    func releaseLeadership() async
    var onLeadershipChange: (DeviceId) -> Void { get set }
}

// How do we move state between devices?
protocol SyncTransport {
    func push(_ delta: EveStateDelta) async throws
    func pull(since: VersionVector) async throws -> (EveState, VersionVector)
    var lanPeer: LanPeer? { get async }  // optional mDNS shortcut
}

// OS power-state signals
protocol PowerStateMonitor {
    var onMacWillSleep: AsyncStream<Void> { get }
    var onMacDidWake: AsyncStream<Void> { get }
    var onIOSWillEnterBackground: AsyncStream<Void> { get }
    var onIOSWillEnterForeground: AsyncStream<Void> { get }
}

// The orchestrator that wires it all together
protocol EveHandoffCoordinator {
    func start() async
    func stop()
}
```

---

## Concrete v1 picks (for when we implement)

| Abstraction | v1 implementation | Why |
|---|---|---|
| `EveStateStore` | JSON file + monotonic version counter (no CRDT) | Conversation history is single-writer in practice |
| `LeaderElection` | Cloud-relay record with `expires_at` timestamp; live device heartbeats every 30s | Simple, robust, cross-network |
| `SyncTransport` | Relay REST for pull, relay SSE for push | One binary, no extra infra |
| `PowerStateMonitor` | `NSWorkspace.willSleepNotification` on Mac, `scenePhase` on iOS | Native, reliable |
| Handoff trigger | Mac lid close → release lease → iPhone acquires on next foreground | Mirrors Apple Handoff's mental model |

---

## Open questions to answer before we implement

1. **Relay SSE behavior on backgrounded iOS** — does the SSE connection survive `scenePhase == .background`? For how long? (Determines whether the iPhone can receive push-style notifications when the Mac sleeps, or whether we have to use APNs.)
2. **Minimum acceptable leader-election granularity** — sub-second vs 5-10s TTL.
3. **State size envelope** — how large does an Eve conversation history get? Determines whether full-state-on-every-change is OK or we need delta sync.
4. **Cross-network fallback** — if the relay is unreachable (server down), do we degrade gracefully to "Mac-only" mode, or block?
