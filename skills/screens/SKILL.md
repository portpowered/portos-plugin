---
name: screens
description: Show things on a TV screen (a cooking timer, product cards with prices, a shopping list, a two-column summary), update them live, read back what is on screen, and close them. Use when asked to show, display, put up or pin information on the TV.
metadata:
  title: Show things on your TV
  page-description: "Show a cooking timer, product cards, a shopping list or other information on your TV, update it live, read it back and close it."
  guide-id: screens
  capabilities: generative-ui
  content-authorship: HUMAN_MIXED_WITH_AI
  author: Port OS Team
  last-modified: 2026, december, 5
---

# Show things on your TV

A TV whose route declares the `generative-ui` interface can show one surface: a screen of text, images, rows, columns, cards and timers that you describe in A2UI v1.0. A route declares `generative-ui` and its `display` at route discovery, from what the TV registered. A TV that does not declare it has an old app or has not registered, or registered after the route was last discovered (rediscover the route to pick it up); say so, and offer the media skill's snapshot and slideshow instead. Inspect the route in [the capability directory](https://portoperatingsystem.com/docs/for-ai/capability-interfaces.md); use MCP `control` or [REST dispatch](https://portoperatingsystem.com/docs/for-ai/guides/quickstart.md).

Nothing on the surface can be clicked. It is for reading from a sofa.

An Echo Show running the Port OS echo bridge declares `generative-ui` too, in the route it declares when it pairs. Its screen is smaller (read `display`), its `viewingDistance` is `ARM_LENGTH`, and it renders only the catalogs and components `get-components` lists. It does not wake: when it is not connected a message fails at once as unreachable. Every Echo surface call answers with the surface it now shows. An Echo may also declare `facial-expression`: `show-expression` `{"expression":"HAPPY","durationMs":3000}` shows one of its `supportedExpressions` for 500 to 8000 ms (4000 when omitted), then the face returns to its normal state; `NEUTRAL` ends one early.

## Before the first surface

1. Send `generative-ui/get-components` `{}` with `waitForResult:true` (REST `responseType:"SYNC"`). It answers from what the TV registered, even while the TV sleeps. Use only the components it lists, with the properties in each schema.
2. Read `display`: `widthDp` x `heightDp` is the layout size (960 x 540 on a 1080p TV), `safeAreaInsetDp` is the margin kept clear, and `viewingDistance` is `TEN_FOOT`. Design for that size: few elements, short lines, headings `#` or `##` for what must be read first, `caption` only for detail. Three or four items beat twelve. Overflow is clipped; nothing scrolls.
3. Pick the catalog: `https://a2ui.org/specification/v1_0/catalogs/basic/catalog.json`, or `https://portoperatingsystem.com/a2ui/catalogs/tv/v1/catalog.json` when you use `Timer`.

## Show, update, read, close

- `show-surface` `{"surfaceId":"...","a2ui":[ ... ]}`: the first A2UI message is `createSurface` with `surfaceId`, `catalogId` and a flat `components` list that includes one component with `id` `root`. Containers name children by id (`children`, or `child` for one). Every message carries `"version":"1.0"` and the same `surfaceId`. It replaces whatever surface is on screen and brings the Port OS app forward.
- `update-surface` same shape without `createSurface`: `updateComponents` replaces components by `id`; `updateDataModel` sets a value. Send small changes, one call each, and wait for each call to return before the next so they apply in order.
- `get-surface` `{}` (or `{"surfaceId":"..."}`) with `waitForResult:true` returns the components, `sequence`, `visible`, `display` and the TV's IANA `timeZone`. Use it to confirm the last update is on screen; acceptance alone does not say so. `visible:false` means someone left the app; `show-surface` brings it back.
- `close-surface` `{"surfaceId":"..."}` returns the TV to its home screen.

Images are HTTPS URLs the TV fetches; never inline bytes. One call carries at most 512 KiB of A2UI, and the TV may declare less in `maxPayloadBytes`.

Errors: MESSAGE_UNSUPPORTED names a catalog or component the route does not list, and BAD_REQUEST a property the device does not render; nothing was sent, so fix it and retry. A conflict on `update-surface` means that surface is not the one on screen; send `show-surface`. PAYLOAD_TOO_LARGE has two causes, told apart by the provider code. A single call over `maxPayloadBytes` has no provider code and its message gives the byte counts: split it or use smaller content. `ANDROID_TV_SURFACE_LOG_FULL` on an update means the surface's update log is full: send a fresh `show-surface` with the current state. SERVICE_UNAVAILABLE or PROVIDER_UNAVAILABLE means the screen service did not answer: tell the person, do not repeat. PROVIDER_TIMEOUT on `get-surface` means the TV did not answer in time (it may be off); say so rather than guessing. If the TV is asleep, the first message wakes it and it applies in order when it connects.

## Rules to know

- A device shows one surface at a time; `show-surface` replaces it and starts its sequence at 1. There is no ordering across surfaces or with other interfaces such as `play-media`.
- Each accepted `show-surface`, `update-surface` or `close-surface` takes the next sequence and the device applies them in that order, across reconnects. Concurrent calls may apply in either order, so wait for each call to return. An update to a surface the device no longer holds is dropped.
- Accepted means only that the gateway took the message; it may not be on screen yet. `get-surface` returns the last applied `sequence`; after `close-surface` it reports no surface.
- Remove a surface with `close-surface`; never send an A2UI `deleteSurface`. To remove one component, replace its parent without it. `updateDataModel` sets a value at a JSON Pointer path; a null value deletes it. Send small updates (the target is under 300 ms to the frame); a `Timer` ticks on the TV, so never update it each second.
- When the surface log passes 1 MiB the update is refused; send a fresh `show-surface`.
- Not supported: `Button`, `TextField`, `CheckBox`, `Slider`, `DateTimeInput`, `MultipleChoice`, `Tabs`, `Modal`, `Video`, `AudioPlayer`, A2UI function calls and template child lists. They are refused with BAD_REQUEST.
- If the TV is not connected, Port OS wakes it and the surface appears when it connects; the queued message expires after 60 seconds if it never does.

