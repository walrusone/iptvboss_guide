# AED Templates and Regex

<span class="pro-badge">PRO</span> [See Free vs Pro](../getting-started/free-vs-pro.md).

Start with [Advanced EPG Dummies](aed.md) to choose an AED approach. Use this reference while configuring output fields, then [test and refresh the results](aed-maintenance.md#test-and-refresh-an-aed).

## Output placeholders

Use these placeholders in AED output fields. A value may be empty when the source or event does not provide it.

| Placeholder | Meaning |
| --- | --- |
| `{title}` | Full event title and the first title-regex capture group |
| `{title2}`–`{title10}` | Additional title-regex capture groups |
| `{team1}`, `{team2}` | Home and away team names, or participant sides for Other Sports matches |
| `{team1short}`, `{team2short}` | Short home and away team names |
| `{team1abbr}`, `{team2abbr}` | Team abbreviations |
| `{team1record}`, `{team2record}` | Team records, such as `12-3` |
| `{team1rank}`, `{team2rank}` | Supplied team ranks from 1 to 25; empty when unavailable or outside that range |
| `{team1nick}`, `{team2nick}` | Team nicknames or mascots |
| `{team1loc}`, `{team2loc}` | Team city or location |
| `{prefix}` | Custom Sports group presentation name and number, such as `ESPN+ 001` (Channel Name Regex only) |
| `{league}` | League Display Name, falling back to Name when Display Name is empty or null |
| `{leagueabbr}` | League abbreviation |
| `{leagueshort}` | Short league name |
| `{arena}`, `{city}`, `{state}` | Venue and location information |
| `{time}` | Event start time |
| `{countdown}` | Countdown such as `5 hours 30 minutes` |
| `{Countdown}` | Sentence-case countdown |
| `{livetag}` | Live-event indicator tag |
| `{newline}` | A line break in output text |
| `{summary}` | AI-generated event preview, or supplied Other Sports summary with title fallback |
| `{predictor}` | Matchup prediction, when available |
| `{oddsml}` | Moneyline odds, when available |

`{title1}` normally aliases `{title}`; Other Sports listings use the capture behavior described [below](#other-sports-output). In Sports AEDs and Title Regex, `{title}` is the event title, so additional regex groups begin at `{title2}`. In a Simple Regex Dummy, capture group 1 maps to `{title}` and group 2 maps to `{title2}`.

### Team ranks

In **3.12.25 and later**, use conditional formatting to include a rank and its punctuation only when supplied:

```text
{if#{team1rank} endif}{team1} vs. {if#{team2rank} endif}{team2}
```

This can produce `#4 Alabama vs. #18 Tennessee`, or `Alabama vs. Tennessee` when neither rank is available. Ranks outside `1`–`25` also render empty. These are team ranks, not tennis seeds or participant rankings.

### Other Sports output

In **3.12.25 and later**, Other Sports listings provide the following text placeholders when the corresponding data is available:

| Placeholder | Meaning |
| --- | --- |
| `{event}` | Event or parent fight-card name |
| `{sport}` | Sport name |
| `{tournament}` | Tennis tournament name |
| `{draw}` | Readable tennis draw, such as `Mens Singles`, `Womens Doubles`, or `Mixed Doubles` (3.12.27+) |
| `{round}`, `{court}` | Supplied round and tennis court |
| `{session}` | Racing session name |
| `{segment}` | Fight segment; readable names such as `Main Card`, `Prelims`, or `Early Prelims` in 3.12.27+ |
| `{matchups}` | Ordered fight-card or segment bouts, one matchup per line; empty when unavailable |
| `{driver}`, `{carnumber}`, `{team}` | Driver name, car number, and racing team |
| `{broadcast}` | Supplied broadcast information |
| `{warnings}` | Supplied data-quality warnings |
| `{availability}`, `{participation}` | Supplied camera availability and entry participation values |

These are text values in output templates. In the **Logo** field, identically named placeholders such as `{event}`, `{sport}`, and `{team}` remain [graphic selectors](#sports-logos).

For tennis matches and fight bouts, `{team1}` and `{team2}` represent the two participant sides; doubles partners on each side are joined with ` / `. Their short-name placeholders use those same side names. Team abbreviations, locations, nicknames, records, and ranks are empty for these listings. Cards, segments, sessions, and cameras have no participant sides, so prefer `{title}` and the listing-specific fields.

For example, a racing output template can use:

```text
{event}{if - {session}endif}{if - {driver}endif}{if (#{carnumber})endif}
```

Missing optional values render empty. `{title}` uses the listing's event title, and `{summary}` uses its supplied summary or falls back to that title. For listings without participant sides, the default next-event statistics description falls back to the title.

In **3.12.27 and later**, `{title1}` through `{title10}` preserve title-regex captures for Other Sports output, while `{title}` remains the listing title. `{Title1}` through `{Title10}` capitalize the captures, and `{Title}` capitalizes the listing title. Missing captures render empty and can be hidden with conditionals. For example, `{title}{if - {title2}endif}` appends a second capture such as an audio language only when present.

Fight bouts use the parent card's supplied segment name when available, otherwise a readable form of the segment code. For a segment listing, `{title}` already includes the segment, while `{event}` is the card name alone. To avoid repeating it, use:

```text
NEXT EVENT: {sport} - {event}{if ({segment})endif}
```

For example, this can produce `NEXT EVENT: MMA - UFC 334: Gane vs. Hokit (Prelims)`. The `{draw}` placeholder is empty when no draw is supplied or the listing is not tennis.

Programme output follows the matched schedule. A supplied end time later than the start replaces the configured duration; the next event can still shorten the programme to avoid overlap. Without a usable supplied end time, enabled [sport event durations](aed.md#which-duration-applies) can provide a league or event-type estimate. Individual bouts and segments fall back to **Event Duration** unless a matching event-type rule applies. Programme artwork uses the supplied portrait icon when portrait output is enabled and available, otherwise the supplied programme icon or event logo.

### Fight-card descriptions

In **3.12.36**, `{matchups}` supplies the available bouts for a fight card or its selected segment, in bout order, with one `Fighter vs Opponent` matchup per line. Missing data renders empty. Cancelled, withdrawn, stale, and incomplete bouts are excluded; updated bout records take precedence over older card details, including segment changes.

`{summary}` for a full card or main-card segment includes available matchups after its summary or title. For **Prelims** and **Early Prelims**, it contains only that segment's matchups, or `Prelims matchups unavailable.` / `Early Prelims matchups unavailable.` when none are available.

Use `{summary}` for the prepared description, or build your own with `{matchups}`. Avoid adding both unless you intend to repeat the matchup list. For example:

```text
{event}{if ({segment})endif}{if{newline}{matchups}endif}
```

## Conditional output

Use an `if` block to hide text when one of its placeholders has no value:

```text
{if - {title2}endif}
```

This is useful for an optional subtitle. To add punctuation only when the value exists, include it inside the conditional, for example:

```text
{if({title2})endif}
```

!!! warning
    Do not put `{newline}` inside an `{if}` block. It can cause the entire block to be ignored.

Use an `or` block to select the first branch that has a value:

```text
{livetag} {or{team1} at {team2}{||}{title}endor}
```

This produces a team matchup when team values exist and falls back to the event title otherwise. Nested `{or}` and `{if}` blocks can handle sports matchups, titled events with subtitles, and title-only events in one template.

## Sports logos

In the AED Logo field for Sports EPGs, use these placeholders to select a supplied sports graphic:

| Placeholder | Selects |
| --- | --- |
| `{logo}` | Universal choice; automatically selects a team or event logo |
| `{event}` | A matchup graphic for the two teams |
| `{team}` | A single team badge |
| `{league}` | A league logo |
| `{sport}` | A sport-level logo |

Use `{logo}` when you do not need to distinguish between team and matchup artwork.

In **3.12.36**, team-based AED matchup artwork respects **Use American VS Logo (Home Team on Right)**. When enabled, it selects the American matchup graphic; otherwise it selects the standard VS graphic. If that selected graphic is unavailable, the channel's existing logo is used. Existing team-logo and custom presentation choices still apply.

For bulk logo assignment, numbered placeholders expand sequentially:

| Placeholder | Sequence |
| --- | --- |
| `{num1}` | `001`, `002`, `003` |
| `{nu1}` | `01`, `02`, `03` |
| `{n1}` | `1`, `2`, `3` |

For example:

```text
https://cdn.iptvboss.pro/logos/USA/ESPN+{num1}.v.png
```

Select the channels in a group, open the bulk logo editor, and paste a URL containing the numbered placeholder. IPTVBoss assigns the next number to each selected channel.

## Regex fields

### Channel Name Regex

Channel Name Regex controls which provider channels match the AED and can also create a clean output name.

- `{time}` and `{countdown}` are not supported in this field.
- `{league}` and `{leagueabbr}` need another placeholder alongside them; do not use either one by itself.
- When no event is active, the provider channel name is used as the fallback.
- In a Custom Sports group, `{prefix}` resolves to the group presentation name and the channel’s final numbered position, such as `ESPN+ 008`.
- For a team-based channel, `{title}` and `{shorttitle}` resolve to that channel’s team name in this field. They continue to behave normally in the other AED output fields.
- Missing league, sport, or other optional values resolve to an empty string. Put surrounding punctuation in an `{if}` block when it should disappear with the missing value.

Custom Sports TXT names are lookup inputs and do not replace the universal channel name by themselves. When a configured Channel Name Regex is blank, invalid, or renders no value, the channel's own name is retained.

In **3.12.39 and later**, a regex-based AED keeps the channel’s display name if every title or team field in the selected template branch is empty. For example, if `{prefix} - {title}` has no title, the viewer sees the display name instead of a prefix followed by a dash. The original provider name and TXT lookup remain available for matching.

For regex fallback AEDs, saved matching inputs and captured titles keep the configured output name available after temporary TXT lookup data is cleared. This does not extend the event's output window or make the TXT name a universal channel rename. See [TXT fallback output names](../setup/custom-sports-channel-names.md#regex-fallback-output-names).

Examples:

```text
{leagueabbr}: {title}
```

This can produce:

```text
NHL: Detroit Red Wings at Chicago Blackhawks
```

For a Custom Sports group with the presentation name ESPN+, this template can include the numbered group presentation:

    {prefix}: {shorttitle}

It can produce:

    ESPN+ 008: Real Betis

`{prefix}` is specific to **Channel Name Regex**. It does not change the meaning of `{title}` or `{shorttitle}` in the AED Title, Description, or other output fields.

If the AED is used for one league only, a fixed prefix is also possible:

```text
NHL: {title}
```

To keep only the provider prefix from a replay channel, this pattern matches the text through `NFL`:

```text
^(.*?\|\s*NFL)
```

### Title Regex

Each capture group in Title Regex maps to a title placeholder: the first group is `{title}`, the second is `{title2}`, and so on.

For a pipe-delimited provider name such as:

```text
Channel: AU (STAN 12) | Nice v Roma _ UEFA Europa League 2025/2026 (2025-09-25 04:55:43)
```

this pattern extracts the matchup and competition:

```regex
^[^\|]*\|\s*([^_]+?)\s*_\s*([^()]+?)\s*\(
```

The captures are `{title} = Nice v Roma` and `{title2} = UEFA Europa League 2025/2026`.

When a provider may omit one of its delimiters, a lookahead-based pattern can be more tolerant:

```regex
(?:.*?\|\s*)(.*?)(?=\s*[_\(])|(?:.*?\_\s*)(.*?)(?=\s*[_\/\(])
```

For FloSports-style names, separate patterns can extract the event and sport portions:

```regex
:\s*\d{4}\s+(.*?)\s*-
-\s*(.*?)\s*-\s*\d{2}/\d{2}
```

### Time Regex

For times written with AM or PM, this pattern matches values such as `8pm`, `8:30pm`, and `8:30PM`:

```regex
\s\d+[:\d+]*[Aa|Pp][M|m]
```

!!! warning
    Alternation such as `regex1|regex2` can populate only one side's capture groups. Prefer named groups or separate patterns when both formats must return values.

## Time and date formats

Date and time settings tell the AED how to interpret values captured from a provider channel name. The regex finds the value; the corresponding format tells IPTVBoss what that value means.

- **Time Regex** identifies the time in the provider name.
- **Time Format** describes the captured time, including whether it uses a 12-hour or 24-hour clock and whether it includes minutes or an AM/PM marker.
- **Date Regex** identifies the date in the provider name.
- **Date Format** describes the captured date, including the order of the day, month, and year.
- **Timezone of Source** identifies the timezone represented by the provider’s date and time.
- **Output Time Format** and **Output Timezone** control how the event time is shown in the generated output.

For example, a channel containing `03 Aug 06:40 PM` could use a date format such as `d MMM` and a time format such as `h:mm a`. A provider using a 24-hour value such as `18:40` needs a matching 24-hour time format. The format must match the provider text exactly; changing the format without changing the source pattern can prevent the event from matching.

Use the AED tester with samples from different days, times, and naming variations. Check the source timezone as well as the output timezone when an event appears at the wrong time.

### Match a dated sports channel

In **3.12.37 and later**, when a League Based AED successfully reads a date from a channel name, the tester and refresh use the same limits on scheduled start times.

- **Date and time** — The start must fall within **Event Match Window (+/- mins)**, including both endpoints. For a 23:45 start and a 30-minute window, a fixture at 00:15 the next day qualifies.
- **Date with a missing or unreadable time** — The start must fall on that calendar day in **Timezone of Source**. Changing **Output Timezone** only changes how the time appears.

If no fixture qualifies, the dated channel cannot fall back to the team's upcoming schedule. For example, a channel dated March 8 cannot pick up a December game simply because the team names match. If the date itself cannot be read, check **Date Regex** and **Date Format** in the [AED tester](aed-maintenance.md#test-and-refresh-an-aed) before relying on the date limit.
