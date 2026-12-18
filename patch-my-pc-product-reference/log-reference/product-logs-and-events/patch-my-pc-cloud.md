# Patch My PC Cloud

_Applies to: Patch My PC Cloud_

## Client Logs

### Intune App Installation Logs

The Intune Management Extension writes these logs on each managed device.

**Location**\
`%ProgramData%\Microsoft\IntuneManagementExtension\Logs`

<table><thead><tr><th width="292" valign="top">File</th><th valign="top">What it shows</th></tr></thead><tbody><tr><td valign="top"><code>AppWorkload.log</code></td><td valign="top">Win32 app download, requirement, detection and installation activity.</td></tr><tr><td valign="top"><code>AppActionProcessor.log</code></td><td valign="top">Each app's assignment intent and the action Intune takes, such as install or no action.</td></tr><tr><td valign="top"><code>AgentExecutor.log</code></td><td valign="top">PowerShell detection and requirement script runs, including script output and errors.</td></tr><tr><td valign="top"><code>IntuneManagementExtension.log</code></td><td valign="top">Intune Management Extension check-ins and policy processing.</td></tr></tbody></table>

{% hint style="info" %}
**Note**

Patch My PC apps use PowerShell detection and requirement scripts. If an app isn't installing, check `AppActionProcessor.log` for the intended action. Then check `AppWorkload.log` for the requirement and detection results, and `AgentExecutor.log` for the script output.
{% endhint %}

For installation, detection and notification results from Patch My PC, see [Patch My PC ScriptRunner](patch-my-pc-scriptrunner.md).

### Notification Branding Logs

Patch My PC Cloud deploys your notification branding as an app. This log records that installation.

**Location**\
`%ProgramData%\PatchMyPC\Notification`

| File                                 | What it shows                                                                          |
| ------------------------------------ | -------------------------------------------------------------------------------------- |
| `PatchMyPC-NotificationBranding.log` | Branding file copy and registration, including the company logo and localization file. |

## Cloud Events

### Portal Events

Sign in to the [Patch My PC Cloud portal](https://portal.patchmypc.com/) as a **Full Admin** and open **Events**. Filter by app, date or operation. The portal keeps events for 30 days.

Select **Export** to download the filtered events as `events_log_entries.csv`.

| File                     | What it shows                                                                               |
| ------------------------ | ------------------------------------------------------------------------------------------- |
| `events_log_entries.csv` | Filtered portal activity, including the date, user, operation, app version and description. |

## See Also

* Filter events
* Export events
* General event reference
* Security event reference
