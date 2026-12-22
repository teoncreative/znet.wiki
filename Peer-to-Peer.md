# Peer-to-Peer

Two peers behind NAT cannot dial each other directly. znet's P2P module gets
them connected in steps: each peer **gathers** the addresses it can be reached
at, a broker **exchanges** them, both **punch** every address at once, and a
**relay** carries the connection when no direct path works.

The result is an ordinary `PeerSession`. Once it exists, everything else in
this wiki applies unchanged, including the encryption: a relayed session is
encrypted end to end, and the relay sees ciphertext.

The whole module is [experimental](API-Stability); the pieces under
`p2p::internal` are usable but promise nothing.

## The steps

| Step | Call | What happens |
| --- | --- | --- |
| Gather | `Agent::Gather(reflectors, timeout, callback)` | Host candidates come off the interfaces at the punch port. A Reflexive one comes from asking a reflector (a `TraversalServer`'s address) what public mapping it sees the socket at. Two reflectors reporting different mappings is a symmetric NAT, and both are offered |
| Exchange | a broker | Pairs two gatherings. Each side gets a `PunchOffer` holding the other's candidates, reflexive first, then host, then a Relayed one with that side's token for a relay. `RendezvousServer` is znet's broker; the section below is for bringing your own |
| Punch | `Agent::Punch(offer, callback)` | Every candidate is raced at once and the first to answer wins. A Relayed candidate is bound right away but only carries punch traffic after `relay_delay`, so a working direct path always wins and the relay only ever does when nothing else can |
| Session | the callback | Fires on the agent's thread with a session whose handshake has finished, so its codec and handler belong right there |

## The pieces

| | |
| --- | --- |
| `p2p::Agent` | The one UDP socket everything happens on: the gathering, the punches in flight and the sessions they become, driven by one thread |
| `p2p::Candidate`, `p2p::PunchOffer` | A typed address and everything one peer punches from; `znet/p2p/punch.h` |
| `p2p/events.h` | The locator events and `PeerLocatorPhase`, shared by both locators |
| `p2p::PeerLocator` | The whole flow over znet's rendezvous, for two players or a mesh |
| `p2p::RendezvousServer` | The broker, embeddable, with an optional relay of its own |
| `p2p::TraversalServer` | A single-purpose `Reflector` and `Relay` on one port, embeddable in any broker |
| `p2p::RelayKeys`, `p2p::RelayPairing` | Signs and checks the tokens a relay asks for; `znet/p2p/relay_token.h` |
| `p2p::IsInitiator` | The tiebreak: of two peers, exactly one gets `true` |
| `p2p::tcp::PunchSync`, `p2p::tcp::PeerLocator` | TCP hole punching, kept apart; see [TCP](#tcp) |
| `p2p::internal` | The state machines the agent drives (`ZDTPunch`, `ReflectProbe`), `LocalCandidates`, and the offline datagram builders, for anyone assembling the steps differently |
| `rendezvous-server` | A ready-to-run rendezvous, with `--relay` |
| `traversal-server` | A ready-to-run relay and reflector for a broker elsewhere |

## Usage

```cpp
// the locator stays on the rendezvous; the session is what to hold on to
std::shared_ptr<PeerSession> g_session;
std::unique_ptr<p2p::PeerLocator> g_locator;

bool OnPeerReady(p2p::PeerLocatorReadyEvent& event) {
  // registered with the rendezvous under event.peer_name(), gathering done;
  // ask for whoever you want to reach, as many times as you like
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
  p2p::PeerLocatorConfig config;
  config.server_address = "rendezvous.example.com";
  config.server_port = 5001;
  g_locator.reset(new p2p::PeerLocator(config));
  g_locator->SetEventCallback(ZNET_BIND_GLOBAL_FN(OnEvent));
  if (g_locator->Connect() != Result::Success) {
    return 1;
  }
  g_locator->Wait();  // returns when the link to the rendezvous ends
  return 0;
}
```

`PeerLocatorConfig` also carries the punch socket's own `AgentConfig`
(bind address and the session options every punched session is built with)
and the three timers: `gather_timeout`, `punch_timeout` and `relay_delay`.
See [Configuration Reference](Configuration-Reference#peer-to-peer).

## Events

| Event | When | Accessors |
| --- | --- | --- |
| `PeerLocatorReadyEvent` | Named by the rendezvous and the gathering sent | `peer_name()`, `endpoint()`, `nat_type()` |
| `PeerConnectedEvent` | A punch landed and the session is ready | `session()`, `punch_id()`, `self_peer_name()`, `target_peer_name()` |
| `PeerLocatorFailedEvent` | Something on the way to a peer failed | `phase()`, `reason()`, `target_peer()` |
| `PeerLocatorCloseEvent` | The link to the rendezvous ended | None |

`endpoint()` is the public mapping other peers will be told to punch: what
the reflector saw, or, when there was none, the address the rendezvous
observed at the punch port. `nat_type()` is the verdict from gathering:
`EndpointIndependent` when two reflectors on distinct IPs agree on the mapping
(a punchable NAT), `AddressDependent` when they differ (symmetric), or
`Unknown` when fewer than two distinct reflectors answered.

## Three things that catch people out

**`Wait()` follows the link, not the session.** The locator's job is to
produce sessions, and it keeps the link open so it can produce more. Losing
the link ends matchmaking, not the game: punched sessions live until
`Disconnect()` (or their own idle timers) close them, and `Connect()` rejoins
with the mesh intact. `Disconnect()` ends everything. Keep the `shared_ptr` to
each session somewhere that outlives the event.

**Somebody has to speak first.** Both peers run identical code, so without a
tiebreak both would wait for the other. `p2p::IsInitiator` derives the answer
from the punch id and the two names, so the two sides always disagree: exactly
one gets `true`. The same holds for `PunchOffer::is_initiator` when you drive
`Agent::Punch` yourself: exactly one side passes `true`, and two `false`s time
out with nothing to say why.

That flag is also the session's `is_initiator`, and there it means the
*connecting* role: the initiator offers a key and adopts whatever the other end
states, so the peer that gets `false` is the accepting side and its `options`
decide encryption and compression. See
[Encryption and Compression](Encryption-and-Compression). Those options are
`AgentConfig::session_options`, reached through `PeerLocatorConfig::agent`
when the locator owns the agent.

**Readiness is part of the punch.** A punched session still owes its own
handshake, and that handshake owns the session's codec and handler until it
lands, so the agent holds every punch's callback until its tick sees the
session ready. `PeerConnectedEvent` therefore always carries a session whose
handshake is done, which is what makes it the place for the codec and handler,
exactly like a server's connected event.

The cost is that readiness shares the punch budget: `Agent::Punch` allows
`PunchOffer::timeout` for the punch and then the same again for the handshake,
so a peer that answers but never settles fails with `Result::Timeout` after
roughly twice the value.

Two more. **A relayed session's `remote_address()` is the relay**, not the
peer; that is the tell, if you want to know which path won. And **`Stop()`,
`Disconnect()` and the destructors join the thread the callbacks run on**, so
calling them from inside a gather or punch callback, or any locator event,
deadlocks. Hand that decision to another thread, the way you would with a
server's connected event.

## The relay

A `p2p::TraversalServer` bundles two halves on one UDP port: a `Relay` for the
fallback path and a `Reflector` for gathering. The relay is what a peer falls
back to when no direct candidate answers: a symmetric NAT on either side, a NAT
that does not preserve ports, or a firewall that drops unsolicited UDP.

It works like this. The traversal server is one UDP port. When a broker pairs
two peers it signs two tokens, one per side, and hands each peer the server's
address and its own token as a Relayed candidate. Each peer sends `RelayBind`
with its token from its punch socket until `RelayBound` comes back naming the
channel; the first valid bind opens the pairing. From then
on every datagram it sends to the relay carries a four-byte header (a marker
byte and the 24-bit channel) and is forwarded, header and all, to the other
peer bound on that channel; the receiving peer routes by the channel and
strips the header before the transport sees the datagram. The ZDT handshake
and the session's key exchange run through it unchanged, so the relay holds
nothing that decrypts and never inspects more than the header and, on a bind
or a probe, the offline header and the token.

Safety comes from the signed token (good for one side of one pairing on one
relay, for a short time), a side staying with the first address that bound it,
forwarding nothing from a source that never bound the channel it names,
freeing pairings that stay half bound for `bind_timeout` or go idle for
`idle_timeout`, and a cap on how many exist. A token or the relay's own
configuration can also limit what a pairing carries; by default nothing does.
Over its limit a pairing behaves like a slow link: a short queue, whose delay
makes ZDT slow down, then loss.
Cost: a forwarded datagram is one `recvfrom` into a stack buffer, a hash
lookup on the channel, a compare against two addresses and one `sendto`,
without an allocation, unless a limit holds it back, which copies it into a
queue; one thread blocks on the one socket. A pairing costs
memory rather than a port or a descriptor, so `max_allocations` is what
bounds the relay, and a relayed session pays four bytes of MTU for the header.

The other half, the **reflector**, answers a `Reflect` with the address the
probe arrived from, which is how `Agent::Gather` learns a socket's public
mapping. A probe is padded to be larger than its answer, so the port cannot be
used to amplify, and a per-source throttle keeps it a low-rate path.

To run one with the shipped rendezvous:

```bash
./build/rendezvous-server/rendezvous-server --relay
```

`--relay` turns it on and `--relay-port` sets the port (default 5002), the
one UDP port your firewall opens. `--relay-host` names the relay's public
host when it is not the one peers reached the rendezvous at; it is resolved
once at start, which fails rather than run with a name that does not resolve.
Embedding it is the same knobs on `RendezvousServerConfig`:
`traversal_enabled`, `traversal` (a `TraversalServerConfig`) and `traversal_host`.

A pairing that gets used costs the relay host the bandwidth of one
connection in both directions. `RelayMetrics` (see
[Metrics](Metrics#traversal-counters)) says how many are live and how much is
flowing. The timers hand a pairing back; a broker with a `TraversalServer` of
its own can do it early with `relay()->Free(pairing.id)`. The tokens could open
it again until they expire.

### On its own

A relay does not have to live inside the broker. Both share a `RelayKeys`, the
broker signs with `RelayKeys::SignPair(relay_id, lifetime, limit_kbps)`, and the
two never talk to each other. That is how a broker of your own uses relays in
several regions; `RendezvousServer` only hands out the one it embeds:

```bash
export ZNET_RELAY_KEYS="1:$(head -c 32 /dev/urandom | base64 -w0)"
./build/traversal-server/traversal-server --id eu-1
```

The broker loads the same string with `RelayKeys::Parse` and signs for the same
id. Keys are written `id:base64,id:base64`, with ids from 0 to 255 and at least
32 bytes each. The first one signs and all of them verify, so a new key goes in
front everywhere, and the old one leaves once its last tokens have expired.
Tokens expire by the clock, so both machines need the right time.

`--port` is 5002 unless set and `--target` the address to listen on.
`--max-pairings` and `--max-kbps` are `max_allocations` and
`max_kbps_per_pairing`. `--reflector-only` relays nothing and needs neither id
nor keys. `--load-file` writes the number of pairings to a file every two
seconds, for whatever tells the broker which relays run. The token's bytes are laid out in
`znet/p2p/relay_token.h`, for brokers that do not use znet.

## Bringing your own broker

A game with a master server of its own does not need `RendezvousServer`; the
pieces stack up the same way:

1. Run a `TraversalServer` in the master and tell peers its public host and
   port, so they gather against it. `address()` is what it is bound to, which
   by default is `0.0.0.0`. Without one, `Agent::Gather` with no
   reflectors still yields the host candidates, and your broker can add a
   Reflexive candidate from the address it observed the peer at, paired with
   the peer's punch port.
2. Carry gatherings on your packets. `p2p::detail::WriteCandidates` and
   `ReadCandidates` (in `znet/p2p/rendezvous.h`) put a candidate list on a
   `Buffer` the way znet's own packets do, capped at `p2p::kMaxCandidates`.
3. When two peers should meet, `relay()->Allocate()` once, then build both
   offers: the other's candidates reflexive first, then host, then the Relayed
   one with the relay's public address and `tokens[0]` for one side, `tokens[1]` for
   the other. Pick a `punch_id` both sides get.
4. Each side calls `Agent::Punch` with its offer and `is_initiator` from
   `p2p::IsInitiator`. The broker may free the pairing with `relay()->Free()`
   when it knows that it is over; otherwise the timers do.

znet's own packets use an unspecified host (`0.0.0.0`) on a reflector or
relayed candidate to mean "the host you reached me at", resolved by the
locator; your own packets can just carry real addresses. The
[broker example](https://github.com/teoncreative/znet/tree/main/examples/broker)
is this list as code: a broker with an embedded relay and a peer that
gathers, registers and punches on the offer it gets back.

## Same-network peers

Gathering reports every local IPv4 address at the punch port as a Host
candidate, loopback last, without link-local ones and container bridges, and the broker passes them all on, minus any that
merely repeats the reflexive one. A multi-homed host cannot know which of its
addresses the peer shares, so it offers all of them; `p2p::kMaxCandidates`
caps a list at 32. The punch races every candidate at once and the first
answer wins, so two peers behind the same NAT connect over the LAN without
relying on hairpinning, and a dead candidate costs a datagram rather than a
share of the budget. The punched session's own handshake is what confirms the
right host answered.

Punching without a broker at all, the candidate list `Agent::Punch` takes is
the peer's addresses however you exchanged them; `Agent::Gather` is the half
of that exchange you produce. The
[p2p-steps example](https://github.com/teoncreative/znet/tree/main/examples/p2p-steps)
runs the three steps by hand between two agents in one process, with a
switch that forces the relay to carry the session.

## Limits

A symmetric NAT assigns a different external port per destination, so the
mapping a reflector reports is not the one the peer must send to, and a direct
punch fails. Gathering from two reflectors on distinct IPs reveals this: their
mappings agreeing is an endpoint-independent NAT, differing is a symmetric one,
reported as `GatherResult::nat_type`. On a symmetric verdict `PeerLocator` drops
`relay_delay`, which you do yourself when you call `Agent::Punch`,
so the relay carries from the outset instead of after a doomed wait, and when
the mapping advances sequentially the predicted next ports are offered as extra
candidates to punch. Without two distinct-IP reflectors the verdict is
`Unknown` and a symmetric peer still waits out `relay_delay` before the relay
takes over.

Without a relay, a punch that fails simply fails, and your application
decides what to do next.

## Meshes: three or more players

`PeerLocator` is the mesh already: it stays on the rendezvous, `AskPeer` may
be called any number of times, and every punch runs on the one socket
`p2p::Agent` owns, because a NAT hands out one public mapping per socket and
every peer must be reached through it. Each success fires its own
`PeerConnectedEvent`. `agent().session_count()` says how many are live, and
`tests/p2p_agent.cc` has a full three-player mesh as a working reference.

## TCP

TCP hole punching is a different thing: a simultaneous open, one connection
per punch, from the very port the addresses were exchanged on. It has neither
gathering nor a relay, and it traverses fewer NATs than UDP does. It lives
apart, under `znet/p2p/tcp/` and namespace `p2p::tcp`:

- `tcp::PunchSync(local, candidates, is_initiator, timeout)` is the punch
  itself, blocking, handing back a self-managed session that drives itself
  on a thread of its own.
- `tcp::PeerLocator` is the one-shot two-player flow over a rendezvous
  running `-c tcp`: connect, ask for one peer, punch from the link's port,
  done. It fires the same events and stops once the punch resolves either
  way, so its `Wait()` returns then.

A rendezvous brokering TCP says so in its welcome, and a `p2p::PeerLocator`
fails there with `Result::InvalidBackend` in the Link phase; the other way
round likewise. Both locators share a class name across two namespaces,
which a `using namespace` on both makes ambiguous; qualify one.

## When it fails

A rendezvous that cannot be reached is what `Connect()` returns, without an
event. Every later failure surfaces as a `PeerLocatorFailedEvent` carrying the
phase, a `Result` reason and the peer name being sought:

- `PeerLocatorPhase::Link` - the link died during its handshake
  (`Result::CannotConnect`), or the rendezvous is the wrong kind: it
  speaks another protocol version (`Result::IncompatibleVersion`) or brokers
  the other transport (`Result::InvalidBackend`), both known from its
  welcome and refused before anything is gathered or asked. A link that dies
  later fires `PeerLocatorCloseEvent` alone.
- `PeerLocatorPhase::Gather` - the agent was stopped under the gathering
  (`Result::AlreadyStopped`). A reflector that never answers is not a
  failure: the gathering goes out with the host candidates, and the
  rendezvous fills in its own observation.
- `PeerLocatorPhase::Exchange` - the rendezvous answered
  `Result::PeerNotFound` for the name asked. The link stays up, so `AskPeer`
  can simply be called again.
- `PeerLocatorPhase::Punch` - the hole punch itself failed. `Result::Timeout`
  is the usual reason, and covers a session that punched through but never
  finished its handshake. `Result::IncompatibleVersion` is a ZDT protocol
  mismatch, `Result::InvalidBackend` an offer for the wrong transport,
  `Result::AlreadyStopped` an agent stopped underneath, and
  `Result::CannotConnect` a session that died before it went ready. A TCP
  punch that met nothing but refusals also reports `Result::CannotConnect`.

A failed punch costs one peer and leaves the rest of the mesh alone. On
`tcp::PeerLocator`, Link and Punch failures are followed by
`PeerLocatorCloseEvent`, the terminal "no session is coming" signal. The
[p2p example](https://github.com/teoncreative/znet/tree/main/examples/p2p)
handles all of them.

## Running a rendezvous server

The repo ships one:

```bash
cmake --build build --target rendezvous-server
./build/rendezvous-server/rendezvous-server
```

`-p` sets the port (default 5001), `-t` the bind address (default `0.0.0.0`),
`-c tcp|zdt` the punch transport, and the `--relay` flags above add a relay.

It needs a public address both peers can reach. Without a relay it only
brokers introductions and no traffic flows through it once the punch
succeeds; with one, the relayed connections do.

The brokering logic itself is `znet::p2p::RendezvousServer`
(`znet/p2p/rendezvous_server.h`), so it can also run inside a larger process:
construct it with a `RendezvousServerConfig`, call `Start()`, and read
`bind_address()` back
if you bound port 0. The shipped binary is a thin wrapper over it.

A public broker is a spam target, so it defends itself on two levels.
`RendezvousServerConfig::options` is a full `ServerOptions`, meaning the listener-level
protections apply: allow/deny lists, the per-source connection throttle and
`max_connections`, which the listener enforces. On top of that,
`max_requests_per_window` (default 30, over `request_window`,
default 10 s) bounds the requests one connected client may make; a gathering
and a connect-peer both count, and a client over the limit is dropped, with
the connection throttle pricing the reconnect. Zero disables the limit.
Peers are named the moment they connect, so there is nothing to repeat for a
fresh name; a Relayed candidate a client claims for itself is dropped, since
only the server hands those out; and a client is never paired with itself. The
welcome carries
`kRendezvousProtocolVersion`, so a client from another generation of the
protocol fails at once instead of waiting for a name that never comes.

## Status

The module is younger than the rest of the library and marked experimental.
The flow runs end to end in `tests/locator.cc` over both transports, the
mesh in `tests/p2p_agent.cc`, gathering in `tests/gather.cc`, and the relay,
alone and under a punch that cannot go direct, in `tests/traversal.cc`.

What moved:

- 4.3.0 renamed `p2p::Host` to `p2p::Agent`, and `p2p::RelayServer` to
  `p2p::TraversalServer` with a `Relay` and a `Reflector` inside.
- After 4.3.0, a relay checks signed tokens instead of remembering random ones,
  so it can run away from the broker. `Relay::Allocate` fills a `RelayPairing`
  with one token per side, `Relay::Free` takes the pairing's id, and
  `Candidate::relay_token` is a `RelayToken`. The rendezvous protocol is
  version 3.
