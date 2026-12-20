# Port OS Smart Home for Claude

Connect Claude to the smart home devices you already own, from Philips Hue,
Sonos, SmartThings, Google Nest, Spotify and many others. Port OS is a cloud
service: the plugin adds a remote MCP server and a set of skills, and starts no
local server.

Ask Claude things like:

1. Show me the camera
2. Run the vacuum in the living room
3. Turn off the lights
4. Set the temperature
5. Ring my phone
6. Play a song on Spotify on the TV
7. Check if the doors are locked
8. Set an audio reminder on my speakers
9. Check my calendar and display it on the TV

![Send the vacuum to the living room: rooms come from the vacuum's own map](assets/screenshots/03-vacuum-map.webp)

![Goodnight: lights off, door locked, vacuum out](assets/screenshots/04-goodnight.webp)

![One endpoint, your rooms, OAuth sign-in and simulators](assets/screenshots/05-features.webp)

What Claude can reach depends on the providers you link to your Port OS account
and on the permissions you approve, per device, person and capability.

## What the server's tools can do

This plugin bundles one hosted MCP server, `portos`, at
`https://api.portoperatingsystem.com/mcp`. Its tools act on your real devices
and linked accounts, but only on the devices, accounts and capabilities you
approved when you connected. Some of them **send**, **delete** or **change
access**. No tool makes payments.

| Tool | What it does | Sends, deletes or changes access? |
| --- | --- | --- |
| `endpoint_query` | Finds your devices and services and reads their state. | No, read only. |
| `endpoint_show` | Opens a device card with its state and controls, in hosts that show MCP Apps. | No, read only. |
| `group_query` | Finds rooms and groups and their members. | No, read only. |
| `subscription_list`, `subscription_inspect` | List and read your event subscriptions, for example "tell me when the door opens". | No, read only. |
| `control` | Sends a command to one device or service, or to up to 100 devices that match a query. | **Yes: sends, deletes and changes access.** See the list below. |
| `endpoint_manage` | Renames a device, changes its type, turns it on or off in Port OS, merges a duplicate into another device, or deletes the device's record. | **Yes: deletes and changes access.** Deleting removes the device record. A device turned off in Port OS rejects every command until you turn it back on. |
| `group_manage` | Creates, renames and deletes rooms and groups, adds and moves members, turns groups on or off, and merges duplicates. For providers such as Philips Hue it makes the same change in the provider's own app. | **Yes: deletes.** Deleting a group can also delete the room in the provider's app, and that cannot be undone. |
| `subscription_cancel` | Cancels an event subscription. | **Yes: deletes** the subscription. |
| `subscription_label_edit` | Renames an event subscription. | No. |

What `control` can do depends on the devices and services you linked. In plain words:

- **Sends:** push notifications to your phone, text to a connected service,
  speech and audio on speakers, media on TVs and speakers, documents to a
  printer, and commands that start or stop flows.
- **Publishes or uploads:** uploads files to a cloud drive you linked, and
  creates or edits reminders.
- **Deletes:** files in a linked cloud drive, reminders, lock PINs, and the
  account link to a provider (disconnecting it).
- **Changes access:** locks and unlocks doors, opens and closes garage doors
  and gates, arms and disarms security panels, and creates, changes and
  deletes lock PINs.
- **Moves physical things:** lights, thermostats, vacuums, blinds, ovens, pet
  feeders and other appliances.
- **Costs money:** no tool pays or buys anything. The server also refuses AI
  image, music and speech generation, so it never spends credit on an AI
  provider you linked, such as fal.ai.

The tool descriptions and bundled skills tell Claude to ask you first before it unlocks a door,
disarms a panel, changes a lock PIN, deletes files, reminders or groups, or
merges devices. Each tool needs its own permission when you connect:
`message:send` for `control`, `endpoint:write` for `endpoint_manage`,
`group:manage` for `group_manage` and `subscription:write` for the
subscription changes. You can revoke the connection at any time in your Port OS
account.

## Install

In Claude Code, add the marketplace and install the plugin:

```text
/plugin marketplace add portpowered/portos-plugin
/plugin install portos@portos
```

Installing adds the skills and the server address. It does not sign you in.

## Connect

1. Run `/mcp`, choose `portos` and authenticate. Your browser opens the Port
   OS sign-in: sign in with Google, or with a Website sign-in access key, and
   review the permissions you grant.
2. Link your device providers in your Port OS account at
   [portoperatingsystem.com](https://portoperatingsystem.com/), completing any
   provider sign-in or MFA there.
3. Ask "Show my connected devices" to check discovery without controlling
   anything.

To make an access key, sign in with Google, open Tokens, choose Create access
key, select Website sign-in, give it a name and expiry, and copy it once. It
grants full access to your Port OS account, so paste it only into the Port OS
sign-in form.

## Limits

- Port OS cannot read files on your computer, buy hardware, or get around MFA
  or device permissions.
- An accepted command means Port OS sent it, not that the device finished. Ask
  Claude to check the device when it matters.
- Port OS does not provide weather forecasts or TV listings.

## Links

[Website](https://portoperatingsystem.com/) ·
[Documentation](https://portoperatingsystem.com/docs/getting-started/) ·
[Support](https://portoperatingsystem.com/contact/) ·
[Privacy](https://portoperatingsystem.com/privacy-policy/) ·
[Terms](https://portoperatingsystem.com/terms-of-service/)
