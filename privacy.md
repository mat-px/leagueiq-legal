---
title: LeagueIQ Privacy
permalink: /privacy
---

# LeagueIQ Privacy Policy

LeagueIQ is a free Discord bot for FACEIT CS2 league play. It is run by an individual (the "operator"), not a company. Contact: the address in the bot's `/about` (`CONTACT_EMAIL`) or the support server linked there.

This page describes what the bot stores, for how long, and how to have it deleted.

## What is stored in the database

- **Discord ids**: server ids, channel ids, role ids, and the ids of users who set something up or linked an account.
- **Server settings**: reminder channel, reminder times, manager role, notification switches, pause, quiet hours, server timezone and post length chosen by server admins.
- **Linked accounts** (only if you run `/account link`): your Discord id, your FACEIT player id, your Steam64 id (taken from your FACEIT profile for Leetify lookups), and your DM-reminder setting.
- **Tracked teams and matches**: FACEIT team, competition and match ids, with schedule state (time, status) used for reminders. A finished match keeps its score until 48 hours after it finishes, then it is deleted. For the roll call on a match-day post (Playing, Can't play or Maybe buttons), your Discord id and your answer are kept with the match and dropped when the match ends; `/account unlink` removes your answers at once. Only a Discord user whose linked FACEIT account is on the team's roster can answer: the bot compares your linked FACEIT id with the roster it reads from FACEIT, and does not store the roster. The match-day post itself may still show your mention until Discord removes it with the post. The rest of the match-day state is Discord message, channel, thread and event ids, times and reminder times, never names or stats.
- **VOD links**: a link a server manager adds to a match with the `/match` button. It is deleted with the match, about 2 days after it ends.
- **Followed players** (only if a manager runs `/follow add`): the FACEIT player id of each followed player, who added it, and counters (the finish time of the newest handled match, last check, posts today). No nickname or stats are kept; the bot posts a match result in the server's channel when a followed player finishes a league or championship match. Players are not asked: server managers choose who to follow, and untracking deletes the row.

The database does **not** keep FACEIT nicknames, team names, player statistics or match history.

## What is kept only in memory

- **FACEIT names and stats** (player and team names, statistics, match details) are fetched live and held in memory for at most 15 minutes. They are lost when the bot restarts.
- **Leetify data** is held in memory for at most 8 hours and is never stored on disk or in the database.

## Logs

The bot writes operational logs (errors, command usage by id, request counts). Web addresses in logs have their query strings removed. Logs are kept for 14 days; the operator configures log rotation to match. Logs are not shared.

## Who can see what

- Linking is not verified. Several Discord users can link the same FACEIT account.
- Your link is visible to members of a server who look you up with the bot (for example `/player` with your name, or reminders that mention you).
- Anything the bot posts in a channel is visible to that channel.

## Your choices and deletion

- `/account unlink` removes your FACEIT link, your DM settings and your id from anything you created.
- When the bot is removed from a server, that server's data is deleted. If it was removed while the bot was offline, the data is deleted after a grace period of 7 days.
- Server admins can stop tracking a team or following a player at any time, which deletes its stored ids.
- For anything else, contact the operator and the data will be deleted on request.

## Third parties

The bot uses the FACEIT Data API and the Leetify API to show data, and runs on Discord. It does not sell or share data, show ads or profile users. Those services have their own privacy policies.

## Children

Discord requires users to be at least 13. The bot is not aimed at children.

## Changes

This policy may change. The date of the last change is shown below.


_Last updated: 2026-12-14_
