# External noGUI Scheduling

<span class="pro-badge">PRO</span> [Sync Schedule](scheduling.md) is the standard Pro workflow; see [Free vs Pro](../getting-started/free-vs-pro.md). Non-Pro users can use an operating-system scheduler to run IPTVBoss noGUI synchronization. The examples below use the confirmed default commands.

!!! warning
    IPTVBoss must be closed before a noGUI run starts. Do not run the desktop application and noGUI synchronization against the same database at the same time.

## Scheduled and manual NoGUI runs

In **3.12.39 and later**, IPTVBoss adds `-scheduledSync` to system tasks it creates. For your own scheduled tasks, add it after `-nogui` in the examples below.

When the desktop uses **XC Server** for database sync, it skips launches marked `-scheduledSync`. Older commands using only `-nogui` also skip if IPTVBoss detects an installed system schedule or a saved schedule is due. [Check the server schedule](scheduling.md#scheduling-with-xc-database-sync) before troubleshooting a skipped run.

For a one-time manual run, close the desktop application and use `iptvboss -nogui -manualSync` (on macOS, use the executable path below). This bypasses schedule detection. Keep `-manualSync` out of recurring tasks.

## Windows Task Scheduler

1. Close IPTVBoss.
2. Open **Task Scheduler** in Windows.
3. Create a new task named `Boss Sync`.
4. Under **Triggers**, add the times when synchronization should run.
5. Under **Actions**, select **New**.
6. Set **Start a program** as the action.
7. Set **Program/script** to:

   ```text
   C:\Windows\System32\cmd.exe
   ```

8. Set **Add arguments** to:

   ```text
   /C IPTVBoss -noGUI
   ```

9. Under **Conditions**, enable **Wake the computer to run this task** if the computer may be asleep at the scheduled time.
10. Under **Settings**, enable **Allow task to be run on demand**.
11. Enable the option to stop the task if it runs longer than **4 hours**.
12. Enable the option to force the task to close if it does not end when requested.
13. Save the task.

### Test the task

1. Make sure the normal IPTVBoss desktop application is closed.
2. In Task Scheduler, select **Boss Sync**.
3. Choose **Run**.
4. Check Task Manager after a short delay. IPTVBoss should appear while the noGUI process is running.
5. Review the IPTVBoss logs and confirm that source and EPG synchronization completed.

If the task cannot find IPTVBoss, use the full path to the installed executable in the action or configure the task's **Start in** directory to the IPTVBoss installation directory.

## Linux cron

1. Close IPTVBoss.
2. Open the user crontab:

   ```bash
   crontab -e
   ```

3. Add an entry using the desired minute and hour. For a 03:00 run:

   ```cron
   0 3 * * * iptvboss -nogui
   ```

4. Replace `iptvboss` with the full executable path when it is not on `PATH`.
5. Save the crontab.
6. Test the command manually, then review the IPTVBoss logs after the first scheduled run.

## macOS cron

1. Close IPTVBoss.
2. Open the user crontab:

   ```bash
   crontab -e
   ```

3. Add an entry using the desired minute and hour. For a 03:00 run with the default application path:

   ```cron
   0 3 * * * /Applications/IPTVBoss.app/Contents/MacOS/IPTVBoss -nogui
   ```

4. Replace the application path when IPTVBoss is installed elsewhere.
5. Save the crontab.
6. Test the command manually, then review the IPTVBoss logs after the first scheduled run.

The native scheduler may manage these entries automatically when Pro access is enabled. Avoid manually adding a second cron entry for the same schedule.

## Source cleanup during NoGUI sync

Successful M3U and XC NoGUI syncs apply the source's [removed-channel retention settings](../setup/playlists.md#automatically-clear-removed-channels) and [stale source-group cleanup](../setup/playlists.md#automatically-remove-stale-source-groups). Version **3.12.25** fixes removed-channel classification and cleanup during headless runs, with removals preserved after database reload. Failed or cancelled syncs do not run this cleanup stage.

## Automatic NoGUI user checks

During a standalone NoGUI synchronization, IPTVBoss can refresh provider metadata for enabled user credentials that are at risk of being stale. This includes credentials with an unknown expiry or an expiry within the configured **Days Before Expiry** notice window. The check supports Xtream Codes sources and password-backed M3U sources with an XC URL.

Each credential is checked at most once every 24 hours for the same connection details. Changing the source connection or the credential resets that connection-specific limit. Automatic checks are also paced per provider host, and a provider rate-limit response defers the remaining checks for that host until a later run.

To opt out for one source, edit the M3U or Xtream Codes source and enable **Disable NoGUI user checks**. In **3.12.30 and later**, the option affects both standalone NoGUI checks and the XC Server automatic credential worker. It does not disable source synchronization or manual credential refresh.

The source option is useful when a provider does not support account-information requests, or when the provider has strict limits. Leave it disabled when IPTVBoss should maintain cached credentials and expiry values automatically.

Checks use the user's alternate provider URL when configured. An unchanged expiry counts as a confirmed result. Failed, rate-limited, or invalid responses retain saved values; missing expiry retains the previous expiry while updating the supplied connection limit. A rejected login marks expiry and connection limit as unknown. To check a renewal immediately, use [Refresh Credentials](../layouts/users.md#refresh-provider-expiry) on desktop or [Refresh expiry](../server/console/users.md#refresh-provider-expiry) in the console.

In **3.12.30 and later**, XC Server uses its own [automatic provider credential checks](../server/console/users.md#automatic-provider-credential-checks), independent of source synchronization. Internal server NoGUI runs do not repeat those provider checks. The server uses a fixed seven-day near-expiry window; standalone NoGUI checks retain the configured **Days Before Expiry** window. Failed or still-expired credentials are no longer permanently excluded from later checks.

For Pro installations, both standalone NoGUI runs and internal XC Server syncs check credential-expiry notifications using the configured email settings. Notices can use saved expiry information when a provider refresh is not due. Failed email sends are reported and remain eligible for a later retry.

Use [Email Notifications](email.md) to configure credential-expiry notices.

## NoGUI status and cancellation

The desktop NoGUI menu distinguishes **NoGUI active**, **NoGUI cancellation requested**, and states needing attention. Open the menu to read the status detail or choose **Cancel NoGUI**. The server console also reports cancellation progress and reasons needing attention.

Cancellation is a request to stop safely. Wait for the stopped state before starting another operation. If stopping cannot be confirmed within 25 seconds, the marker and cancellation request remain in place. The desktop displays a warning and restores **Cancel NoGUI**; the console reports that cancellation needs attention. Review the status detail and logs to identify the process still running.

### Interrupted runs and stale markers

On a later launch, IPTVBoss can recover a stale marker for either standalone NoGUI or an internal XC Server sync when it can verify that the local owner has exited or its process ID has been reused. The log identifies the interrupted run and recovery reason. Recovery permits another run; it does not resume the interrupted work or report it as successful.

**NoGUI status needs attention** means the marker's owner could not be verified. Read the accompanying reason and check whether the previous process is still running. Legacy, malformed, unsupported, or foreign-host markers require manual investigation. Replacing a container with one that has a different hostname can cause this condition; a local process check cannot prove the previous container stopped.

Do not remove a marker while its owner may still be running. The `db/nogui-marker.guard` file coordinates marker access; its presence does not mean a sync is active, and deleting it does not safely unlock NoGUI.
