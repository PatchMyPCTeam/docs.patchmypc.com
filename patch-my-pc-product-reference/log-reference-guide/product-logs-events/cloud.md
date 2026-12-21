# Patch My PC Cloud Logs and Events

_Applies to: Patch My PC Cloud_

## Client Logs

### App Installation Logs

Patch My PC Cloud deploys apps as Intune Win32 apps. For installation logs, see [Intune](../management-platform-logs/intune.md) and [Patch My PC ScriptRunner](scriptrunner.md).

### Notification Branding Logs

Patch My PC Cloud deploys your notification branding as an app. This log records that installation.

**Location**\
`%ProgramData%\PatchMyPC\Notification`

| File                                 | What it shows                                                                          |
| ------------------------------------ | -------------------------------------------------------------------------------------- |
| `PatchMyPC-NotificationBranding.log` | Branding file copy and registration, including the company logo and localization file. |

## Cloud Events

### Portal Events

Sign in to the [Patch My PC Cloud portal](https://portal.patchmypc.com/) as a **Full Admin** and open **Events**. Filter by app, date or operation.

Select **Export** to download the filtered events as `events_log_entries.csv`. The portal keeps events for 30 days.

| File                     | What it shows                                                                               |
| ------------------------ | ------------------------------------------------------------------------------------------- |
| `events_log_entries.csv` | Filtered portal activity, including the date, user, operation, app version and description. |

<figure><img src="../../../.gitbook/assets/image (2576).png" alt="Export Cloud Portal events" width="563"><figcaption></figcaption></figure>

## See Also

* [Filter events](../../../patch-my-pc-cloud/events/filter.md)
* [Export events](../../../patch-my-pc-cloud/events/export.md)
* [General event reference](../../../patch-my-pc-cloud/events/technical-references/general.md)
* [Security event reference](../../../patch-my-pc-cloud/events/technical-references/security.md)
