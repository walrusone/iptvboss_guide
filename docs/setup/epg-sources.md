# Adding an EPG Source

An EPG (XMLTV) source supplies programme information that can be assigned to channels in a layout.

## Add an external EPG source

1. Open **Sources**.
2. Select **Add EPG**.
3. Leave **Source** set to **Custom**.
4. Enter a descriptive name.
5. Enter the EPG source URL supplied by your provider.
6. Review any refresh, time-zone, and logo options shown in the dialog.
7. Select **Save**.

![The Add EPG dialog](../assets/images/epg/add-epg-source.png)

!!! warning
    Do not publish private EPG URLs, account tokens, or provider credentials.

## Add a built-in EPG source <span class="pro-badge">PRO</span>

1. Open **Sources**.
2. Select **Add EPG**.
3. Open the **Source** dropdown.
4. Select the available built-in Pro EPG source.
5. Confirm that the source name is populated and that the URL field is not required.
6. Review any refresh, time-zone, and logo options shown in the dialog.
7. Select **Save**.

![The Add Pro EPG dialog](../assets/images/epg/add-epg-pro.png)

The built-in source is then available for synchronization and channel mapping like another EPG source. If the source is not listed or is locked, confirm the account status in [Free vs Pro](../getting-started/free-vs-pro.md) and [IPTVBoss Pro Settings](../settings/pro.md).

## Synchronize the EPG source

1. Open [Sources Manager](sources-manager.md).
2. Select the EPG source.
3. Select ![](../assets/icons/ui/refresh.svg){ .ui-icon } **Sync** in the source action bar.
4. Wait for the import to finish.
5. Confirm that the source contains channels before attempting channel mapping.

### Troubleshoot a built-in EPG sync

In **3.12.37 and later**, IPTVBoss keeps the last valid catalogue of built-in sources if a refresh fails or returns incomplete data. This catalogue lists where to download guides. Using a cached catalogue does not mean the programmes have been refreshed.

If **Sync** reports a failure, check the log for **catalog unavailable** or **source missing from catalog**. Without a catalogue entry, IPTVBoss cannot resolve the download URL and keeps the previous successful sync time. Check [Pro access](../settings/pro.md#troubleshoot-license-verification) and network connectivity, then retry once the source is available. Confirm that the sync time advances before remapping channels.

## Control external programme preview loading

For an external **Custom** EPG source, **Automatically load programs** controls whether viewing a channel loads that source's programme data for preview. It is enabled by default. Edit the EPG source, change the checkbox, and save.

When it is disabled and the programmes are not already loaded, Layout Editor and EPG Browser offer **Load Programs**. The initial prompt also offers **Not Now**; you can use **Load Programs** later. Loading runs in the background. If it reports **Unable to load programs. Try again.**, use **Load Programs** to retry after checking the source.

Already-loaded programmes remain visible when you disable automatic loading. This is a preview preference: it does not disable source synchronization or EPG output. If data is unavailable, [synchronize the source](#synchronize-the-epg-source) before trying again.

## Use EPG data for mapping

After synchronizing an external or built-in source, use [Channel Mapping](channel-mapping.md) to assign its channels to playlist channels. <span class="pro-badge">PRO</span> Use [EPG Browser](epg-browser.md) to inspect the programme data returned for a mapped channel.

!!! note "Free and Pro"
    <span class="pro-badge">PRO</span> Built-in EPG sources and some advanced EPG tools require Pro. External EPG sources remain available when the account can use them. See [Free vs Pro](../getting-started/free-vs-pro.md).

## Verify the source

The source is ready for mapping when synchronization completes and the expected channel names are available in the layout editor’s EPG controls.
## Manage the built-in Dummy Guide

Use **Sources** → **Dummy Guide Inventory** to manage basic dummy channels and AEDs in **3.11.108 and later**. You can also select the built-in dummy source in Sources Manager and open **EPG Settings**. See [Dummy Guides and Inventory](dummy-guides.md) for filtering, usage details, editing, import/export, and deletion.

- <span id="configure-the-epg-layout"></span>[Configure the EPG Layout](epg-formatting.md#configure-the-epg-layout)
