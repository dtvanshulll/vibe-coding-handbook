# PRD: Streak — a one-habit tracker

## Problem
Most habit trackers let you add unlimited habits, so people add ten and
quit after a week. Users who just want to track one habit (e.g. "did I
exercise today") have no simple way to do that without the app nagging
them about eight other things.

## Goals
- Let a user track exactly one habit at a time with a single daily
  yes/no check-in.
- Show the current streak and longest streak at a glance.
- Work fully offline; no account required.

## Non-goals
- Multi-habit tracking. If someone wants to track five habits, this
  isn't the app.
- Social features, leaderboards, or sharing streaks.

## Users
A person who has tried bloated habit apps and abandoned them. They want
one thing visible on their home screen: did I do the thing today or not.

## Requirements
1. User can set one habit name on first launch (e.g. "Meditate").
2. User can mark today done/not done with a single tap.
3. App shows current streak count and longest streak ever.
4. User can change the habit name, which resets the streak.
5. Data persists locally; no network calls at all.

## Success metrics
- 40% of users who install still have an active streak after 14 days.
- Median session length under 10 seconds (it's a check-in, not a feed).

## Out of scope
- Reminders/notifications — version 2 if users ask for it.
- Tracking more than one habit — would need a real redesign, not a toggle.
