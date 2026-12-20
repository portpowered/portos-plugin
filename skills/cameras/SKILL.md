---
name: cameras
description: Use this guide when the customer wants a camera snapshot, a recording, a live stream, or the live camera shown on a TV.
metadata:
  title: Read camera captures and streams
  page-description: "Get a camera snapshot or live stream through Port OS, and show a live camera on your TV. Includes Ring camera movement steps."
  guide-id: cameras
  capabilities: camera snapshot recordings rtsp-session rtc-session rtc-viewer
  content-authorship: HUMAN_MIXED_WITH_AI
  author: Port OS Team
  last-modified: 2026, december, 5
---

# Read camera captures and streams

Camera access requires operation scope and authorization for the selected camera/action. Light-control permission grants no imagery access. Inspect declared camera/snapshot schemas in [the directory](https://portoperatingsystem.com/docs/for-ai/capability-interfaces.md).

Select the permitted view; clarify ambiguity. Inspect captured pixels and timeOfSample. Verify movement with a new snapshot.

For current imagery, send get-snapshot with responseFormat BASE64 (inline) or URL (short-lived link). If hosting is unavailable, use BASE64. Over MCP the BASE64 image arrives as a separate image content block in the tool result, outside the structured body; a URL link cannot be viewed by an agent without a browser. Check timeOfSample and URL expiresAt; a new link can contain an old capture. Verify retrieval before claiming to have viewed it. Recapture expired/stale images or explain the limitation. Streams use their declared lifecycle/transport.

Ring `camera/step-ptz` requires the caller's active RTC `sessionId` and a `direction` from `supportedPtzStepDirections`: LEFT/RIGHT/UP/DOWN. It moves one bounded step. Inspect uncertain movement before retrying. Absolute positions and zoom are unsupported. `move-ptz` (with `direction`, optional `speed` and `seconds`) turns continuously until `stop-ptz`, the end of the range, or `seconds`; `step-ptz` also takes optional `degrees`. Each answers with `ptz-position`, estimated from the steps sent and the time and speed turned in that session.

That session exists only after `rtc-session/initiate-session-with-offer` carries a WebRTC SDP offer containing every ICE candidate, which needs a WebRTC stack. An MCP tool client has none, and the website live viewer needs an interactive sign-in it cannot complete. Without a session, step-ptz returns PRECONDITION_REQUIRED (428). Then stop: tell the customer plainly that moving this camera needs the Port OS website live viewer, and do not chase a sign-in page or retry. `supportsPTZ` and `supportedPtzStepDirections` describe the camera hardware only; they do not mean this client can move it.

## Show a live camera on a TV

A camera route whose `rtc-session` lists `ENDPOINT_OFFER` in `offerModes` (Ring) can play on a TV route that declares `rtc-viewer`. You pass SDP text between the two; you never handle media. Make three calls, each with `waitForResult:true` (REST `responseType:"SYNC"`), in this order:

1. Camera route, `rtc-session/initiate-session-for-answer` `{"sessionId":"tv-<short id>","sessionDomain":"tv","sessionMode":"SHARED","sessionDuration":3600}`. The reply `offer-generated-for-session` carries `offer`, `sessionLease.messageRequest` and `answerDeadline`. The offer is valid for 60 s, so make the next two calls at once.
2. TV route, `rtc-viewer/view-session-with-offer` `{"viewId":"<same short id>","offer":<offer, unchanged>,"sessionLease":<sessionLease, unchanged>,"title":"Front door"}`. A sleeping TV is woken first, so this may take up to 15 s. The reply `viewing-answer-generated` carries `answer`.
3. Camera route, `rtc-session/complete-session-with-answer` `{"sessionId":"<same id as step 1>","answer":<answer, unchanged>}`. The reply `session-answer-accepted` means the TV is connecting.

Read the TV's `rtc-viewer` `viewing-state` to confirm `PLAYING`. The view plays until `maxDuration` (default 3600 s), the camera session ends, someone leaves the viewer on the TV, or you send `rtc-viewer/stop-viewing` `{"viewId":"..."}` to the TV route. Each view takes one of the 4 viewer slots of the camera's shared session.

Errors on step 2: `VIEWER_UNREACHABLE` (endpoint unreachable) means the TV is off or the app is not installed; tell the person. `OFFER_REJECTED` or `INVALID_LEASE` means the offer or lease was altered or expired; start again at step 1. `ANSWER_TIMEOUT` (provider timeout) may be retried once from step 1. A view that never answers leaves the camera's offered slot to close itself after `answerDeadline`.

Read [authorization rules](https://portoperatingsystem.com/docs/for-ai/guides/authorization-rules.md) and [async outcomes](https://portoperatingsystem.com/docs/for-ai/guides/using-the-api.md).
