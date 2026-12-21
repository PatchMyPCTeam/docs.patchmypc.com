# Patch My PC Cloud Logs and Events

_Applies to: Patch My PC Cloud_

## Client Logs

### App Installation Logs

Patch My PC (PMPC) Cloud deploys apps as Intune Win32 apps. For installation logs, see [Intune](../management-platform/intune.md) and [Patch My PC ScriptRunner](scriptrunner.md).

### Notification Branding Logs

PMPC Cloud deploys your notification branding as an app. This log records that installation.

**Location**\
`%ProgramData%\PatchMyPC\Notification`

<table><thead><tr><th width="316.77783203125">File</th><th>What it shows</th></tr></thead><tbody><tr><td><code>PatchMyPC-NotificationBranding.log</code></td><td>Branding file copy and registration, including the company logo and localization file.</td></tr></tbody></table>

## Cloud Events

### Portal Events

Sign in to the [Patch My PC Cloud portal](https://portal.patchmypc.com/) as a **Full Admin** and open **Events**. Filter by app, date or operation.

Select **Export** to download the filtered events as `events_log_entries.csv`. The Cloud Portal keeps events for 30 days.

<table><thead><tr><th width="215.66668701171875">File</th><th>What it shows</th></tr></thead><tbody><tr><td><code>events_log_entries.csv</code></td><td>Filtered Cloud Portal activity, including the date, user, operation, app version, and description.</td></tr></tbody></table>

<figure><img src="../../../.gitbook/assets/image (2576).png" alt="Export Cloud Portal events" width="563"><figcaption></figcaption></figure>

## See Also

* [Filter events](../../../patch-my-pc-cloud/events/filter.md)
* [Export events](../../../patch-my-pc-cloud/events/export.md)
* [General event reference](../../../patch-my-pc-cloud/events/technical-references/general.md)
* [Security event reference](../../../patch-my-pc-cloud/events/technical-references/security.md)
