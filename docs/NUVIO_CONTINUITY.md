# Nuvio Continuity

Nuvio Continuity is the cross-device viewing experience built on Nuvio's existing account and watch-progress sync. It is not a second cloud-storage service and must not create a parallel watch-history database.

## Existing foundation

The Android TV app already has a `WatchProgressSyncService` that pushes and pulls watch-progress changes through the existing Supabase RPCs:

- `sync_push_watch_progress`
- `sync_get_watch_progress_delta_cursor`
- `sync_pull_watch_progress_delta`
- `sync_delete_watch_progress`

Progress writes and sync operations carry a profile ID. The existing service also tracks the originating client installation ID. Continue Watching and resume should continue to use the existing watch-progress repository and cloud records.

## Responsibilities

- **Nuvio Account:** authenticates the user and identifies the account.
- **Nuvio Profile:** scopes viewing progress so profiles do not leak into one another.
- **Nuvio Cloud / WatchProgressSyncService:** persists and synchronizes viewing progress across signed-in clients.
- **Nuvio Connect:** discovers and controls paired devices on the local network. It is not a cloud progress store.
- **Player integration:** reports authoritative playback position and duration through the existing watch-progress repository.

## Required behavior

1. A playback session writes progress through the existing watch-progress pipeline.
2. Progress remains scoped to the active signed-in account and profile.
3. Another device signed into the same account and profile reads the same progress through existing sync.
4. Selecting Continue Watching resumes from the saved position when the content is available on that device.
5. If a source cannot be resolved on the destination device, show the normal unavailable-source experience; do not assume addons, provider credentials, profiles, or catalog availability transfer between installations.
6. A device handoff may send a content identity and requested start position over an authenticated local Nuvio Connect session. The receiving TV resolves the content using its own installed addons and profile.
7. Do not upload stream URLs, request headers, addon credentials, or subtitle URLs as part of cloud watch-progress sync.

## Handoff versus history

These are separate operations:

- **Viewing history / resume:** durable account- and profile-scoped progress, handled by the existing cloud sync.
- **Active playback control / handoff:** short-lived local commands and playback snapshots, handled by Nuvio Connect. The TV remains authoritative for its active player state.

A Connect playback snapshot may include a content identifier and current position for the paired controller, but it must not become a second source of durable watch history. Playback updates should flow into the existing player/watch-progress pipeline.

## Acceptance checks

- Same account + same profile on two clients shows the same Continue Watching item and saved timestamp.
- Different profiles remain isolated.
- A new playback position on one client becomes visible on another after normal cloud sync.
- Local Connect control does not require a separate cloud storage account or database.
- Handoff fails safely when the destination cannot resolve the content; it must not silently substitute a different stream.
- Signing out or switching profiles must not expose the previous account/profile's progress to the next session.
