# Advanced EPG Dummies

<span class="pro-badge">PRO</span> [See Free vs Pro](../getting-started/free-vs-pro.md).

Advanced EPG Dummies (AEDs) turn a channel name into an event-aware channel. An AED can identify the event, extract useful values from the provider name, format the output name and description, and select a suitable logo.

AEDs are especially useful for sports channels whose event names change throughout the day. They can also be used for other provider channels that follow a predictable naming pattern.

!!! warning
    AED results depend on the source naming pattern and the available event data. Test an AED against several real channel names before applying it to a large group.

For field syntax, open [AED Templates and Regex](aed-reference.md). For testing, refresh, AI assistance, and bulk changes, use [Manage and Refresh AEDs](aed-maintenance.md).

If numbered provider channels need fixture text for matching, see [TXT Fixture Names for AEDs](../setup/custom-sports-channel-names.md).

## Open the AED editor

1. Open the **Sources** menu.
2. Select **AED Editor**.
3. Choose an existing AED or create a new definition.
4. Configure the matching, output, and logo fields.
5. Use the tester before saving or refreshing assigned channels.

The related **AED Bulk Updater** can apply a change to multiple existing AEDs. Import and export tools are available from the same Sources menu where supported by the account and release.

![NHL AED with Use sport event durations enabled under Event Duration](../assets/images/sources/aed-editor.png)

