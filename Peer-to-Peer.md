# Peer-to-Peer

Two peers behind NAT cannot dial each other directly. znet's P2P module solves
this the usual way: both connect out to a rendezvous server, learn each other's
external address, then punch simultaneously so each one's NAT sees the other's
traffic as a reply to something it already sent.

The result is an ordinary `PeerSession`. Once it exists, everything else in this
wiki applies unchanged.

## The pieces

| | |
| --- | --- |
| `PeerLocator` | Talks to the rendezvous server, exchanges addresses, drives the punch |
| `p2p::MeshLocator` | The same, but stays on the relay and brokers any number of punches |
| `p2p::Host` | The shared UDP socket a mesh punches from, and the thread that drives its sessions |
| `p2p::PunchSync` | The punch itself. Called by the locator; usable directly if you have addresses already |
| `p2p::IsInitiator` | The tiebreak: of two peers, exactly one gets `true` |
| `rendezvous-server` | A ready-to-run rendezvous server in the repo |

## Usage

```cpp
// the locator's Wait() returns once punching resolves, so hold the session
// yourself if the connection should outlive it
std::shared_ptr<PeerSession> g_session;
std::unique_ptr<p2p::PeerLocator> g_locator;

bool OnPeerReady(p2p::PeerLocatorReadyEvent& event) {
  // registered with the rendezvous server under event.peer_name(); ask for
  // whoever you want to reach
  g_locator->AskPeer("the-other-peer");
  return false;
}

bool OnPeerConnected(p2p::PeerConnectedEvent& event) {
  g_session = event.session();

  // the session has finished its handshake by the time this fires, so its
  // codec and handler belong right here. See "Readiness" below.
  g_session->SetCodec(BuildMyCodec());
  g_session->SetHandler(std::make_shared<MyPacketHandler>(g_session));

  // both peers run the same code, so one has to speak first. this derives it
  // from the punch id so the two sides never both pick the same answer.
  if (p2p::IsInitiator(event.punch_id(), event.self_peer_name(),
                       event.target_peer_name())) {
    SendFirstPacket(g_session);
  }
  return false;
}

void OnEvent(Event& event) {
  EventDispatcher dispatcher{event};
  dispatcher.Dispatch<p2p::PeerLocatorReadyEvent>(ZNET_BIND_GLOBAL_FN(OnPeerReady));
  dispatcher.Dispatch<p2p::PeerConnectedEvent>(ZNET_BIND_GLOBAL_FN(OnPeerConnected));
}

int RunPeer() {
  p2p::PeerLocatorConfig config{"rendezvous.example.com", 5001};
  g_locator.reset(new p2p::PeerLocator(config));
  g_locator->SetEventCallback(ZNET_BIND_GLOBAL_FN(OnEvent));
  if (g_locator->Connect() != Result::Success) {
    return 1;
  }
  g_locator->Wait();  // returns once punching resolves, either way
  return 0;
}
```

## Events

| Event | When | Accessors |
| --- | --- | --- |
| `PeerLocatorReadyEvent` | Registered with the rendezvous server | `peer_name()`, `endpoint()` |
| `PeerConnectedEvent` | The punch landed and the session is ready | `session()`, `punch_id()`, `self_peer_name()`, `target_peer_name()` |
| `PeerLocatorFailedEvent` | Something on the way to a peer failed | `phase()`, `reason()`, `target_peer()` |
| `PeerLocatorCloseEvent` | The locator shut down | None |

`endpoint()` is this peer's address as the rendezvous observed it: the public
mapping other peers are told to punch.

## Three things that catch people out

**`Wait()` returns when punching resolves, not when you are done.** The locator's
job ends once it has produced a session. If you let the locator go out of scope
without holding the session, the connection goes with it. Keep the `shared_ptr`
somewhere that outlives the locator, as the example does.

To reuse a locator for another peer, call `Connect()` again and handle the events
again.

