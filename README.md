# Streamly — case study

**Unattended live streaming for places that can't staff a camera operator.**

A temple, church or gurdwara sets a schedule once. Streamly starts the broadcast on time,
pans the camera between saved positions during the service, covers a camera dropout without
dropping the stream, stops on time, and posts the link to WhatsApp. Nobody has to be in the
building.

**In production at ISKCON St. Louis, streaming weekly services since May 2026.**

<p align="center">
  <img src="screenshots/operator-ui.png" width="720" alt="Streamly operator UI">
</p>

*The operator UI, served from the laptop itself so it works with no internet at all. Test mode,
audio source, the six camera presets it pans between, and audio sync — the whole surface a
volunteer needs. Captured with the backend stopped, hence the "Not running" state.*

> **Portfolio showcase — selected materials only.** Streamly is privately owned, proprietary
> software. Its complete source code and Git commit history are intentionally kept private
> because Git commits contain the underlying source snapshots. This repository shows only a
> curated case study, screenshot, architecture notes, and limited illustrative excerpts; it is
> not the application and does not build. A controlled demo may be arranged on request.
>
> This repository is **not open source**. No permission is granted to copy, reuse, modify, or
> distribute its contents. See [LICENSE](LICENSE).

---

## The problem, as we actually hit it

The temple owned a hardware encoder box. Starting a stream meant someone physically walking
over to it and clicking a web UI. Services got missed whenever nobody could drive in — which,
for a volunteer-run organisation, is often.

The first version automated the clicking with a headless browser driving that box's UI. It
worked and it was terrible: a UI-scraping automation breaks whenever the vendor ships a
firmware update, and it fails at 7am on a Sunday.

The current version deletes the box. The laptop encodes directly with FFmpeg — cheaper, lower
latency, and no vendor web UI in the failure path.

## What makes it hard

It isn't the streaming. It's that **nobody is watching it stream.**

With an operator, a failure is an inconvenience — they see it and fix it. With no operator,
every failure has to be *handled*, not reported. That single constraint drove the whole design:

- **Camera drops offline mid-service** → a holding slide goes up and the broadcast *stays
  live*, returning to video automatically when the camera comes back. A stream that ends
  cannot be restarted by someone who isn't there.
- **WhatsApp login goes stale** → logged and stepped over. An expired convenience integration
  must never take down the actual broadcast.
- **One simulcast destination fails** → that destination alone drops; the primary continues.
- **Camera never comes back** → the service still starts and ends on schedule, with the slide.

Each of those is a test suite, not an aspiration.

## The decision I'd most want to talk about

Test mode is defined by what it must *not* do, and the tests are written accordingly.

There are three destination modes. On the **YouTube API destination**, we own the broadcast
object, so test mode can mark it unlisted — a promise we can keep. On a **YouTube stream key**,
there is no broadcast object; YouTube auto-creates the stream at the channel's default
visibility and nothing in the product can change it. The third mode accepts a full RTMP URL for
another streaming service and has the same test-mode constraint as a stream key.

Calling that "unlisted" would have been a false assurance at the exact moment someone is
relying on it. So on a stream key, test mode redirects the entire service to a local file.

The tests assert the **absence** of every configured address in the FFmpeg arguments:

```js
// CANNOT GO LIVE, and this file has a stronger reason than most: the whole point of the
// code under test is that it produces an output specification containing no network
// address at all. Every check below asserts the ABSENCE of the configured destinations
// rather than the presence of the sink, because "the sink is there" is true of a tee that
// also still carries a stream key, and that would be the bug.
```

Testing that the test sink exists would pass on a tee that carries *both* the local file and
the live stream key. The dangerous bug isn't a broken rehearsal — it's a rehearsal that
quietly goes out on a congregation's public channel.

## A bug worth reading about

The Worker wrote per-organisation data keys in a three-part ciphertext format that the shared
crypto module couldn't parse.

It round-tripped **perfectly against itself**, so every test passed. Two runtimes, each
internally consistent, mutually incompatible — and no test crossed the boundary between them
because each suite only ever exercised one side.

The fix was a test that runs both runtimes against the same fixture. The lesson generalises:
when two implementations must agree on a format, self-consistency proves nothing, and a test
suite organised by module will never notice.

## Architecture

```
Temple laptop                          Cloudflare
┌──────────────────────────┐          ┌────────────────────────┐
│ scheduler                │          │  Workers API           │
│  ├─ FFmpeg encode        │◄────────►│   multi-tenant, RLS    │
│  ├─ PTZ presets (ONVIF)  │  pairing │   per-org OAuth        │
│  ├─ holding-slide failover│  + sync │   device pairing       │
│  └─ scene/overlay render │          │  Pages dashboard       │
└───────────┬──────────────┘          └────────────────────────┘
            │ RTMP
            ▼
       YouTube Live
```

More in [ARCHITECTURE.md](ARCHITECTURE.md).

## Testing

**377 checks across 11 suites**, no network or hardware required — verified passing on
Node v26.7.0, 2026-08-25. The suites fake the camera, FFmpeg, YouTube and WhatsApp so the
failure paths that matter are exercised without a camera in the room.

A further set of live suites runs against deployed infrastructure, including a tenant-isolation
suite that verifies one organisation's credentials cannot read another's rows.

## Stack

Node (ESM, no framework) on the temple side. FFmpeg for encoding, ONVIF for camera control.
Cloudflare Workers and Pages for the control plane. Neon serverless Postgres for storage —
chosen over an edge KV/SQLite store specifically because the isolation model depends on
Postgres row-level security. Clerk for auth.

Zero runtime dependencies on the streaming path beyond FFmpeg itself — a dependency that fails
at 7am on a Sunday is a service nobody watches.

## Status

Production at one site. The control plane is built for many organisations and tested for
isolation between them, but has not yet onboarded a second.
