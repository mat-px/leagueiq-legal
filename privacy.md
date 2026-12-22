---
title: LeagueIQ Privacy
permalink: /privacy
---

# LeagueIQ Privacy Policy

LeagueIQ is a free Discord bot for FACEIT CS2 league play. It is run by an individual (the "operator"), not a company. Contact: the address at the top of the published page and in the bot's `/about`, or the support server linked there.

This page describes what the bot stores, for how long, and how to have it deleted.

## What is stored in the database

- **Discord ids**: server ids, channel ids, role ids, and the ids of users who set something up or linked an account.
- **Server settings**: shared channel, an optional channel and thread switch per tracked team, reminder times, manager role, notification switches, pause and server timezone. Server managers choose them; until a server has set a manager role, any member can choose the ones in `/setup`.
- **Linked accounts** (only if you run `/account link`): your Discord id, your FACEIT player id, your Steam64 id (read from your FACEIT profile when you link, and shown on your `/account` card), and your DM-reminder setting. They are kept until you run `/account unlink`.
- **Tracked teams and matches**: FACEIT team, competition and match ids, with schedule state (time, status) used for reminders. An upcoming match also keeps the FACEIT player ids of both teams' players, including substitutes, so the bot knows which linked users to remind. They are ids only, no names, and are deleted when the match finishes or is cancelled. If FACEIT never reports an end, the whole match is deleted 14 days after its scheduled time. A match that never got a time is deleted 14 days after its last change (48 hours if it is finished or cancelled), and read again only while FACEIT still lists it as open. A finished match keeps its score until 48 hours after it finishes, then it is deleted. For the roll call on a match-day post or a reschedule notice (Playing, Can't play or Maybe buttons), your Discord id and your answer are kept with the match and dropped when the match ends; `/account unlink` removes your answers at once. Only a Discord user whose linked FACEIT account is on the team's roster can answer: the bot compares your linked FACEIT id with the team roster it reads live from FACEIT. The match-day post itself may still show your mention until Discord removes it with the post. The rest of the match-day state is Discord message, channel, thread and event ids, times and reminder times, never names or stats.
- **Followed players** (only if a server member adds one with `/follow` or the Follow button of `/player`): the FACEIT player id of each followed player, who added it, and two times the bot needs to avoid posting a match twice (when the player's newest handled pug ended, and when the player was last checked). No nickname or stats are kept. The bot posts in the server's channel when a followed player's pug or matchmaking match ends (result, score, match link, standout rounds and clutches, a win streak, a short scoreboard with each player's FACEIT level and elo, and how much elo the followed player won or lost; the elo is read live and held in memory for at most 15 minutes, never saved). Any member of the server can choose the channel for these posts. Players are not asked: server members choose who to follow (at most 10 per server), the `/follow` card shows which member added each player, and removing a player deletes the row.

- **Anonymous usage counts**: for each hour, how often each command was used and how many posts and API calls the bot made. A count has no user or server identifier, only an hour, a name such as the command and a number. They are kept for 90 days.

The database does **not** keep FACEIT nicknames, team names, player statistics or a match history.

## Backups

The database is backed up every day and before updates of the bot. Backups are kept for about 30 days and are used only to restore the database if something goes wrong. Deleted data is removed from the live database at once, but stays in older backups until they are deleted.

## What is kept only in memory

- **FACEIT names and stats** (player and team names, statistics, match details) are fetched live and held in memory for at most 15 minutes. They are lost when the bot restarts.
- **Leetify data** is held in memory for at most 8 hours and is never stored on disk or in the database.
- **Steam data** (only public Steam profile data, read through the Steam Web API: profile name, avatar, whether the profile is public, account creation date, CS2 hours, VAC, game, community and trade bans) is fetched live only when a server member looks up a player, and held in memory for at most 15 minutes. It is never stored on disk or in the database. A private Steam profile shows as Private: the bot never asks for a Steam login or for anything a profile hides.
- **Ban check**: every 6 hours the bot checks the members of a server's tracked teams and its followed players for a new FACEIT ban, and posts a new ban once in the team's channel, the pug channel (followed players) or the server's shared channel. No Steam data is read for it. Server managers can switch these posts off in `/notify settings`. Nothing from the check is stored.

## Logs

The bot writes operational logs (errors, command usage by id, request counts). Web addresses in logs have their query strings removed, and database errors are logged without the values involved. Logs are kept for 14 days; the operator configures log rotation to match. Logs are not shared.

## Who can see what

- Linking is not verified. Several Discord users can link the same FACEIT account.
- Your link is visible to members of a server who look you up with the bot (for example `/player` with your name, or reminders that mention you).
- Anything the bot posts in a channel is visible to that channel.

## Your choices and deletion

- `/account unlink` removes your FACEIT link, your DM settings and your id from anything you created.
- When the bot is removed from a server, that server's data is deleted. If it was removed while the bot was offline, the data is deleted after a grace period of 7 days.
- Server members can stop tracking a team or following a player at any time, which deletes its stored ids. A followed player who is not in that server can ask the operator to be removed.
- For anything else, contact the operator and the data will be deleted on request.

## Third parties

The bot uses the FACEIT Data API, the Leetify API and the Steam Web API to show data, and runs on Discord. It does not sell or share data, show ads or profile users. Those services have their own privacy policies.

## Children

Discord requires users to be at least 13. The bot is not aimed at children.

## Changes

This policy may change. The date of the last change is shown below.


_Last updated: 2026-12-22_
