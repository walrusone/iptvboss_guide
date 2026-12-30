# Release Highlights

This summary groups the recent changes documented in the [build-by-build changelog](changelog.md). For an existing installation, start with [Update from 3.11.16](getting-started/update-from-3.11.16.md). Stable downloads are available from [iptvboss-release](https://github.com/walrusone/iptvboss-release/releases/latest).

## New in 3.12.39

- [Test a sample channel name](features/aed-maintenance.md#test-a-sample-channel-name) while waiting for a provider to list a fixture. Clear the sample to compare the preview with the actual channel.
- If you sync your database through XC Server, [disable the desktop scheduler](settings/scheduling.md#scheduling-with-xc-database-sync) and check the server’s schedule times.
- If startup reports an older local revision, [review both copies](server/troubleshooting.md#restore-the-server-copy) before replacing the local database. Unpublished edits remain in local backups only.

## New in 3.12.38

- If a player reports **Expired**, [check the expiry for that layout](layouts/users.md#xc-account-expiry). XC Server now reports the account status using the same date it sends to players.

## New in 3.12.37

- Set [sport event durations](features/aed.md#sport-event-durations) for feeds that carry several sports. Enable the option on the AED, then [add exceptions](features/aed.md#add-a-league-or-event-type-override) for leagues or event types such as UFC prelims. ESPN+ broadcasts can use the same rules when mapped.
- Check [dated sports matches](features/aed-reference.md#match-a-dated-sports-channel) in the tester if a channel used to show games from the wrong day. Review the source timezone and match window before refreshing.
- Find outdated guide assignments with [Missing EPG](setup/channel-mapping.md#review-missing-mappings). If a built-in guide fails to refresh, [check the sync log](setup/epg-sources.md#troubleshoot-a-built-in-epg-sync) before remapping.
- [Renew Dropbox access](settings/cloud-providers.md#reauthorize-dropbox) and check which links need replacing after an account switch. For license errors, follow the [Pro verification steps](settings/pro.md#troubleshoot-license-verification).
- Review [XC account expiry](layouts/users.md#xc-account-expiry) for layouts that combine dated subscriptions with custom sources or other credentials of unknown expiry.

## New in 3.12.36

- Configure [live fallback](features/aed-maintenance.md#match-live-channels-without-a-date-or-time) for sports channels that replace their date or time with a live label. Test the keyword and Event Duration before refreshing assigned channels.
- Enable [Ranked Teams](features/custom-sports.md#sports-sort-order) to prioritize matchups involving a top-25 team while preserving favourite classification.
- Include [fight-card and segment matchups](features/aed-reference.md#fight-card-descriptions) in AED descriptions with `{matchups}` or `{summary}`, and review the corrected [team-based matchup artwork](features/aed-reference.md#sports-logos).
- Preview [SVG logos](layouts/layout-editor.md#svg-logo-previews) and export [M3U names containing line breaks](setup/output.md#m3u-names-and-line-breaks) as valid single-line metadata.
- Understand [temporary XC Server programme or catalogue unavailability](server/troubleshooting.md#temporary-programme-or-catalogue-unavailability) during database replacement or heavy catalogue activity.

## New in 3.12.30

- Review [AED name priority and no-event recovery](features/aed-maintenance.md#name-priority-and-no-event-results): unmatched preferred names allow the alternate name to be tried, and incorrect stored no-event results are re-evaluated. Closing an unchanged, saved AED no longer queues a duplicate refresh.
- Generate [XC catch-up metadata in M3U output](setup/output.md#catch-up-from-xc-sources) for eligible provider live channels.
- Understand [automatic XC Server credential checks](server/console/users.md#automatic-provider-credential-checks), including daily or weekly checks, provider pacing, and the source opt-out.
- Review [publication before server sync](server/console/settings.md#before-a-server-sync-starts) and [server database preservation at startup](server/troubleshooting.md#server-database-is-preserved-at-startup). Logs now identify why a server sync launch was rejected.

## New in 3.12.27

- Match [tennis tournament sessions](features/aed-maintenance.md#match-tennis-tournament-sessions) by tournament, round, and draw without player names, within the configured AED windows.
- Use the new `{draw}` placeholder, readable fight-segment names, and restored numbered title captures in [Other Sports output](features/aed-reference.md#other-sports-output).

## New in 3.12.25

- Configure [Other Sports AEDs](features/aed.md#other-sports-aeds) for tennis, fight cards and bouts, racing sessions, and driver cameras. Review [participant and doubles matching](features/aed-maintenance.md#test-other-sports-matching), including abbreviation settings.
- Add [team ranks](features/aed-reference.md#team-ranks) and [Other Sports details](features/aed-reference.md#other-sports-output) to AED output using optional placeholders.
- Review [TXT regex fallback output names](setup/custom-sports-channel-names.md#regex-fallback-output-names), which now survive cleared temporary lookup data.
- Review [removed-channel cleanup](setup/playlists.md#automatically-clear-removed-channels) for M3U/XC sources, including successful NoGUI syncs and persistent removals.
- For community GUI containers, follow the [Docker update prompt introduced in 3.12.24](getting-started/updating.md#update-a-community-docker-gui-container).

## New in 3.12.23

- Follow the [3.12.22 upgrade guidance](getting-started/updating.md#upgrading-to-31222-or-later) for persistent XC stream IDs: update both desktop and server before database sync, and refresh playlists in players affected by oversized IDs.
- Review [switching from XC Server to Dropbox or Google Drive](settings/backups.md#switch-from-xc-server-to-dropbox-or-google-drive), including editing ownership and failed handoffs.
- XC unlinking preserves a verified local backup and clears stale editing restrictions. Switching cloud providers after unlinking and exiting with a local backup no longer depend on the former server. See the [3.12.23 changelog](changelog.md) for recovery fixes.
- Numbered short team names such as `Wigan (1)` remain eligible for [AED matching](features/aed-maintenance.md#test-and-refresh-an-aed).
- Full-layout [M3U output](setup/output.md#user-output-order) generates the default user's playlist first, even if that user has been renamed.

## New in 3.12.18

- Configure [Stream Priority](layouts/stream-priority.md) at layout, group, or channel level so compatible players can rank preferred live streams in search and event channel lists. Use `0`–`9`, **Inherit**, and the **Effective** indicator, with bulk editing for channels.
- Control both priority editing controls and M3U/XC metadata through **Enable Stream Priority** in [Output & Links](settings/application.md#stream-priority). It defaults to enabled and preserves saved values when turned off.

## New in 3.12.17

- Follow the [startup update prompt](getting-started/updating.md#use-the-startup-update-prompt) to install or defer an update, use the manual download route, or recover an incomplete update.
- Understand [AED retries and fallback matching](features/aed-maintenance.md#test-and-refresh-an-aed) across the full configured window, including when the sports dataset has not changed.
- Review [XC shutdown publication and next startup](server/gui-settings.md#shutdown-publication-and-next-startup), including local-backup exit and reconciliation recovery.
- Configure [automatic server backup checks](server/gui-settings.md#output-links-security-and-operations); `0` disables them.
- Review [expiry email notifications](settings/email.md#verify-notifications) during standalone NoGUI and internal XC Server syncs. See the [3.12.17 changelog](changelog.md) for notification and database reliability fixes.

## New in 3.12.10

- Understand [default-user recovery and protection](layouts/users.md#default-user-recovery-and-protection): missing user ID 1 is rebuilt from configured sources, and desktop, console, and API actions prevent its deletion. Review recovered login details before reconnecting players.
- See the [build changelog](changelog.md) for the latest user-recovery and credential-assignment fixes.

## New in 3.12.8

- Choose a separate retention period for [automatic stale source-group cleanup](setup/playlists.md#automatically-remove-stale-source-groups) in M3U and XC sources; the option defaults off.

- Set up [XC Player Pairing (Beta)](server/console/player-pairings.md) to hand a compatible player its assigned XC layouts using a single-use code.
- Publish a per-user M3U configuration URL through [Boss Player Output (Beta)](setup/boss-player-output.md). Both player features require Pro and a compatible beta player.
- Exclude intentional missing mappings, missing logos, or empty groups through [group health check options](layouts/layout-editor.md#group-health-check-options).
- Choose when to [load external EPG programmes for preview](setup/epg-sources.md#control-external-programme-preview-loading), and resolve [missing-cache output warnings](setup/output.md#epg-sources-that-require-synchronization).
- Understand [AED tester matches outside the output window](features/aed-maintenance.md#understand-matches-outside-the-output-window). See the [3.12.8 changelog](changelog.md) for AED, dummy-guide, editor, and runtime fixes.

## Sources and layouts

- Review source inventory and synchronization history in [Sources Manager](setup/sources-manager.md).
- Filter [playlist categories](setup/playlist-categories.md) by active, disabled, and stale status.
- Use [layout health](layouts/layout-manager.md#read-layout-health) and missing-content filters to find unmapped channels, missing logos, and empty groups.
- Choose provider, universal, or layout-specific [channel names](layouts/layout-editor.md#choose-the-channel-name-source).
- Share groups through [linked layouts](layouts/linked-groups.md) and review [automatic empty-group cleanup](layouts/layout-manager.md#remove-empty-groups-after-source-sync).

## EPG and sports

- Find dummy guides and AED usage in [Dummy Guides and Inventory](setup/dummy-guides.md).
- Test and resume AED refreshes through [Manage and Refresh AEDs](features/aed-maintenance.md).
- Configure sports exclusions, favourites, sorting, and numbered presentation in [Custom Sports Groups](features/custom-sports.md).
- Use [TXT fixture names](setup/custom-sports-channel-names.md) as matching input, and control rendered names through [AED templates](features/aed-reference.md).

## Automation and server workflows

- Refresh provider expiry from [Desktop Output Users](layouts/users.md#refresh-provider-expiry) or [XC Server Users](server/console/users.md#refresh-provider-expiry), and review how [XC account expiry](layouts/users.md#xc-account-expiry) follows each layout.
- Understand [NoGUI cancellation status and interrupted-run recovery](settings/automation.md#nogui-status-and-cancellation).
- Review [NoGUI credential checks](settings/automation.md#automatic-nogui-user-checks) and the per-source opt-out.
- Choose between [desktop, external, and server scheduling](settings/sync-overview.md).
- Follow [First XC Server Connection](server/first-connection.md) for the server workflow, including pairing, users, and player verification.
- Manage layout-specific XC passwords in [Desktop Output Users](layouts/users.md#xc-passwords-and-activity) or [XC Server Users](server/console/users.md).
- Use [API Keys](server/console/api.md) and [API documentation](server/console/swagger.md) for external automation.

## Before updating

Preserve a [database backup](settings/backups.md), follow the [update procedure](getting-started/updating.md), and verify sources, layouts, and output afterward. Consult the [changelog](changelog.md) for fixes tied to a specific build.