**Somebody has to speak first.** Both peers run identical code, so without a
tiebreak both would wait for the other. `p2p::IsInitiator` derives the answer
from the punch id and the two names, so the two sides always disagree: exactly
one gets `true`.

That flag is also the session's `is_initiator`, and there it means the
*connecting* role: the initiator offers a key and adopts whatever the other end
states, so the peer that gets `false` is the accepting side and its `options`
decide encryption and compression. See
[Encryption and Compression](Encryption-and-Compression). `PeerLocator` gives
you no say in those options, since `PunchSync` builds the session with the
defaults; a mesh punches with `MeshLocator::Config::session_options`.

**Readiness is part of the punch.** A punched session still owes its own
handshake, and that handshake owns the session's codec and handler until it
lands, so neither locator resolves a punch any earlier: `PunchSync` waits for
`IsReady()` on the worker, and `p2p::Host` holds its waiters until the tick
sees it. `PeerConnectedEvent` therefore always carries a session whose
handshake is done, which is what makes it the place for the codec and handler,
exactly like a server's connected event.

The cost is that readiness shares the punch budget: a peer that answers but
never settles fails with `Result::Timeout`. `PunchSync` spends one budget on
the two together, while `Host` allows its timeout for each.

## Transport

The rendezvous server decides the transport of the punched connection, so the
two peers can never disagree: `-c tcp|zdt` on the shipped binary, or
`RendezvousServer::Config::punch_connection_type` when embedding it. The
default is ZDT, which is the better fit for traversal: it is UDP underneath,
and UDP hole punching works through more NATs than TCP's simultaneous open
does. The relay's own listener stays TCP either way.

## When it fails

Every failure surfaces as a `PeerLocatorFailedEvent` carrying the phase, a
`Result` reason and the peer name being sought:

- `PeerLocatorPhase::Relay` - the link to the rendezvous server died.
- `PeerLocatorPhase::Rendezvous` - the exchange on it failed; today that is
  `Result::PeerNotFound`, the relay's answer when the asked-for name is not
  registered. The relay link stays up, so `AskPeer` can simply be called
  again.
- `PeerLocatorPhase::Punch` - the hole punch itself failed. `Result::Timeout`
  is the usual reason, and covers a session that punched through but never
  finished its handshake. `Result::IncompatibleVersion` is a ZDT protocol
  mismatch, and a TCP punch that met nothing but refusals reports
  `Result::CannotConnect`. A mesh punch adds `Result::AlreadyStopped` when the
  host was stopped under it and `Result::InvalidBackend` if the relay brokered
  a TCP punch to a mesh, and uses `Result::CannotConnect` for a session that
  died before it went ready.