## Worked examples

The pasta timer uses the TV catalog because it needs `Timer`; the product cards and the shopping list use the basic catalog. Components are a flat list; ids are yours to choose.

**Cooking timer.**

```json
{"surfaceId":"pasta","a2ui":[{"version":"1.0","createSurface":{"surfaceId":"pasta","catalogId":"https://portoperatingsystem.com/a2ui/catalogs/tv/v1/catalog.json","components":[
 {"id":"root","component":"Column","align":"center","justify":"center","children":["title","timer"]},
 {"id":"title","component":"Text","text":"# Pasta"},
 {"id":"timer","component":"Timer","mode":"COUNTDOWN","label":"Boil","endsAt":"2026-11-08T19:42:00Z","doneText":"Drain it"}]}}]}
```

Compute `endsAt` from the current time plus the minutes asked; the TV ticks it, so no updates are needed. To add a second timer, `updateComponents` with the new `Timer` and a `root` that lists it.

**Alarm at a set time.** For "remind me at 7 pm", read `timeZone` from `get-surface`, take 7 pm today in that zone (tomorrow if it has passed) and send it as a UTC `endsAt`. Add `"showEndTime":true` so the timer also shows "Ends 7:00 PM"; leave it off for a plain "10 minutes" timer, where it is noise. `endsAt` is an absolute time, so when you rebuild the screen (`show-surface` with new content), copy each running timer's `endsAt` from `get-surface` rather than recomputing it, and the countdown carries on where it was.

**Product cards with images and prices.** One `Card` per product in a `Row`; keep to three cards.

```json
{"surfaceId":"picks","a2ui":[{"version":"1.0","createSurface":{"surfaceId":"picks","catalogId":"https://a2ui.org/specification/v1_0/catalogs/basic/catalog.json","components":[
 {"id":"root","component":"Column","children":["head","cards"]},
 {"id":"head","component":"Text","text":"## Kettles under $60"},
 {"id":"cards","component":"Row","children":["a","b","c"]},
 {"id":"a","component":"Card","weight":1,"child":"a-body"},
 {"id":"a-body","component":"Column","align":"center","children":["a-img","a-name","a-price"]},
 {"id":"a-img","component":"Image","url":"https://example.com/kettle-a.jpg","variant":"mediumFeature","fit":"cover","description":"Kettle A"},
 {"id":"a-name","component":"Text","text":"### Kettle A"},
 {"id":"a-price","component":"Text","text":"$49","variant":"caption"}]}}]}
```

Repeat the `b` and `c` cards the same way; each id is unique.

**Shopping list.** A `List` of short `Text` lines. To tick an item off, `updateComponents` the one line with new text (for example a leading "Done:"); do not resend the list.

```json
{"surfaceId":"shopping","a2ui":[{"version":"1.0","createSurface":{"surfaceId":"shopping","catalogId":"https://a2ui.org/specification/v1_0/catalogs/basic/catalog.json","components":[
 {"id":"root","component":"Column","children":["head","list"]},
 {"id":"head","component":"Text","text":"## Shopping"},
 {"id":"list","component":"List","children":["i1","i2","i3"]},
 {"id":"i1","component":"Text","text":"Milk"},
 {"id":"i2","component":"Text","text":"Eggs"},
 {"id":"i3","component":"Text","text":"Coffee"}]}}]}
```

**Left and right columns.** A `Row` whose children carry `weight`, so each takes half; a `Divider` between them with `axis` `vertical` is optional.

```json
{"id":"root","component":"Row","children":["left","right"]},
{"id":"left","component":"Column","weight":1,"children":["l-head","l-body"]},
{"id":"right","component":"Column","weight":1,"children":["r-head","r-body"]}
```

Put these in a `createSurface.components` list like the others; fill each side with `Text` and `Image` components.

## Switching with video

To play a live camera full screen on a TV that declares `rtc-viewer`, follow the cameras skill's "Show a live camera on a TV".

A program with its own WebRTC stack, such as an agent running on a computer, may also send `rtc-viewer/view-session-with-offer` with its own full SDP offer and no `sessionLease`. The TV plays what the offer sends until `maxDuration`, `stop-viewing` or Back. When the route's `rtc-viewer` audio stream is `SENDRECV`, the TV has a microphone: an offer whose audio is `sendrecv` gets it back, echo-cancelled. A TV whose audio stream is `RECVONLY` only listens. An MCP tool client has no WebRTC stack, so it can only pass a camera's offer along.

When the route's `rtc-viewer` `offerModes` lists `ENDPOINT_OFFER`, the TV can make the offer instead: `view-session-for-answer` returns its full offer (with any `dataChannels` you asked for), and `complete-viewing-with-answer` takes your full answer, every ICE candidate inline, before `answerDeadline`. `send-viewing-data` then sends text on one of those channels. Use it when the far end only answers, such as a hosted avatar engine.

`play-media`, `launch-application` and the rest of the media skill open other apps over the surface. The surface stays held, `visible:false`, until you `show-surface` again or `close-surface`. Close a surface when the person is done with it.
