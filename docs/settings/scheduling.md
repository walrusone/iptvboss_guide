# Sync Schedule

<span class="pro-badge">PRO</span> [See Free vs Pro](../getting-started/free-vs-pro.md).

The native **Sync Schedule** editor can run selected source synchronization, EPG synchronization, and output actions at configured times.

## Create a schedule

1. Open **Settings**.
2. Select **Sync Schedule**.
3. Select **Add**.
4. Enter a **Schedule Name**.
5. Add one or more **Trigger Times**.
6. Select the actions to run:
   - **Sync Sources**
   - **Sync EPGs**
   - **Output M3U**
   - **Output XML**
7. Select the sources and EPGs that the schedule should process.
8. Leave **Enabled** selected when the schedule should run automatically.
9. Select **Save**.

![Syncing Schedule](../assets/images/settings-syncing-schedule.png)

![Add Sync Schedule](../assets/images/settings-syncing-schedule-add.png)

## Apply the system schedule

On supported desktop installations, enable **Enable System Scheduler** and select **Apply System Schedule**. This transfers the saved IPTVBoss schedule to the operating system scheduler.

Use **Run Selected** to test one schedule immediately. Use **Refresh** to reload the schedule table and recent run history.

## Scheduling with XC database sync

In **3.12.39 and later**, when **XC Server** is your database sync provider, the server runs scheduled syncs. The desktop skips scheduled launches to prevent both installations from writing to the same database.

1. If **System Scheduler Enabled** appears at startup, choose **Disable System Scheduler**. This removes the local IPTVBoss task and keeps your saved schedules available on XC Server.
2. Check the enabled schedules and trigger times in [Server Console](../server/console/settings.md#current-schedules).
3. If IPTVBoss cannot verify removal, check operating-system scheduler permissions and try again in **Sync Schedules**.

**Keep Enabled** leaves the local task installed. Scheduled desktop runs still skip while XC database sync is enabled. If you maintain your own scripts, see [scheduled and manual NoGUI runs](automation.md#scheduled-and-manual-nogui-runs).

## Review schedule history

The schedule table shows status and recent start/completion information. Select a schedule to filter its recent run history.

When a run fails:

1. Note the schedule name and start time.
2. Review the run status and failed action.
3. Open [Logs and Diagnostics](../troubleshooting/logs.md).
4. Confirm that the source or EPG can synchronize manually before changing the schedule.

!!! warning
    Do not create overlapping schedules that write to the same database at the same time. Choose one authoritative scheduler for a given installation.

For operating-system tasks, see [External noGUI Scheduling](automation.md). For an always-on XC Server, use [Server Console schedules](../server/console/settings.md#current-schedules). Compare the methods in [Choose a Scheduling Method](sync-overview.md).