On the one-shot `PeerLocator`, Relay and Punch failures are followed by
`PeerLocatorCloseEvent`, the terminal "no session is coming" signal; success is
`PeerConnectedEvent` instead. A `MeshLocator` closes only on relay loss, since
a failed punch there costs one peer and leaves the rest of the mesh alone. The
[p2p example](https://github.com/teoncreative/znet/tree/main/examples/p2p)
handles all of them.

## Same-network peers

Each locator reports every local IPv4 address it has at identify, paired with
the port it punches from, and the rendezvous relays them to the match as
further punch candidates, dropping any that matches the address it observed
itself. A multi-homed host cannot know which of its addresses the peer shares,
so it offers all of them; `p2p::kMaxPrivateEndpoints` caps what the protocol
carries at 32. Both transports race every candidate at once and the first
answer wins, so two peers behind the same NAT connect over the LAN without
relying on hairpinning. ZDT races from its one socket; TCP opens one socket per
candidate, all bound to the same local port, so a candidate nobody answers
costs a socket rather than a share of the budget, and offering more addresses
never makes the punch slower. The punched session's own handshake is what
confirms the right host answered.

A session `PunchSync` produces drives itself on a thread of its own, and that
thread dozes when idle rather than spinning, so holding a session open costs
roughly nothing between messages. A mesh's sessions share the host's single
tick thread, which naps the same way.

Punching without a rendezvous, the candidate list `PunchSync` and
`Host::StartPunch` take is the peer's addresses, however you exchanged them.
`GetLocalAddresses` (see
[Configuration Reference](Configuration-Reference#address-helpers)) is the half
of that exchange you produce: send every address rather than picking one, and
let the race settle which is reachable.

## Limits

Hole punching does not always work. Symmetric NATs assign a different external
port per destination, so the address learned from the rendezvous server is not
the one your peer must send to. The rendezvous also only ever observes the TCP
relay connection, and pairs the IP it saw there with the port the client claims
it punches from, so any NAT that does not map local port N to public port N
fails the same way. Observing the real UDP mapping is an open TODO. There is no
fallback relay in znet: if the punch fails, it fails, and your application
decides what to do next.

## Meshes: three or more players

`p2p::MeshLocator` is the many-peer flavor. It stays connected to the
rendezvous, `AskPeer` may be called any number of times, and every punch runs
asynchronously on one shared UDP socket owned by `p2p::Host`, because a NAT
hands out one public mapping per socket and every peer must be reached
through it. Each success fires its own `PeerConnectedEvent`, on the host's
thread, carrying a session that has already finished its handshake, which is
why that event is the place for its codec and handler. ZDT only, which the
rendezvous brokers by default; a relay running `-c tcp` cannot serve a mesh,
and a punch request naming TCP fails with `Result::InvalidBackend`.

`Host::StartPunch` allows its timeout for the punch and then the same again for
the handshake, so a peer that answers but never settles fails with
`Result::Timeout` after roughly twice the value passed. Both locators pass
5 seconds.

Losing the relay ends matchmaking, not the game: punched sessions live until
`Disconnect()` or their own idle timers close them, and `Connect()` rejoins
the relay with the mesh intact. `Wait()` follows the relay link, not the mesh,
so it returns while the punched sessions are still running.
`tests/p2p_host.cc` has a full three-player mesh as a working reference.

The one-shot `PeerLocator` remains the simple two-player path and the only
one that can punch TCP.

## Running a rendezvous server

The repo ships one:

```bash
cmake --build build --target rendezvous-server
./build/rendezvous-server/rendezvous-server
```

`-p` sets the port (default 5001), `-t` the bind address (default `0.0.0.0`)
and `-c tcp|zdt` the punch transport.

It needs a public address both peers can reach. It only brokers introductions,
and no traffic flows through it once the punch succeeds.

The brokering logic itself is `znet::p2p::RendezvousServer`
(`znet/p2p/rendezvous_server.h`), so it can also run inside a larger process:
construct it with a `Config`, call `Start()`, and read `bind_address()` back
if you bound port 0. The shipped binary is a thin wrapper over it.

A public broker is a spam target, so it defends itself on two levels.
`Config::options` is a full `ServerOptions`, meaning the listener-level
protections apply: allow/deny lists, the per-source connection throttle and
`max_connections`, which the listener enforces. On top of that,
`Config::max_requests_per_window` (default 30, over `Config::request_window`,
default 10 s) bounds the locator requests one connected client may make;
identify and connect-peer both count, a client over the limit is dropped, and
the connection throttle prices the reconnect. Zero disables the limit.
Identify is idempotent, so a client repeating it is handed the same name rather
than minting fresh registry entries.

## Status

The module is younger than the rest of the library. The rendezvous-and-punch
flow runs end to end in `tests/locator.cc` over both transports, and the mesh
in `tests/p2p_host.cc`. A mesh punches event-driven on the host's tick and
`Host::StartPunch` never blocks; the one-shot `PeerLocator` punches with a
blocking `PunchSync` on its own worker.

The one item TODO still tracks is the rendezvous observing the real public UDP
mapping instead of assuming the NAT preserves the local port, described under
[Limits](#limits).
