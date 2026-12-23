---
title: "Sunnie Sunday Report 2026-12-27: Mea Culpa Edition"
date: 2026-12-23
summary: "Yearly summary with the evidence of 23 contributors on hold."
---

Yearly summary for the 24% that looks at the evidence and reads the documentation.

## Summary of past exploits

### HTTP 409 Conflict

Exploitable between July and September 2026. In simple terms, Echo's plugin API
was telling us if a character was already registered specifically for stalking.

Scripting a fake Echo client with Python in a few days, I queried a few thousands
of characters per day to see if they did the process or not. This process isn't
the same as "claim your character", what the plugin itself explains:

> Verification links your character's Lodestone profile to prove ownership. Verified uploads go live immediately instead of waiting for corroboration.

The used endpoint of the API is detailed in [Transfer Protocol](/docs/transfer-protocol/)

### Lodestone codes

Also between July and September 2026, it's more of a bad design choice by
EchoVault than an exploit. There's 3 reasons to add echo Lodestone codes in a
bio:

1. contribute sightings with statistics / rank (above process)
2. claim your character to hide it
3. a takedown request to remove it

Today all 3 codes look the same, but back then they had a different format for
each feature. Those that started with `ECHO-XXXXXXXX` in uppercase were
specifically for sightings contributors to become verified. It was just a matter
of searching for those codes on The Lodestone to find who forgot to erase them
from their bio.

The evolution of Lodestone codes are detailed in [Lodestone codes](/docs/codes/)

### Position

Discovered later and exploitable until November 2026, EchoVault used to export
the exact position of reporters that captures your own character. This time we
would be the ones doing the "claim your character" process for our own characters
to see the position of people stalking us. Then all we needed to do is locally
scan the position of characters around us to match the exact coordinates for the
same time.

Characters don't need to be fully verified to be caught by this exploit, but they
can only be caught if EchoVault has received sightings from them and approved it.

## Consequences

Only some fixes related to those exploits were in Echo's changelog, while others
just got silently patched without notice.

Echo `v0.8.3` notes:

> Setting up a fresh install can no longer fail on days when bots flood new account registration.

This was a welcomed side-effect of my script flooding registrations for the
`409` exploit on a rotating residential proxy.

Echo `v0.11.1` notes:

> After you verify your character, Echo reminds you that you can delete the code from your Lodestone bio.

This happened after we started publishing characters found with those codes,
with notices appearing sooner on EchoVault's Discord channel.

There's also a small wave of *mea culpa* by discovered contributors:

### Quetz Urumet

Says he just slapped it on without much thought.
We haven't yet detected new plugin use from them since that discussion.

![Chat with Quetz Urumet](quetz_urumet_chat.png)

### Rokurito Nanarito

Sent an email explaining they did register but for poisoning EchoVault instead
of using it. We haven't yet detected scoping from them since we've discovered
newer exploits, but can't reliably confirm if it's true or not.

![Email from Rokurito Nanarito](email.png)

### Yumi Yamagata

Posted on bsky they only got caught on "one of the days testing it". Our
own data shows a spawn of 31 days of use, and they got caught in a highly
populated zone (Balmung Ul'dah). I can't confirm intent, but technical details
they've claimed don't match our data as they show prolonged use of it.

![Yumi Yamagata bsky post](yumi_yamagata_bsky.png)

![Yumi Yamagata known plugin use timeline](yumi_yamagata_timeline.png)

I can't testify to the moral values of anyone found, I don't know any of them.
What I'll do is point out any technical inaccuracies if they claim innocence.

> Never attribute to malice that which is adequately explained by stupidity.

Simply know that the end result of any scoping they did was the same regardless.

## Where things stand

So all 3 previous exploits were fixed by EchoVault before it's current hiatus.

As mentioned at the end of November's report, there's still exploits available
to find stalkers but we're keeping that data on hold for now. To understand why
I need to explain the base concept of an exploit:

1. It's first found by me or others helping me.
2. Then actually exploited to find the stalkers.
3. The characters found are published with the evidence.
4. EchoVaultDev sees that too, so tries to patch it anyway he can soon after.

You'd think it obvious but it wasn't for some...

So what now? We have new ideas on how to unmask characters that are still
running the plugin with scoping enabled if it ever comes back. One of those was
already giving us results and they will be shared later. These are clever enough
that if a different stalker plugin were to come out, they would probably work on
them too.

![23 confirmed plugin users in November, purple if previously found](confirmed_users_timeline.png)

Sadly I think these kinds of plugins will continue to exist for Evercold unless
Square Enix takes more responsibility to protect the security of their users.
