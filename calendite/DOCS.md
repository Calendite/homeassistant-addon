# Calendite

Calendite puts your calendar to work in Home Assistant. Each person links Calendite from their
own phone; their calendar arrives here end-to-end encrypted.

## Link Your Phone

Open **Calendite** in the Home Assistant sidebar. The page belongs to whoever is signed in to
Home Assistant, so each person links from their own account.

**If Calendite is on a different phone from Home Assistant:**

1. Open Calendite and go to **More**.
2. Tap **Scan A QR Code**.
3. Scan the code on the page.

**If Calendite and Home Assistant are on the same phone,** you cannot scan your own screen, so
copy the code instead:

1. Tap **Copy Code** on the page.
2. In Calendite, go to **More**, then **Share Calendar**.
3. Under Use Calendite On A Computer, tap **Link A Browser**.
4. Tap **Manual Code Share**, then **Paste**, then **Connect**.

The code lasts 10 minutes.

**Check both screens.** Your phone and the page each show six digits. If they match, confirm. If
they differ, something is between the two, so stop and start again.

**Choose what Home Assistant may do.** Your phone asks for Read Only or Read And Edit.
Automations only need Read Only.

## What This Add-on Gives You

On its own, this add-on is the server and the link page. Once a phone is linked, it answers a
`/state` request with each linked person's day-level summary: today's first and last alarm, and
today's first and last notification. It does not add any devices, entities or automation triggers
to Home Assistant by itself, and turning on **Assistant Server (MCP)** below does nothing yet —
that endpoint isn't built.

## The Calendite Integration (separate, manual install today)

The richer side — a device per person, an entity for every calendar item and Tag, the branded
sidebar icon, and automation triggers — comes from a separate Home Assistant integration that
talks to this add-on. It is not distributed yet (not on HACS), so it has to be copied into
`custom_components/` by hand for now.

Known real gaps in that integration, honestly: Calendar Item and Tag triggers can't fire on a
real start, end or alert time yet, because this add-on doesn't send per-event or per-alert times
over `/state` yet. Only the day-level First/Last Alarm/Notification sensors carry real timestamps
today.

## Options

**Assistant Server (MCP).** Not implemented yet — see above. Off until it is.

**Relay.** The relay your phone uses to reach this add-on. Leave it as it is unless you run your
own.

**Wait For Your Phone After A Restart.** Not implemented yet. Turning it on only logs a warning;
the calendar unlocks itself on every restart either way.

## Your Calendar's Safety

Your calendar travels from your phone end-to-end encrypted, and no one at Calendite can read it.
Here it is decrypted so automations can use it. Anyone who can read Home Assistant's storage, or a
backup of it, can read the calendars on it.

## Help

Visit [calendite.com](https://calendite.com).