To use [sport event durations](#sport-event-durations) for this AED, select **Use sport event durations** under **Event Duration** and save.

The AED editor's timing controls include **Signing Off Length (hrs)** and **Cutoff Hour**. The cutoff hour is a 24-hour value from `0` through `23` and controls the overnight boundary used when signing-off output is written.

## Manage AEDs in the Dummy Guide inventory

In **3.11.108 and later**, open **Sources** → **Dummy Guide Inventory** to find AEDs, check which layouts and groups use them, and review their sports/leagues, event counts, fallback AEDs, and last-updated information. Filter **Type** to **AED** or **Sports AED**, then use **Usage** or search to narrow the list. Double-click an AED to edit it, or select **Add AED** to create one.

The inventory also supports importing, exporting selected AEDs, and deleting selected entries. See [Dummy Guide inventory](../setup/dummy-guides.md) for the screenshot, controls, and deletion guidance.

## League Based and Regex Based AEDs

AEDs can be used in two main ways. Choose the approach that matches the data available from your EPG source.

| AED approach | How it works | Best suited for |
| --- | --- | --- |
| **League Based** | Matches a channel to sports and league event data, then uses the matching event to populate teams, league, venue, time, logos, and other placeholders. | Sports channels whose names identify a league or sport and whose events are available in the sports data. |
| **Regex Based** | Reads the provider channel name and uses regular expressions to extract the title, date, time, or other values. | Non-sports channels, custom event feeds, or providers whose event details are not available in the sports data. |

League Based AEDs can also use regex. **Title Regex** can provide additional `{title}` fields, while **Date Regex** and **Time Regex** can extract event dates and times from provider names. Supplying date and time regex is recommended when those values are present in the channel name because it can speed up AED event matching and processing.

Regex Based AEDs do not need a league match to create an output channel name. They rely on the provider naming pattern, so similar channel names and representative test samples are especially important.

## Other Sports AEDs

In **3.12.25 and later**, League Based AEDs can use Other Sports listings from the sports dataset as well as team fixtures:

| Listing | Matching input examples |
| --- | --- |
| Tennis singles and doubles | Player names, both doubles partnerships, or tournament sessions (3.12.27+) |
| Fight cards, bouts, and segments | Card name, fighters, or a segment such as Prelims |
| Race weekends and sessions | Event name or a session such as Qualifying |
| Driver cameras | Driver name or car number with session context |

Select the relevant sports and leagues, configure the name-matching options, and test representative provider names or [TXT fixture names](../setup/custom-sports-channel-names.md). Available coverage depends on the current sports dataset; selecting a sport cannot create missing listings.

The delimiter field is labelled **Team / Participant Delimiter (Optional)**. Other Sports matching uses players, fighters, drivers, and session names; team-location matching does not apply. Unambiguous player or driver channels can follow their matching schedules within the configured output window, rather than showing only one fixture. Stale or withdrawn listings are excluded from matching.

In **3.12.27 and later**, tennis channels can also match a tournament session without naming players. Use tournament, round, and singles/doubles hints, then check the configured match and output windows. See [Match tennis tournament sessions](aed-maintenance.md#match-tennis-tournament-sessions) for examples and limits.

For doubles abbreviations and ambiguous names, see [Test Other Sports matching](aed-maintenance.md#test-other-sports-matching). Use [Other Sports output placeholders](aed-reference.md#other-sports-output) to display listing details without relying on team-only fields.

## How an AED is evaluated

The exact steps depend on the AED approach, but an AED normally combines three jobs:

1. **Match the provider channel.** A League Based AED uses its sport and league settings; a Regex Based AED uses Channel Name Regex.
2. **Extract event values.** Sports event data and regex fields populate placeholders such as `{title}`, `{team1}`, and `{league}`.
3. **Format the result.** Output fields use placeholders to produce the channel name, event title, description, and logo URL.

If no event is active, the channel can fall back to its provider name or to the AED's no-event behavior, depending on the configuration. If event data was not available when the source synchronized, IPTVBoss can retry eligible no-match sports assignments after a successful source synchronization or during a later sports-data refresh. The retry uses the committed sports dataset. In **3.12.30 and later**, refresh re-evaluates stored **No Event** assignments so incorrect earlier rejections can resume matching; legitimate provider no-event markers remain blocked. See [Name priority and no-event results](aed-maintenance.md#name-priority-and-no-event-results).

Before a startup source sync or output operation that depends on sports data, IPTVBoss waits for the sports dataset to be ready. If a database transition is still in progress, the source sync or XC response preparation is deferred until the active database and sports data agree. This prevents a temporary startup state from being saved as a default no-event result.

## AED database integrity repair

See [AED Troubleshooting](../troubleshooting/aed.md#aed-database-integrity-repair) if startup reports an assignment integrity repair.

## Output timing and signing off

Use **AED Defaults** to set reusable timing values for new or inherited AED configurations. The defaults include event duration, the window for including ended events, signing-off length, and **Signing Off Overnight Cutoff Hour (0-23)**.

![AED Defaults with the Sport Event Durations button and the Use sport event durations checkbox under Output Timing](../assets/images/settings-aed-defaults.png)

An individual AED or advanced dummy channel can override inherited values. Use the channel-level controls when one event feed needs different signing-off behavior from the general defaults. Keep the cutoff between `0` and `23`; the default installation value is `4`.

### Sport event durations

In **3.12.37 and later**, a single AED can allow 6 hours for a full MMA card and 2 hours 30 minutes for a soccer match. **Use sport event durations** is off by default. You can enable it and use the built-in estimates without editing any durations.

1. Open **AED Defaults**. Under **Output Timing**, select **Use sport event durations** for new AEDs. For existing AEDs, enable it in the [AED editor](#open-the-aed-editor) or use [Bulk Update AEDs](aed-maintenance.md#aed-bulk-updater).
2. Select **Sport Event Durations** to review the shared settings. Each sport shows its current duration. **Use AED duration** means each AED supplies its own **Event Duration**.
3. To change a sport, select its row and type **Hours** and **Minutes**. Use **Tab** to move between fields and **Enter** or **Set Duration** to apply. You can also use the arrows. Enter a total of 1 minute to 24 hours, with minutes from 0 to 59.
4. Add any exceptions below, then select **OK** in both dialogs to save. [Test and refresh](aed-maintenance.md#test-and-refresh-an-aed) the affected channels.

![Sport Event Durations with Cricket selected, current durations, and buttons to add league and event-type overrides](../assets/images/settings-sport-event-durations.png)

| Sport | Built-in duration |
| --- | --- |
| Soccer | 2 h 30 min |
| Basketball, baseball, hockey, tennis | 3 h |
| American football | 4 h |
| MMA and boxing (full cards) | 6 h |
| Other sports | Use AED duration |

#### Add a league or event-type override

Only the rules you add appear beneath each sport. Each **Add** button is available when there are at least two supported choices of that kind and at least one is still unused.

- **For a league**, select the sport and choose **Add League Override**. Search for a league in that sport, select it, type the duration, and choose **Add**.
- **For an event type**, select the sport or a league row you added, then choose **Add Event-Type Override**. Select the type, enter the duration, and choose **Add**. Pressing **Enter** in a duration field also adds the rule.

Available types depend on the sport and league. They include fight cards, individual bouts, main cards, prelims, early prelims, race weekends, race sessions and driver cameras. IPTVBoss uses the event details supplied by the schedule. A word such as “Prelims” in the channel name alone cannot trigger a rule.

To edit a rule, select its row and use **Set Duration**. **Remove Override** deletes the selected rule. Removing a league also deletes its event-type rules. **Restore Default** resets the selected sport's duration and keeps its exceptions. **Restore All Defaults** clears all custom durations and exceptions.

#### Which duration applies?

A supplied end time later than the start takes priority, even for events longer than 24 hours. Otherwise, IPTVBoss uses the first matching rule in this order.

1. Event type for the league
2. Event type for the sport
3. League duration
4. Sport duration, including the built-in estimate
5. The AED's **Event Duration**

Within a league or sport, a specific segment or race session takes priority over its general type. Individual bouts and fight segments skip the league and sport full-card estimates. Without a supplied end time or matching event-type rule, they use **Event Duration**.

For example, set UFC to 6 hours and MMA prelims to 2 hours. UFC prelims get 2 hours. Add a 90-minute **Prelims** rule under UFC and only UFC prelims change to 90 minutes.

For **ESPN+**, IPTVBoss uses the broadcast start and any valid broadcast end time. When an estimate is needed, it uses the mapped league or sport and any known event type from the linked listing. If no rule or sport estimate applies, it uses **Event Duration**.

The preview and XML guide both shorten a programme if the next event on that channel starts sooner. For example, a soccer match starting at 18:00 with the built-in estimate would end at 20:30. If the next event starts at 20:00, the guide ends the match at 20:00.

AED exports preserve each AED's checkbox. Include the defaults when transferring custom sport durations and league or event-type overrides to another installation. Older AED files without the checkbox import with it off.

## Reference and maintenance

| Task or field | Instructions |
| --- | --- |
| <span id="output-placeholders"></span>Output placeholders | [Output placeholders](aed-reference.md#output-placeholders) |
| <span id="conditional-output"></span>Conditional output | [Conditional output](aed-reference.md#conditional-output) |
| <span id="sports-logos"></span>Sports logos | [Sports logos](aed-reference.md#sports-logos) |
| <span id="regex-fields"></span>Regex fields | [Regex fields](aed-reference.md#regex-fields) |
| <span id="channel-name-regex"></span>Channel Name Regex | [Channel Name Regex](aed-reference.md#channel-name-regex) |
| <span id="title-regex"></span>Title Regex | [Title Regex](aed-reference.md#title-regex) |
| <span id="time-regex"></span>Time Regex | [Time Regex](aed-reference.md#time-regex) |
| <span id="time-and-date-formats"></span>Time and date formats | [Time and date formats](aed-reference.md#time-and-date-formats) |
| <span id="test-and-refresh-an-aed"></span>Test and refresh an AED | [Test and refresh an AED](aed-maintenance.md#test-and-refresh-an-aed) |
| <span id="refresh-aed-results"></span>Refresh AED results | [Refresh AED results](aed-maintenance.md#refresh-aed-results) |
| <span id="related-tools"></span>Related tools | [Related tools](aed-maintenance.md#related-tools) |
| <span id="ai-regex-suggestions"></span>AI Regex Suggestions | [AI Regex Suggestions](aed-maintenance.md#ai-regex-suggestions) |
| <span id="aed-bulk-updater"></span>AED Bulk Updater | [AED Bulk Updater](aed-maintenance.md#aed-bulk-updater) |
