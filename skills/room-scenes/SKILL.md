---
name: room-scenes
description: Save and recall a native provider room lighting scene, verify member states, and handle uncertain scene creation.
metadata:
  title: Save and recall room scenes
  page-description: "Save and recall a room lighting scene from your provider, check that each light matches, and handle a scene that may not have saved. Covers Philips Hue rooms."
  guide-id: room-scenes
  capabilities: scene
  content-authorship: HUMAN_MIXED_WITH_AI
  author: Port OS Team
  last-modified: 2026, december, 12
---

# Save and recall room scenes

## Save and recall a room scene

Use `group_query` to select the logical room, inspect its declared scene messages, and request fresh `expand: ["scene"]` observations. Recall a scene through `control` with its declared `scene/activate` message, `{"sceneId":"<ID from available-scenes>"}` and group ID. Port OS selects a native provider for the complete group; resolve ambiguity first. A request that names only a scene does not name a group: read `available-scenes` on every group that declares `scene` to find the room that has it.

To save a new scene, set and verify the requested member light states first. On a group that declares `scene/create-scene`, send `{"name":"<scene name>"}` with `waitForResult: true`. This captures the current member lighting settings without activating them; it returns `scene-created` with `sceneId` and `name`. Hue names allow at most 32 characters; an offline Hue light is saved with its last known state, and creation fails only when no light is reachable. Read the group's scenes again to confirm creation, then use the returned ID to activate it.

To save a scene without setting the lights first, add `actions` to `create-scene`. Each action names member `endpointIds`, the capability `messages` to store for them and an optional `transitionMs` fade. Write each message as `{"message":"brightness/set-brightness","body":{"brightness":30}}`; MCP `control` expands the short form to the full capability message id, and REST needs the full id. Supported messages are `power/turn-on` and `power/turn-off`, `brightness/set-brightness`, `color/set-color`, `color-temperature/set-color-temperature`, and `light-effect/start-effect` or `light-effect/stop-effect`. Name each light in at most one action. States an action leaves out stay as they are on recall. Philips Hue needs every light of the room in an action and rejects steps that leave one out with `BAD_REQUEST`. `set-color` already carries brightness, so do not combine it with `set-brightness` or `set-color-temperature` for the same light. Pick effects from the light's `available-effects`. Lights without color, color temperature or effects reject those messages with `MESSAGE_UNSUPPORTED`.

After recall, fresh-read each affected light's power, brightness and supported color observations. A scene label or accepted command does not prove that every light changed. Preserve the requested room and scene. Inspect available scenes after an uncertain create instead of automatically retrying it.

Delete only when asked. Where declared, send `scene/delete-scene` with the exact available `sceneId` to its native room or zone and `waitForResult:true`. Confirm `scene-deleted` and fresh available scenes; inspect uncertainty before retrying.
