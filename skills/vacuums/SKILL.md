---
name: vacuums
description: Use this guide when the customer wants a robot vacuum to start, stop, return to the dock or clean particular rooms.
metadata:
  title: Control vacuums and cleaning rooms
  page-description: "Start, stop and dock a robot vacuum, pick rooms to clean, and read its position, state and cleaning modes through Port OS."
  guide-id: vacuums
  capabilities: robotic-vacuum-cleaner cleaning-mode
  content-authorship: HUMAN_MIXED_WITH_AI
  author: Port OS Team
  last-modified: 2026, december, 20
---

# Control vacuums and cleaning rooms

Find the robot endpoint and inspect its robotic-vacuum-cleaner and related declarations in [the directory](https://portoperatingsystem.com/docs/for-ai/capability-interfaces.md). Provider support varies; names do not establish room cleaning, schedules or modes.

Use supported start/stop/mode schemas and discovered IDs. Room/zone cleaning targets the robot endpoint; groups are not automatically robot rooms. Clarify ambiguous mappings and check constraints. Send ordinary commands once with `waitForResult: false`, acknowledge accepted/pending and stop; no automatic polling, status read or card. Fresh-read for state questions, requested verification or uncertain-outcome diagnosis. Show `endpoint_show` when requested. To send a robot to a spot, use `go-to-point` with a point in metres (x right, y up) and the `relativeToGroupRouteId` of its map; it returns once the robot is travelling, and arrival shows as the state leaving `GOING_TO_POINT`. A robot under remote control refuses it, so end that session first. Acceptance does not establish completed cleaning. When multiple rooms are supported, send them in one clean-room request in cleaning order. Robot status does not list target rooms: name the rooms sent rather than claiming to read them back.

## Read position, state and modes

- [ ] `set-cleaning-mode` takes a `mode` (VACUUM, MOP or VACUUM_AND_MOP; CUSTOM is reported but not accepted) and optional `suctionLevel` and `waterFlow`. Omitted levels keep their current non-off value; values outside the route's supported lists are rejected with 422 before dispatch.
- [ ] `operational-state` can be absent while the robot is under remote control; read `remote-control/session` then. With state ERROR, show `errorReason` to the customer: the robot usually needs a person to clear the cause before it can dock or clean. `providerErrorCode` is the vendor's code and can appear without a reason.
- [ ] `spatial/pose` is the robot's live position: `point` coordinates are [x, y] in metres in the frame named by `relativeToGroupRouteId`. A room's `spatial/geometry` with the same `relativeToGroupRouteId` shares that frame, so the two overlay with no conversion; poses and geometries with different values must not be compared. A docked robot sits at its charger and reports no `heading`; a robot whose location is unknown reports no pose. Geometry is cached from the last map read (`observedAt` says when): polygons are separate parts and later rings are holes (furniture, obstacles, unmapped floor).

## Show the map or pick rooms

- [ ] Show the robot's room picker with `endpoint_show`, `primary: house-map`. Never draw maps or floor plans from group geometry or query groups individually to build one.

## Select rooms on the website

- [ ] Select a map room to highlight it; select again to deselect, or use Clear for all selections. Selection sends no command.
- [ ] Select multiple rooms only with `supportsMultiRoomCleaning: true` in robotic-vacuum-cleaner configuration; otherwise select one. Only groups the robot can clean are selectable.
- [ ] Clean selected sends one `clean-room` to the robot with the selected `groupIds`. Read fresh state afterward.

## Start and end remote movement

- [ ] Drive with `start-session`, `move`, `stop-session` and `end-session` only. Several endpoints can look like the same vacuum (an Alexa or Dreame entry next to the native one); only a robot whose routes declare `remote-control` can be driven, so find it with the query `{"interfaces": {"has": "port1/systems/zero/capability-interfaces/remote-control"}}` and never drive another. Flow: `start-session` with `waitForResult: true` (it returns once the robot reports remote control and has stopped moving off its dock, up to 30 s, and fails with PROVIDER_TIMEOUT `remote_control_not_started` if it never does), read `spatial/pose` with forceDeviceAttributeQuery (a docked robot drives itself off its dock and ends facing away from it, so turning 180 degrees faces the dock again), `move` with `waitForResult: true` (SUCCEEDED means the robot accepted the move, in well under a second; it drives on for the move's duration and the result carries no message; never send with false, you would get QUEUED), read `spatial/pose` again once the move's duration has passed, take a `snapshot/get-snapshot` with `responseFormat: BASE64` to verify, then `end-session` (SUCCEEDED means the robot accepts normal commands again; it stays where it stopped, so send `robotic-vacuum-cleaner/return-to-dock` afterwards to send it home). Live video is optional. `start-session` drives a docked robot off its dock. After that a `move` works whether or not the session has lapsed: the robot drops remote control after about 30 s without a move, and the next `move` re-enters it first (a few seconds longer). Only a robot back on its dock fails with `remote_control_not_active`; send `start-session` again.
- [ ] Send each `move` with the exact fields. `velocity` is m/s (-0.3 to 0.3, positive forward; use 0.2 or less), `omega` is rad/s (-0.8 to 0.8, positive turns left) and `duration` is ms, a multiple of `durationIncrement` (1000 for the Roborock) between `minDuration` and `maxDuration` (1000 to 5000); other values are rejected. Examples: 90 degrees left is `omega` 0.785 for 2000 ms, 180 degrees is `omega` 0.785 for 4000 ms, about 1 m forward is `velocity` 0.2 for 5000 ms; check by comparing `spatial/pose` before and after. Pose `heading` is degrees: 0 faces the map's positive x axis, 90 faces positive y, positive `omega` raises it, and the robot's front and camera face the heading. The pose's `containedInRoomGroupId` is the `group_query` id of the room the robot is in; the charger is in the Laundry. The route's interface configuration reports the bounds as `minVelocity`, `maxVelocity`, `minOmega`, `maxOmega`, `minDuration`, `maxDuration` and `durationIncrement`; out-of-range moves are rejected.
- [ ] Read `remote-control/session` via forceDeviceAttributeQuery to know whether the robot is under remote control: ACTIVE means it accepts `move` now; INACTIVE after a pause is normal (the next `move` re-enters remote control), and only a robot on its dock needs `start-session`. While it is ACTIVE the robot reports no `robotic-vacuum-cleaner/operational-state`, so a missing operational state during a session is expected and never means cleaning; an INACTIVE robot reports its usual state.
- [ ] Increase `seqNum` from 1 per session on every move; a repeated number is ignored. A SUCCEEDED `move` means only that the robot accepted it: wait out its duration (and about half a second for the robot to stop) before the next move or a pose read, because a move sent while one is running takes over from it. Read `spatial/pose` with forceDeviceAttributeQuery to see where it ended up (`containedInRoomGroupId` is the id `group_query` returns for the room the robot is in, and is omitted when there is none). The robot may stop early or ignore a move near an obstacle, a wall or its dock (or right after a camera request) and still accept it; when the pose did not change, resend or change direction. A turn of more than 180 degrees reads as the shorter way round in the heading, so count it from the omega you sent. A session ends on its own after about 30 seconds without a move and the robot stays where it is; you do not need to restart it, because the next `move` re-enters remote control first. `seqNum` keeps increasing by one per move across that.
- [ ] `stop-session` halts motion and keeps remote control; `end-session` leaves remote control. End the session after success, failure or cancellation, before docking.
- [ ] One-way controls use dispatch acceptance: REST `FIRE_FORGET`, MCP without `waitForResult`. Dispatch errors still surface, and a QUEUED FIRE_FORGET request can later turn FAILED (for example an auth error). Remote-control start-session and move are the exception: send them with REST `responseType` SYNC or MCP `waitForResult` true. Never await a nonexistent reply or automatically retry uncertain physical movement.

- [ ] Send one `move` at a time and wait for each result: REST `responseType: "SYNC"`, MCP `waitForResult: true`. A `move` sent while another is still driving takes over from it; a `start-session` that overlaps a move (or a move that overlaps a running `start-session`) fails at once with `remote_control_move_in_progress`. Never send moves fire-and-forget.
