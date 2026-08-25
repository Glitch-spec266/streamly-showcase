# Architecture

Two halves that must not depend on each other being healthy: a **site agent** that runs on a
laptop in the building, and a **control plane** in Cloudflare.

The split exists because of one requirement: **if the internet control plane is down, the
Sunday service still streams.** The agent holds its own copy of the schedule and runs from it.
The cloud is where a schedule is *edited*, not where it *lives*.

## Site agent (the laptop in the building)

| Concern | What it does |
|---|---|
| scheduler | The loop. Decides what should be on air right now and acts on it |
| streamer | FFmpeg process lifecycle, simulcast fan-out, the test sink |
| PTZ control | ONVIF preset recall; pans between saved positions during a service |
| scene/overlay render | Composes slides, overlays and the holding card |
| sync | Pulls schedule changes down; works fine when it can't |
| local control UI | Served from the laptop, so it works with no internet at all |

Node with ESM, no framework. The only hard runtime dependency on the streaming path is FFmpeg.

## Control plane (Cloudflare)

Workers for the API, Neon serverless Postgres for storage, Pages for the operator dashboard,
and Clerk for auth.

- **Multi-tenant with row-level security on 16 tables.** Isolation is enforced at the data
  layer, not in handlers, and verified by a live suite: one org's credentials cannot read
  another's rows even if a handler forgets a `WHERE`.
- **Device pairing** — a laptop enrols itself and receives a scoped credential. On Windows the
  stored secret is wrapped with DPAPI.
- **Per-tenant OAuth** — an organisation that wants per-program titles and privacy connects its
  own channel using its own Google Cloud project. Nothing is shared between tenants.

## Three destinations, two different promises

This distinction shapes more of the system than anything else:

**YouTube API destination** — we create and own the broadcast object. Per-program titles and
privacy are possible. Test mode can genuinely mark a broadcast unlisted. Cost: OAuth, a Google
Cloud project, and credentials that expire.

**YouTube stream-key destination** — paste a key from YouTube Studio and you're done. No OAuth, no
Cloud project, nothing that expires after seven days. Cost: no broadcast object, so no
per-program titles, no privacy control, and **test mode cannot mean "unlisted"**.

**Custom RTMP destination** — paste a complete RTMP URL for another provider. Like a YouTube
stream key, it has no broadcast object for Streamly to make private or unlisted.

Rather than paper over the difference with a lowest-common-denominator abstraction, the
capability difference is explicit and the safety behaviour changes with it. On a stream key,
test mode redirects the whole service to a size-capped local file, and the tests assert that no
configured network address appears anywhere in the FFmpeg arguments.

An abstraction that hid this would have produced a UI saying "test mode" while a rehearsal went
out live. Some differences should not be abstracted.

## Failure design

The agent assumes it is alone. Each of these is a suite, not an intention:

| Failure | Behaviour |
|---|---|
| Camera offline mid-stream | Holding slide; **broadcast stays up**; auto-returns to video |
| Camera never returns | Service still starts and ends on schedule |
| WhatsApp session expired | Logged, stepped over; broadcast unaffected |
| One simulcast destination fails | That destination drops; primary continues |
| Control plane unreachable | Runs from the local schedule |
| Unhandled promise rejection | Logged, process survives |

The general rule: **a convenience feature must never be able to take down the core service.**
Most of the test count is spent proving that, because it's the property that breaks silently.

## Testing strategy

377 offline checks across 11 suites. The camera, FFmpeg, YouTube and WhatsApp are all faked, so
the interesting paths — dropout, expired token, dead session, partial simulcast failure — run
in CI without hardware.

Live suites cover tenant isolation, agent polling, the dashboard and pairing against real
deployed infrastructure. The OAuth/crypto boundary has its own offline cross-runtime fixture.

Two testing lessons the project actually paid for:

1. **Assert absences, not presences**, when the safety property is that something must not
   happen. "The sink exists" is true of a tee that also carries the live key.
2. **Self-consistency proves nothing across a boundary.** A crypto format that round-tripped
   against itself in both runtimes was mutually incompatible between them, and passed every
   test, because no suite crossed the boundary.

## What I'd build next

- **Second tenant.** Isolation is tested; onboarding is not yet proven by a real second org.
- **Retire the local schedule/cloud dual source of truth** — it's correct today because sync is
  one-directional, and it will stop being correct the moment it isn't.
- **Observability.** Failures are handled; they are not yet *visible* to anyone who isn't
  reading a log file on the laptop.
