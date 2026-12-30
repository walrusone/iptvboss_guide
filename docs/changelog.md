# Changelog

For a task-oriented overview of recent changes, see [Release Highlights](release-highlights.md).

## 📢 IPTVBoss 3.12.39

### 🏟️ AED testing and sports matching

- **New:** Preview a [Test Channel Name](features/aed-maintenance.md#test-a-sample-channel-name) without selecting or renaming a provider channel. Clear the sample to test the real channel again.
- **Fix:** Team matching looks up opponents in the event’s league and the current database. This helps resolve World Juniors hockey teams with or without aliases.
- **Fix:** [Channel Name Regex](features/aed-reference.md#channel-name-regex) keeps the display name when all requested title or team fields are empty, even if a prefix or separator remains.
- **Improvement:** [Sports output diagnostics](features/aed-maintenance.md#read-sports-output-diagnostics) distinguish provider markers, missing league data, sport mismatches, and missing events.

### ☁️ XC database sync

- **Improvement:** [Scheduled desktop runs](settings/scheduling.md#scheduling-with-xc-database-sync) are skipped while XC Server manages database sync. Startup offers to disable the local system scheduler without deleting saved schedules.
- **New:** [Use Server Copy](server/troubleshooting.md#restore-the-server-copy) lets you review revisions and replace the local database while keeping the computer paired. IPTVBoss saves a safety backup first.

## 📢 IPTVBoss 3.12.38

- **Fix:** XC players receive **Expired** when the calculated [layout account expiry](layouts/users.md#xc-account-expiry) has passed.
- **Improvement:** IPTVBoss reuses [sport event duration](features/aed.md#sport-event-durations) rules across lookups and reloads them when the settings or sports catalogue change.

## 📢 IPTVBoss 3.12.37

### 🏟️ AED sports timing and matching

- **New:** [Sport Event Durations](features/aed.md#sport-event-durations) uses supplied end times first, then shared sport estimates with optional [league and event-type overrides](features/aed.md#add-a-league-or-event-type-override). Enable it for individual AEDs, in AED Defaults, or through Bulk Update AEDs. It defaults off.
- **Improvement:** Type hours and minutes directly or use the arrows. Only added rules appear under a sport. Override buttons are enabled when multiple choices are supported and an unused choice remains.
- **Improvement:** [ESPN+ broadcasts](features/aed.md#which-duration-applies) use the mapped league or sport and linked event type when available. A valid broadcast end time takes priority.
- **Improvement:** [Live fallback](features/aed-maintenance.md#match-live-channels-without-a-date-or-time), output windows, preview, and XML output use the selected timing rules. Individual bouts and segments skip full-card estimates.
- **Fix:** [Dated sports channels](features/aed-reference.md#match-a-dated-sports-channel) stay within the configured match window or the source calendar day when the time is missing or unreadable. A failed dated lookup no longer pulls in unrelated upcoming games for the same team.

### ☁️ Pro access, Dropbox, and built-in EPG sources

- **Improvement:** [Pro activation](settings/pro.md#troubleshoot-license-verification) can be cancelled during verification. Separate messages identify rejected credentials, network problems, and service failures.
- **Fix:** [Dropbox reauthorization](settings/cloud-providers.md#reauthorize-dropbox) preserves generated links for a verified renewal of the same account and clears them when the account changes or the previous identity cannot be confirmed.
- **Fix:** [Built-in EPG synchronization](setup/epg-sources.md#troubleshoot-a-built-in-epg-sync) can reuse the last valid source catalogue. A missing catalogue entry reports a failed sync and preserves the previous successful sync time.

### 📺 Layout Editor and XC Server

- **Fix:** [Missing EPG](layouts/layout-editor.md#filter-channels-by-missing-epg-or-logo) now finds stale guide IDs and missing sources even when highlighting is disabled or a channel retains its logo.
- **Fix:** An unknown provider expiry no longer hides the latest known [XC account expiry](layouts/users.md#xc-account-expiry). An enabled lifetime credential for the layout still takes precedence.

## 📢 IPTVBoss 3.12.36

### 🏟️ AED matching and sports output

- **New:** Optional [live fallback](features/aed-maintenance.md#match-live-channels-without-a-date-or-time) lets League Based AEDs match channels whose live keyword is present but a configured date/time regex captures nothing. It defaults off; the default keyword regex is `^Live\b`. Eligible events must have started within the configured **Event Duration**, and normal matching and output limits still apply.
- **New:** [Ranked Teams](features/custom-sports.md#sports-sort-order) can prioritize Custom Sports channels when either team has a supplied rank from 1 to 25. The bucket defaults off, and favourites retain their favourite buckets.
- **New:** `{matchups}` provides ordered fight-card or segment matchups. Card and main-card summaries include available matchups; prelim and early-prelim summaries show their own bouts or a matchups-unavailable message. Cancelled, withdrawn, stale, and incomplete bouts are excluded. See [Fight-card descriptions](features/aed-reference.md#fight-card-descriptions).
- **Fix:** Team-based AED matchup artwork respects **Use American VS Logo (Home Team on Right)**, falling back to the channel logo when the selected graphic is unavailable. See [Sports logos](features/aed-reference.md#sports-logos).

### 🖼️ Image previews and playlist output

- **New:** SVG images can display in desktop [logo previews](layouts/layout-editor.md#svg-logo-previews). Exported logo URLs remain unchanged; player support still determines whether SVG artwork displays there.
- **Fix:** M3U output replaces line breaks in channel names and series episode titles with spaces, keeping playlist metadata on one line without changing saved names or EPG descriptions. See [M3U names and line breaks](setup/output.md#m3u-names-and-line-breaks).

### ☁️ XC Server programme loading

- **Improvement:** XC Server prepares replacement EPG metadata before publishing it after a background sync, keeping the previous metadata available during preparation.
- **Improvement:** Programme database replacement and concurrent direct catalogue requests are coordinated to reduce contention. Requests affected by programme-data unavailability or catalogue capacity limits return HTTP **503** with a five-second retry hint. See [Temporary programme or catalogue unavailability](server/troubleshooting.md#temporary-programme-or-catalogue-unavailability).

## 📢 IPTVBoss 3.12.32

### 🏟️ AED matching and editing

- **Fix:** Name priority determines lookup order. If the preferred edited or provider name is unusable or unmatched, matching can try the other name. Explicit provider **NO EVENT** markers still block normal matching, with existing custom sports TXT overrides preserved.
- **Fix:** Short names, numbered slots, blank names, and placeholder endings only produce a hard no-event result when neither name is usable. Usable names with no match retain normal fallback and retry behavior.
- **Fix:** Normal refresh re-evaluates stored hard no-event results, allowing incorrect earlier rejections to resume full-window matching without a database restore or name/settings changes. See [Name priority and no-event results](features/aed-maintenance.md#name-priority-and-no-event-results).
- **Fix:** Selecting **OK** after saving an unchanged AED closes the editor without another save or duplicate refresh.

### 📺 M3U catch-up output

- **Fix:** Eligible live channels imported from XC sources export `catchup="xc"` and `catchup-days` when provider catch-up availability and positive retention are present. Existing explicit catch-up, timeshift, and recording metadata retains precedence. See [Catch-up from XC sources](setup/output.md#catch-up-from-xc-sources).

### 🔄 Provider credential refresh

- **New:** XC Server checks enabled provider credentials independently of source syncs: daily for expired, unknown, or within-seven-days expiry; weekly for other accounts, including unlimited expiry. Checks respect the source's **Disable NoGUI user checks** option.
- **Improvement:** Automatic checks are paced per provider hostname, HTTP 429 defers that host for 24 hours, and scheduling history survives restarts and database restores. Failed or still-expired credentials remain eligible for later checks.
- **Fix:** Changed metadata from automatic checks and console **Refresh expiry** survives database reconciliation without another provider request. Unchanged metadata does not trigger a backup. See [Automatic provider credential checks](server/console/users.md#automatic-provider-credential-checks).
- **Fix:** Standalone NoGUI no longer permanently suppresses checks for failed or still-expired credentials. Internal server NoGUI uses the independent server worker instead of repeating provider checks. See [Automatic NoGUI user checks](settings/automation.md#automatic-nogui-user-checks).

### ☁️ XC Server synchronization and startup

- **Improvement:** Before scheduled or manual server-local NoGUI starts, credential refresh pauses and pending user changes are published to the configured backup destination. Failed or unconfirmed publication defers the run; refresh resumes after the run. See [Before a server sync starts](server/console/settings.md#before-a-server-sync-starts).
- **Improvement:** Rejected launches log their blocker and run context; scheduled skips also record the reason in history. See [Skipped or deferred server syncs](server/troubleshooting.md#a-server-sync-was-skipped-or-deferred).
- **Fix:** Startup preserves an existing server database configured for XC Server synchronization instead of copying the desktop database over it. If synchronization ownership cannot be read, startup stops without a desktop copy or startup backup restoration. First-start and legacy synchronization paths retain their copy behavior. See [Server database preservation](server/troubleshooting.md#server-database-is-preserved-at-startup).

## 📢 IPTVBoss 3.12.27

### 🏟️ Other Sports AEDs

- **New:** Tennis AEDs can match tournament sessions without player names, including round and singles/doubles filters. `ATP 250 Tennis: Stockholm Semifinals` selects eligible semifinals; `WTA Finals: Singles & Doubles Semifinals` selects both draws. Matches follow the configured AED windows and retain their individual programme details. See [tennis session matching](features/aed-maintenance.md#match-tennis-tournament-sessions).
- **New:** `{draw}` displays a readable tennis draw such as `Mens Singles` or `Womens Doubles`; missing values render empty.
- **Improvement:** `{segment}` uses readable fight-segment names such as `Main Card` and `Early Prelims`, using the parent card's supplied segment name when available. Use `{event}` with `{segment}` to avoid repeating the segment already included in a segment listing's `{title}`.
- **Fix:** Other Sports output preserves numbered title-regex captures, including `{title2}` and capitalized forms such as `{Title2}`, while `{title}` and `{Title}` retain the listing title. Missing captures render empty. See [Other Sports output](features/aed-reference.md#other-sports-output).

## 📢 IPTVBoss 3.12.26

### 🏟️ Other Sports AEDs

- **New:** Sports AEDs match tennis singles and doubles, fight cards, bouts and segments, race sessions, and driver cameras when supplied by the sports dataset. Unambiguous participant channels can follow player or driver schedules. See [Other Sports AEDs](features/aed.md#other-sports-aeds).
- **Improvement:** Tennis doubles matching supports both initial-first and surname-first abbreviations, including listings without athlete IDs or short names. Enable abbreviation matching for names such as `Guo H` or `H. Guo`; incorrect initials, wrong partners, and ambiguous surnames are rejected.
- **New:** [Output placeholders](features/aed-reference.md#other-sports-output) expose tournament, court, fight segment, race session, driver, car number, and other supplied listing details. Programme output uses supplied end times and artwork when available.
- **New:** `{team1rank}` and `{team2rank}` render supplied team ranks from 1 to 25. Missing or out-of-range ranks render empty and can be hidden with conditional formatting.

### 🏷️ TXT lookup and regex fallback names

- **Fix:** Regex fallback AED output retains its matched TXT lookup and captured titles after temporary lookup data is cleared, keeping generated channel names consistent with the tester. Blank, invalid, or empty Channel Name Regex results still retain the channel's own name. See [TXT fallback output names](setup/custom-sports-channel-names.md#regex-fallback-output-names).

### 🔄 Source cleanup and synchronization

- **Fix:** Successful M3U and XC synchronization refreshes removed-channel classifications before cleanup, including during NoGUI runs. Eligible removals persist after database reload and no longer appear in playlist output. Failed or cancelled syncs do not run this cleanup.
- **Improvement:** Added-channel logs describe additions in the current sync, while GUI new-channel indicators retain their existing history. See [removed-channel cleanup](setup/playlists.md#automatically-clear-removed-channels).

### 🐳 Community Docker GUI updates

- **Improvement:** GUI containers configured with `IPTVBOSS_COMMUNITY_DOCKER=true` offer **Open Docker instructions** or **Later** when a newer release is available. Update the Docker image and recreate the container using its maintainer's instructions; a newer application release can precede the updated community image. See [community Docker updates](getting-started/updating.md#update-a-community-docker-gui-container).

## 📢 IPTVBoss 3.12.23 — November 5, 2026

### 📺 XC stream IDs and upgrade compatibility

- **Fix:** IPTVBoss-generated live, VOD, and series-list IDs stay within the positive 32-bit range, fixing player failures with oversized IDs. Existing IDs within that range are preserved; replaced IDs remain valid for playback and metadata while the original layout channel exists and the user has access.
- **Improvement:** Stream IDs persist in the database and its backups. Removed IDs are reserved so old URLs cannot play replacement content when internal channel or layout numbers are reused. Startup retains a verified local backup before the first migration, and old XC response caches are rebuilt.
- **Upgrade:** Update **both desktop and XC Server to 3.12.22 or later** before resuming database sync; older cloud-sync peers are rejected. Refresh the playlist once in players affected by oversized IDs. See [Updating IPTVBoss](getting-started/updating.md#upgrading-to-31222-or-later).

### ☁️ Cloud provider changes

- **Fix:** Switching from XC Server to Dropbox or Google Drive transfers the server's database sync provider and releases editing ownership before saving the desktop settings. If another editor owns the database or a database operation is active, the change is rejected and the desktop provider stays unchanged.
- **Improvement:** Cloud settings show progress while network work completes. Provider changes and disabling synchronization release the previous editing lease or owned cloud lock before applying local settings. Pausing XC sync alone does not transfer the server to another provider.

### 🔄 XC unlinking and local recovery

- **Fix:** Unpairing or resetting XC Server trust creates a verified local backup before removing pairing data, disables local XC synchronization, and clears stale read-only and recovery overlays while preserving pending local changes for backup.
- **Fix:** After unlinking, selecting Dropbox or Google Drive for database synchronization creates a local safety backup and checks the selected provider without contacting the former XC Server. If the initial sync check fails, database synchronization remains disabled.
- **Fix:** **Exit with Local Backup** can create and verify a recovery backup when none is available yet. Local-only shutdown and shutdown backup after unlinking do not publish to or notify the former XC Server.

### 🏟️ AED matching and playlist output

- **Fix:** Recognized short team names with a numeric stream suffix, such as `Wigan (1)`, `Wigan (2)`, and `Hull (1)`, remain eligible for AED matching, including after display-name changes. Explicit no-event markers remain respected.
- **Improvement:** Full-layout M3U generation writes the enabled, assigned default user (user ID 1) first, even if renamed. Other users retain their saved assignment order; output for a selected list of users retains the requested order.

## 📢 IPTVBoss 3.12.21 — October 19, 2026

### 🐳 Docker startup

- **Fix:** Containers running with a custom numeric UID/GID use `/data` for the home directory and update state, preventing startup failures with `AccessDeniedException: /.iptvboss-updates` when the user has no account entry in the container. The data volume must remain writable by the configured user.
- **Note:** This fix requires an image built with the updated release package and Docker configuration. If overriding `CONVEYOR_JVM_OPTIONS`, retain `-Duser.home=/data`.

### ☁️ XC cloud editing and recovery

- **Fix:** Temporary connection failures, server errors, and rate limits retry editing-ownership renewal while the confirmed lease remains valid. If ownership expires or is lost, editing becomes read-only even when a renewal request is still waiting for a response.
- **Fix:** Publishing a database pauses desktop editing while the server processes it and the merged database reloads. Editing resumes only after ownership is confirmed; delayed renewal responses from an earlier session no longer disrupt the current session.
- **Fix:** Uncertain publication outcomes keep editing suspended until recovery, preventing further publication from an unreconciled local database. Publication, recovery, and local safety backups are coordinated to prevent overlapping database operations.
- **Improvement:** Recovery messages distinguish expired ownership, ownership transferred to another editor, authorization loss, and publication recovery. Local work is backed up, and **Reload Latest and Resume Editing** becomes available only after a successful server status check confirms availability. Devices that lose authorization receive guidance to pair again.

## 📢 IPTVBoss 3.12.18

### Stream Priority

- **New:** [Stream Priority](layouts/stream-priority.md) assigns live channels a priority from `0` (lowest) to `9` (highest), with layout defaults, group overrides, and individual or bulk channel overrides. **Inherit** clears an override; **Effective** shows the resolved value and its source.
- **New:** M3U and XC live-channel output include the resolved priority for compatible players to rank search and event channel lists. Priority does not change IPTVBoss channel order or numbering.
- **New:** **Enable Stream Priority** in [Output & Links](settings/application.md#stream-priority) defaults to enabled and controls both GUI visibility and exported metadata. Disabling it preserves saved priorities and is independent of Boss Player Output for M3U.

## 📢 IPTVBoss 3.12.17 — October 5, 2026

### 🖥️ Startup updates

- **New:** Packaged desktop installations check for updates before loading application data and offer **Update now** or **Later**. When the native updater is unavailable, **Open download page** provides the manual installation route.
- **Improvement:** Installation is deferred while local XC Server or synchronization work is active or its status is uncertain. Pending updates pause new background launches until the update completes or startup is recovered.
- **Improvement:** The startup update window shows the installed and available versions and provides recovery guidance after an incomplete update. Failed update checks allow normal startup to continue.

### 🏟️ AED refresh and fallback matching

- **Fix:** Eligible sports AED channels with no match retry across the full configured window, even when the provider name and sports dataset have not changed. Previously seen events can match when they enter the output window, and unresolved matches remain eligible on later refreshes.
- **Fix:** Eligible fallback assignments are checked against earlier sports definitions in the fallback chain using the full configured window. An unsuccessful promotion preserves the existing fallback; successful intermediate matches remain eligible for a later primary match.
- **Fix:** Saving an AED can retry eligible unmatched or fallback channels even with unchanged matching settings. Explicit no-event markers remain respected.

### ☁️ XC cloud database and shutdown recovery

- **Improvement:** Desktop shutdown publishes the database backup to XC Server without restoring it into the closing desktop. The next startup restores the server database before editing resumes.
- **New:** **Shutdown needs attention** offers **Retry** or **Exit with Local Backup** when a verified local backup is available. Accepted uploads are monitored on retry; uncertain upload outcomes are checked without blindly sending a duplicate.
- **New:** Pending database reconciliation pauses editing and automatic source sync, with **Retry Connection**, **Unlink Server**, and **Exit** actions. Unlinking saves a local safety backup and allows local editing without changing the server database.
- **Improvement:** Shutdown progress distinguishes backup creation, upload, server processing, and application cleanup. Backup and publication logs include phase timings for troubleshooting.

### 🔧 Server reliability and notifications

- **Fix:** A server update interval of `0` disables automatic backup checks; negative values reset to 30 minutes instead of causing scheduler startup failures.
- **Fix:** Reduced database connection contention during sports-data access and playback activity reporting, and increased serving connection capacity to prevent pool exhaustion under concurrent work.
- **Fix:** Internal XC Server synchronization now checks credential-expiry notifications as standalone NoGUI runs do. Email delivery failures are reported and leave notices eligible for a later retry instead of recording them as sent.

## 📢 IPTVBoss 3.12.11 — September 30, 2026

### 🏟️ AED refresh and team matching

- **Fix:** AED channels previously marked as having no event retry matching when a nonblank Custom Sports TXT lookup is available, even when the lookup name has not changed.
- **Fix:** Sports-based TXT recovery waits for sports data before matching; regex-based recovery can proceed without it.
- **Fix:** Recognized short team names, including Fulham, Leeds, Wolves, Spurs, and Hull, are no longer rejected solely for their length. Matching ignores capitalization and surrounding whitespace; explicit no-event markers remain respected.
- **Improvement:** NoGUI AED logs distinguish queued requests, skipped channels, and collection failures. AED processing summaries report matching outcomes and deferred work.

## 📢 IPTVBoss 3.12.10 — September 30, 2026

### 👤 Default user recovery and protection

- **Fix:** A missing default user (ID 1) is recovered automatically when configured sources load normally or source operations require it. Recovery rebuilds its source credentials and assigns it to existing layouts while preserving other users and their assignments. An existing default user is preserved.
- **Fix:** The default user cannot be deleted through desktop User Management, the XC Server console, or the external API. Protection follows user ID 1 even when the account is renamed.
- **Fix:** Adding missing source credentials to users identifies the default account by ID 1, preventing another subscriber from receiving the source's default credentials when user 1 is missing.
- **Note:** A recovered default user receives fresh account and XC layout passwords. Review its credentials and player login details in [Desktop Output Users](layouts/users.md#default-user-recovery-and-protection) or [XC Server Users](server/console/users.md).

## 📢 IPTVBoss 3.12.9 — September 29, 2026

### 🖥️ NoGUI reliability

- **Fix:** Active NoGUI runs are protected by an operating-system ownership lock, preventing incorrect stale-status recovery or clearing when process detection cannot identify the running worker. The lock also prevents overlapping runs and is released when the owning process exits.
- **Improvement:** NoGUI shutdown diagnostics distinguish an explicit cancellation request from a removed ownership marker, making interrupted runs easier to investigate.

### 🏟️ AED matching and guide output

- **Fix:** Team-based AEDs find fixtures across the selected competitions, including events outside the team's identity league. Custom Sports group visibility, upcoming-event text, matchup logos, previews, and exported guides use the selected leagues and event windows consistently.
- **Fix:** Refreshed regex-based AED events respect the output inclusion window and **Only Today's Events** setting in the output time zone, preventing out-of-window events from appearing in previews or exported guides.
- **Fix:** Viewing an AED programme preview no longer clears the channel's pending AED refresh or changes its saved last-output time, keeping repeated previews and subsequent output consistent.

### 🏷️ Sports event and team identifiers

- **New:** Sports AEDs automatically include the selected event identifier and available home/away team identifiers in XMLTV event programmes for players that support this metadata.
- **Improvement:** ESPN+ listings use the linked sports event identity when valid linking metadata is available, with a listing-specific identity otherwise. Unavailable or invalid identifiers are omitted; XMLTV countdown, next-event, after-event, and no-event filler entries remain untagged.
- **Improvement:** Identifiers appear when XMLTV output is regenerated. Event identifiers follow the selected event and are not permanent channel identifiers.

### 🎨 Layout Editor and playback

- **Fix:** Channel rows display their assigned EPG-source colors correctly. Changing the missing-EPG or missing-logo highlighting options refreshes channel colors immediately.
- **Fix:** XC playback URL generation handles surrounding whitespace and missing or extra trailing slashes in provider and alternate URLs, including linked-layout playback redirects.

### 🪟 Windows scheduling

- **Fix:** The Windows scheduler helper starts without the elevation-required launch error. Schedule queries and version checks run without an administrator prompt; task changes request elevation when needed.

## 📢 IPTVBoss 3.12.8 — September 25, 2026

### 📺 Player configuration — Beta

- **Beta:** [XC Player Pairing](server/console/player-pairings.md) lets a compatible beta player retrieve a user's assigned XC layouts and guide links using a single-use code. User Management offers configurable code expiry, with code-only discovery for supported players and a server-URL-plus-code fallback.
- **Beta:** The **Player Pairings** console provides user filtering, configuration-contact status, revocation, clearing revoked records, and export/import. Revoking a pairing stops configuration retrieval; previously supplied playback credentials remain usable.
- **New · Beta:** [Boss Player Output](setup/boss-player-output.md) publishes one per-user configuration URL through Dropbox or Google Drive for assigned M3U layouts and available guide links. Enable it globally in **Output & Links**, then select **Include in Boss Player Output** on each intended layout. Both player features require Pro and a compatible beta player.
- **Improvement:** Boss publication runs after GUI or NoGUI output batches, supports partial runs using existing published links, and reports missing or failed outputs for affected users. Direct and optional TinyURL links are available in user management and cloud links.

### 🧭 Source synchronization and cleanup

- **New:** M3U and Xtream Codes source settings offer **Automatically remove stale source groups after** with a separate retention period. It defaults off for new and existing sources, with **30 days** prefilled. When enabled, groups absent from the provider are removed after the configured time since last seen; **0 days** removes absent groups on the next successful sync.
- **Improvement:** Stale source-group cleanup is independent of removed-channel cleanup. With automatic group cleanup disabled, absent categories and their category links are retained; empty XC categories still listed by the provider are kept. Per-layout empty-group cleanup remains separate.
- **Fix:** A failed XC series-category request now causes source synchronization to fail instead of continuing as a successful sync.

### 🧩 Layout health and EPG previews

- **New:** Layout Editor **Health Check Options** groups the existing empty-group exclusion with new per-group missing-EPG and missing-logo exclusions. Checked options exclude matching issues from health counts, warnings, and health filters; missing-EPG exclusion applies to Live groups.
- **New:** External EPG sources offer **Automatically load programs** for previews. Layout Editor and EPG Browser provide background **Load Programs** and retry controls. Already-loaded programmes remain visible when automatic loading is disabled; synchronization and output are unaffected.
- **Fix:** Reading external EPG caches no longer creates an empty cache when programme data is unavailable. Output identifies sources requiring synchronization when their cached guide data is omitted.

### 🏟️ AEDs and dummy guides

- **Fix:** The AED tester resolves current Custom Sports TXT lookup names and retains the appropriate lookup name when no event matches, without replacing the source channel's active lookup state.

- **Fix:** Team-based AED logos are preserved when a matching event is missing or outside the output inclusion window.
- **Improvement:** The AED tester uses current matching settings and can show matches outside the output window, with **Matched — outside output inclusion window.** explaining why a match may not be exported.
- **Fix:** Upcoming-event information remains visible before midnight for events on the following day, with consistent AED preview and guide output.
- **Fix:** Basic dummy-guide loading and repair restore missing dummy programmes in generated output. Failed guide generation preserves the previous output file.

### 💾 Editor, recovery, and runtime

- **Fix:** Layout and group navigation handle unsaved-change dialogs and delayed refreshes more safely, preventing stale selections and re-entrant navigation errors.
- **Improvement:** Backup restoration validates the expected database content and coordinates staging and recovery more safely.
- **Fix:** Progress completion and shutdown coordinate background work more reliably, addressing premature completion and closed-resource errors.
- **Improvement:** Initial Server Console setup gives clearer validation feedback when a section PIN does not contain exactly six digits.

## 📢 IPTVBoss 3.12.5 — September 21, 2026

### 🖥️ NoGUI lock recovery

- **Fix:** Eligible legacy or malformed NoGUI status markers now clear automatically after two hours, preventing stale locks from indefinitely blocking desktop and unattended syncs. Markers tied to live local processes, other hosts, or unsupported formats are not aged out.
- **Improvement:** Added **Force Clear NoGUI Status…** to the desktop NoGUI menu and startup recovery dialog for uncertain saved status. Confirm only after verifying the previous sync has stopped; clearing status does not stop a process, and confirmed live owners or active internal syncs cannot be cleared.

## 📢 IPTVBoss 3.12.4 — September 18, 2026

### 🔐 XC Server login performance

- **Fix:** XC player logins no longer load every channel in large layouts to calculate account expiry. Source membership is now retrieved with lightweight database queries and cached, while preserving layout-specific expiry and linked-group support.
- **Improvement:** Concurrent logins share the source lookup, reducing pressure on the serving database pool. Layout changes and database reloads invalidate the cache, while credential changes take effect immediately.

### 🏟️ AED assignments and channel IDs

- **Fix:** Corrected duplicate or missing AED channel IDs across sources, keeping IDs consistent across playlists, EPG output, XC playback, and restarts.
- **Fix:** Conflicting AED IDs are now detected to prevent channels from being silently omitted from EPG output.
- **Fix:** Corrected AED assignments and reassignments in the Layout Editor, including bulk edits and Undo/Redo.
- **Fix:** Failed channel saves no longer incorrectly clear unsaved changes or alter Undo/Redo history.
- **Fix:** Saved AED assignments are preserved when a refresh fails, allowing refresh retries without losing the edit.
- **Improvement:** Reduced repeated database work during AED ID allocation and bulk assignment.

### 🎨 Themes and editor controls

- **Fix:** Corrected menu styling when switching themes and Undo/Redo icon visibility.

### 💾 Shutdown and NoGUI reliability

- **Fix:** Shutdown during suspended cloud editing creates a local safety backup without overwriting the server's newer database.
- **Fix:** A process timestamp mismatch no longer causes NoGUI process detection to delete an active updater's marker or cancellation request.

## 📢 IPTVBoss 3.11.140 — September 16, 2026

### 🔐 Provider credentials and XC account expiry

- **New:** XC Server **User Management** offers **Refresh expiry** for each supported enabled source credential, with feedback from the provider request.
- **Improvement:** Desktop **Refresh Credentials** runs provider requests in the background and reports a result for each supported enabled credential.
- **Fix:** Credential refresh uses the user's alternate provider URL when configured and correctly handles special characters in usernames and passwords.
- **Fix:** Failed, rate-limited, or invalid refresh responses preserve saved values. A response that omits expiry keeps the previous expiry while updating the supplied connection limit; a rejected login marks expiry and connection limit as unknown.
- **Fix:** XC player and panel account information and desktop XC login details use the latest expiry among enabled credentials used by the selected layout, including linked groups. Unrelated providers are excluded. Unknown or unlimited expiry, or no matching credentials, produces no account expiry instead of an invented date.

### 🖥️ NoGUI recovery and cancellation

- **Fix:** Interrupted internal XC Server syncs now support the same verified stale-owner recovery as standalone NoGUI runs. Recovery logs the interrupted run and reason; it does not resume the run or mark it successful.
- **Improvement:** Desktop and console status distinguish active NoGUI work, cancellation requests, and conditions needing attention, including markers whose owner cannot be verified.
- **Fix:** Cancellation timeouts and failures retain the marker and cancellation request. The desktop restores **Cancel NoGUI** and displays a warning; the console reports that cancellation needs attention.

## 📢 IPTVBoss 3.11.138

### 🏟️ Custom Sports and AED

- **New:** Custom Sports groups can enable an exclusions list in **Sports Settings**. Exclusions are case-insensitive literal keywords or phrases matched against the original provider channel name.
- **New:** Excluded channels are removed before AED lookup, sports classification, sorting, and custom presentation numbering. This is independent of **Remove Channels without Events**, and the source channels remain available to other groups and layouts.
- **New:** Custom Sports presentation settings can preserve linear channels with their original names and logos, and eligible individual channels can use **Ignore Custom Presentation**. Excluded or ignored channels do not consume a presentation number.
- **Fix:** Custom Sports previews and generated output now use the same final filtered order for presentation names and logos.
- **Fix:** AED event keep-window checks honor the configured event duration for same-day events, including zero-hour configurations.
- **Fix:** Sports team matching handles Manchester United and Manchester City derby names without incorrectly rejecting either team.

### 💾 Backups, synchronization, and dialogs

- **Improvement:** User backup and cloud publication workflows now use verified snapshots, mutation journaling, ownership handoff, and deferred retry handling so active edits are not overwritten or published from a stale database.
- **Fix:** Console and cloud user mutations coordinate their publication handoff and report unresolved publication blockers instead of silently losing changes.
- **Improvement:** Large scrollable dialogs now choose a more useful initial viewport and window bounds during startup.

### 🧭 Sources and playlist synchronization

- **New:** The source Category Manager now provides **All**, **Stale**, **Active**, and **Disabled** status filters. Status filtering combines with the per-content-type category search, and stale status is independent of whether a category is active.
- **New:** M3U and Xtream Codes source settings include **Disable NoGUI user checks**, allowing automatic credential and expiry checks to be skipped for an individual source during NoGUI synchronization.
- **Improvement:** At-risk NoGUI credential refreshes are limited to once every 24 hours per credential and paced per provider host, reducing repeated provider requests during scheduled runs.
- **Fix:** Adding new channels during synchronization is faster for large playlists, including source and layout processing for newly discovered channels.
- **Improvement:** Category statistics in Sources Manager are now clickable: total, active, and stale values open Category Manager for the selected source with the matching content type and filter.

### 🧩 Linked layouts and playback

- **Fix:** Series playback from linked layouts now finds the single enabled XC provider from linked series groups when no provider was previously remembered. Requests remain rejected when no provider or multiple providers can be identified.

### 🏟️ AED and sports output

- **Fix:** AED startup checks repair event-assignment foreign keys left pointing at an invalid table-copy target, clear invalid event references, and queue affected assignments for refresh instead of failing with an integrity-constraint violation.
- **Fix:** `{league}` now uses the league’s **Display Name**, falling back to **Name** when Display Name is empty or null.

### 🔐 XC Server API

- **Improvement:** External API-key clients can now retrieve the raw `openapi.json` document from `/openapi`. The `/swagger` interactive UI and its web assets still require an authenticated administrator console session.
- **Improvement:** The OpenAPI document reflects the current user automation routes, including layout-specific password set/regenerate operations and the retired bulk password-reset route, which returns `410 Gone`.
- **Fix:** XC Server user-mutation responses no longer report a misleading M3U-output-unavailable warning solely because source data is not loaded in the server process.

## 📢 IPTVBoss 3.11.127

### 🏟️ Teams, AED, and EPG output

- **Fix:** Team-based AED exports now preserve eligible sequential fixtures and stay aligned with the Layout Editor preview, without appending an incorrect no-event fallback schedule.
- **Fix:** AED refresh sessions always close and release active ownership when processing or sports-data barrier failures occur, while preserving the original failure details.
- **Fix:** EPG parsing now reports failures safely when an exception has no message, and generated sequential output is validated before it replaces no-event handling.

### 🖥️ NoGUI reliability and diagnostics

- **Improvement:** Standalone NoGUI runs now record phase and periodic memory diagnostics, including heap, non-heap, buffer, thread, and garbage-collection details. Spawned NoGUI processes also report their PID and exit code.
- **Fix:** NoGUI markers now use ownership-aware acquisition and verified stale-marker recovery, preventing concurrent runs from removing another process’s marker.
- **Fix:** Fatal NoGUI failures perform best-effort cleanup, skip backup/publication, retain uncertain markers and cancellation requests, and return a nonzero exit status when appropriate.
- **Fix:** EPG sync failures and logger failures are reported through an independent emergency path instead of causing recursive logging failures.

### 🪟 Dialog presentation

- **Fix:** Dialog ownership is applied only to active windows with an attached scene, avoiding owner initialization errors during window transitions.

## 📢 IPTVBoss 3.11.126

### 🔐 Per-layout XC passwords

- **Improvement:** Each user’s assigned XC-enabled layout now has its own password. Passwords are case-sensitive and unique across that user’s layouts; existing credentials are migrated without changing already-published links.
- **New:** Desktop **Manage Users** can edit or generate the password for the layout selected in **Layout Preview**. The XC Server console provides the same **Edit Layout Password** workflow.
- **New:** User API reads and mutations support layout-specific passwords, including targeted set and regenerate operations. The former bulk reset endpoint is retired.

### 🏟️ AED and channel output fixes

- **Fix:** Custom Sports TXT lookup names remain parsing inputs and no longer replace a channel’s universal output name when no channel-name rule is configured. Blank or invalid regex matches fall back to the channel name.
- **Fix:** Removing AED EPG assignment clears the durable assignment, queued refresh request, and orphaned regex event state together.
- **Improvement:** AED refresh ownership and cancellation remain consistent while an editor closes or the application shuts down. Pending work can be resumed without leaving the GUI blocked.

### 🏟️ Sports data and AED selectors

- **Fix:** Startup refreshes the sports dataset even when no deferred source-sync queue is needed, so AED selectors are ready after startup.
- **Fix:** League selectors use the best available league label when a provider does not supply a preferred display name.

### 🪟 Dialog presentation

- **Improvement:** Dialogs and alerts open attached to the active application window and follow the selected light or dark theme, including dialogs opened from secondary windows.

## 📢 IPTVBoss 3.11.122

### 🏟️ Resumable AED refresh

- **New:** **Sources** → **AED Refresh…** offers **Refresh All** for all configured AED channels and **Refresh Pending** for queued work left by an earlier paused or incomplete refresh.
- **New:** AED refresh progress can be cancelled cooperatively, and the progress view identifies the current AED and visited-channel count.
- **New:** The AED refresh completion dialog reports hits, misses, explicit no-event results, still-pending work, per-AED status, and expanded diagnostic counts for work that failed or was not processed.
- **Improvement:** Manual AED refreshes use current sports data and more consistent event matching, including tester refreshes and forced result recalculation.

### 🔄 GUI source synchronization

- **Improvement:** GUI startup now loads saved sources first, then runs eligible **Sync on Start** sources through a deferred sequential queue after the main startup and database or cloud transition work is ready.
- **New:** Selected-source syncs, **Sync All Sources**, startup syncs, and post-save syncs support cooperative cancellation. Cancelling records the active source as cancelled and skips the remaining sources in that batch.
- **Improvement:** Editing an existing source saves settings before optionally prompting **Sync now?**; the prompt is shown only when the changes affect source synchronization.

## 📢 IPTVBoss 3.11.119

### 🏟️ AED fallback chains and multi-event output

- **Improvement:** AED fallback chains now evaluate hours-back, hours-ahead, today-only, and 24-hour tracking windows from one consistent output-time anchor, including fallback and linked-event resolution.
- **Fix:** Custom sports channels can resolve and render multiple upcoming fixtures from configured TXT sources in guide output, previews, and GUI or noGUI refreshes.
- **Fix:** Events outside the configured keep period, stale date-less matches, and fallback cycles are excluded more consistently from generated guide output.

### 🧩 Dummy Guide inventory

- **Fix:** Dummy Guide Inventory usage now follows multi-level AED fallback chains and original/output aliases with cycle protection. Assigned and unused AED totals now reflect the AEDs actually used by layouts.

### ☁️ XC Server and database synchronization

- **Fix:** Queued database reloads now use the coordinator's reserved restore path, report reload warnings, and safely handle unavailable server or logging state during cloud/local synchronization.

## 📢 IPTVBoss 3.11.111 → 3.11.118

### 🎬 XC Server player connections and runtime diagnostics

- **Fix:** XC Server player API requests now use only the validated published response generation, so incomplete replacement generations are not served while reloads, restores, or background synchronization are in progress. Requests use a controlled direct fallback when a cached response is unavailable.
- **Improvement:** XC runtime and database transitions coordinate connection pools, EPG preloading, and serving-runtime handoff more consistently, with clearer degraded-state handling when recovery cannot complete.
- **New:** Add diagnostics for database pool usage, connection acquisition, and restore phase timing to help investigate XC Server connection and reload issues.

### 🛡️ Database restore and XC Server safety

- **Fix:** Local, linked, and cloud database restores now validate the replacement data before cutover, coordinate with active XC Server operations, and automatically roll back to the retained database when reload or post-restore validation fails.
- **Fix:** Restore and reload operations keep the previously published XC responses serving until the replacement database reaches cutover, then invalidate stale responses and publish or rebuild data for the restored database. Conflicting mutations receive clear retry responses.
- **Improvement:** Startup detects unfinished restore work and applies recovery handling before reopening the application. Database transitions also wait for active sports-data writes to finish instead of continuing after a quiescence timeout.
- **Fix:** A failed cloud restore on a running XC Server keeps the existing serving runtime when no database replacement occurred. Queued XC restore and reload workflows retain their coordination reservation while cloud checks complete.

### 🧩 AED matching and Layout Editor

- **Fix:** AED sports matching respects the channel’s configured time regex, so an empty channel-level setting no longer unexpectedly inherits a default and changes the keep-period window behavior.
- **Improvement:** Refreshing AEDs for multiple layout groups batches the EPG programme-card update, reducing repeated UI work and keeping the selected channel preview current after the refresh.

## 📢 IPTVBoss 3.11.110

### 🏟️ Dummy Guide inventory

- **New:** Open **Dummy Guide Inventory** from the **Sources** menu to manage basic dummy channels and AEDs in one table, with usage counts, layout/group locations, sports and leagues, today's event counts, fallback AEDs, and last-updated information.
- **New:** Filter entries by type and used/unused status, or search by EPG ID, original ID, or name. Double-click a row to edit it.
- **Improvement:** Add basic dummies or AEDs, import AEDs, export selected AEDs, and delete selected entries from the inventory. Deletion warns when selected entries are used by layouts.
- **New:** Sources Manager shows Dummy Guide totals for basic dummies, AEDs, assigned and unused AEDs, sports AEDs, today's events, and Custom Sports groups and channels. Select the unused-AED count to open the inventory filtered to unused AEDs.

![Edit Dummy EPG Channels inventory with filters, usage locations, and AED details](<3.11.108/Edit Dummy EPG Channels.png>)

### ☁️ XC Server

- **Fix:** XC Server continues serving requests from the published data while a background noGUI sync runs. Requests are briefly paused only during the final data handoff or other database transitions.

## 📢 IPTVBoss 3.11.96 → 3.11.107

### 🧭 Sources and layouts

- **New:** Sources Manager inventory now separates channel and category totals for **TOTAL**, **LIVE**, **VOD**, and **SERIES**, with added/removed provider counts that open content-specific change lists.
- **Improvement:** Sources Manager inventory, access/expiry, and sync-history sections use a responsive layout and remember their expansion state.
- **New:** Layout Editor group options include **Ignore Empty Group Health Check** for groups that are intentionally empty.
- **Improvement:** Layout Manager health recognizes XC output and uses relevant noGUI synchronization history when reporting output status.
- **Improvement:** Adding a valid M3U or Xtream Codes source with no loaded categories opens category management before the source can be saved.

### 🏟️ AED, EPG, and output

- **Fix:** AED refreshes retry eligible no-match channels after source synchronization and later sports-data refreshes, while preserving valid fallback assignments.
- **Fix:** AED assignments and fallback-chain changes are persisted more reliably, including bulk **Revert to Provider Name** operations.
- **Fix:** AED/XMLTV generation handles no-event, after-event, overnight cutoff, and output-horizon cases more consistently.
- **Fix:** Source synchronization and output preparation wait for committed sports data and database transitions before publishing AED-dependent results.

### ☁️ XC Server and cloud synchronization

- **Fix:** Shared cloud locks, XC Server shutdown, backups, reload coordination, and database transitions are handled more safely, including malformed or stale lock recovery paths.
- **Improvement:** Request diagnostics are quieter, avoid printing raw response bodies, and redact full source URLs from logs.

### 🌐 Networking

- **Improvement:** Large HTTP downloads request gzip/deflate compression and transparently write the decoded response, reducing transfer size and provider throttling for supported endpoints.

## 📢 IPTVBoss 3.11.95

### 🧩 Layout Editor and layout health

- **New:** Filter Layout Editor channel lists by **Missing EPG** and **Missing Logo**, including combined use with channel-name search.
- **New:** Layout Manager channel metrics show missing-logo counts separately for **LIVE**, **VOD**, and **SERIES**, and open Layout Editor focused on the matching channels when selected.
- **New:** Layout Manager attention checks can flag missing live, VOD, or TV logos independently.
- **Fix:** Channel-list filtering and sorting now keep the displayed and editable channel collection in sync; reordering and drag-and-drop importing are locked while a filtered or health-focused list is active.

## 📢 IPTVBoss 3.11.88 → 3.11.94

### 🧭 Layout and source management

- **New:** Layout Manager includes a per-layout health dashboard with status, group and channel inventory, EPG coverage, output state, sync history, and assigned-user counts.
- **New:** Layout Manager metrics and warning cards can open Layout Editor with the related layout content in focus.
- **New:** Layout Manager attention checks can be enabled or disabled independently in **Settings** → **IPTVBoss Settings** → **Layout Manager**.
- **Improvement:** Layout Manager settings are grouped into collapsible **General**, **Output & Sync**, and **Advanced / Custom** sections, with a responsive split layout for smaller windows.
- **New:** Sources Manager separates **IPTV Sources** and **EPG Sources** into tabs and shows health status in source rows and selected-source headers.
- **New:** Source details are grouped into collapsible inventory, access/expiry or output/matching, and sync-history sections. Expansion choices are remembered.
- **Improvement:** Source and EPG lists show the last successful sync and health state, while detail cards expose channel/category counts, provider access, user summaries, mapping options, and output history.

### 🏟️ AED and sports data

- **Fix:** Eligible AED sports channels with no match are retried after a successful source synchronization as well as after a later sports-data refresh.
- **Fix:** Startup source synchronization and XC response preparation wait for committed sports data and the active database transition before publishing or saving AED-dependent results.

### ☁️ Cloud synchronization

- **Fix:** Shared cloud lock updates use a dedicated provider upload path, so heartbeat/lease writes do not trigger foreground output-link or progress side effects. Dropbox and Google Drive lock updates now report failures explicitly.

## 📢 IPTVBoss 3.11.87

### 🧩 Layout Editor

- **New:** Display the full programme preview inline below the previous, current, and next programme cards. Select a card to inspect its artwork, title, time, and description.
- **New:** Configure full-preview overlays, inline preview, and preview size from the Layout Editor settings.
- **Improvement:** Channel naming options now support the universal-name **Ignore Name Changes** control, including applicable multi-channel selections and mixed values.

### 🏟️ AED and EPG

- **New:** Configure the signing-off overnight cutoff hour in AED Defaults and in individual AED/advanced dummy channel settings.
- **Improvement:** AED refreshes are coordinated so dependent event and sports data is available before eligible channels are updated.
- **Fix:** No-event and after-event output, signing-off behavior, EPG browser viewing, and late-arriving sports matches are handled more consistently.

### ☁️ XC Server and synchronization

- **New:** Configure the XC Server listener port through the server settings, `-xc-port`, or `IPTVBOSS_XC_PORT`.
- **Improvement:** Cloud-provider locking, backup publication, reload notifications, cache generation, and database transitions are coordinated more safely across paired installations.

## 📢 IPTVBoss 3.11.79 → 3.11.85

Here’s what changed since 3.11.78:

### 🧩 Layouts

- **New:** Enable **Remove Empty Layout Groups After Source Sync** per layout. After a successful source sync, groups with no layout channels can be removed automatically; groups that still contain channels are kept.
- **New:** Choose how each layout channel gets its name: **USE PROVIDER NAME**, **USE UNIVERSAL NAME**, or **USE LAYOUT NAME**.
- **New:** **USE LAYOUT NAME** stores a custom channel name for one layout without changing the shared source channel name in other layouts.
- **Fix:** Layout-channel ID collisions are recovered automatically when channels are imported or copied.

### ☁️ XC Server and cloud sync

- **Fix:** GUI unpairing now removes the local pairing even when XC Server is temporarily unreachable, while clearly reporting when server-side revocation still needs to complete.
- **New:** Bootstrap recovery can distinguish between keeping the current pairing, unpairing for a later re-pair, and performing a full server reset.
- **New:** XC output uses exact response variants with generation-aware publication and direct serving fallback. This reduces rebuild memory and file-work while preserving authorization-specific responses.
- **Fix:** Rebuilds and database transitions no longer publish incomplete or empty XC responses, and stale generations remain available until a replacement is ready.
- **Fix:** XC Server reload notifications are sent only after the required cloud backup has completed successfully, reducing unnecessary reload attempts.
- **Improvement:** XMLTV output can serve the compressed guide when the client advertises gzip support.

### 🏟️ Sports and EPG

- **Fix:** Sports channels, including ESPN+ matches whose event data arrives late, can retry eligible no-match assignments after a later sports-data refresh.
- **Fix:** Layout-specific channel names are now used consistently in playlist, guide, player, sorting, and preview output.

If you run into an issue after updating, include the exact IPTVBoss version, operating system, reproduction steps, and sanitized logs when asking in [Discord](https://discord.gg/s3kpjP8EgR) or opening a [support ticket](https://members.bosstees.net/).
