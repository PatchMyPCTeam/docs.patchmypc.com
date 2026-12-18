# Patch My PC Client

_Applies to: Patch My PC Client_

## Client Logs <a href="#client-client-logs" id="client-client-logs"></a>

### Installation Logs <a href="#client-installation-logs" id="client-installation-logs"></a>

Windows Installer writes this log when the Client installs on a device.

**Location**\
`%WinDir%\Temp`

<table><thead><tr><th width="329" valign="top">File</th><th valign="top">What it shows</th></tr></thead><tbody><tr><td valign="top"><code>PatchMyPC_Client_Installer_msi.log</code></td><td valign="top">Patch My PC Client installation progress and setup errors.</td></tr></tbody></table>

### Client Activity Logs <a href="#client-client-activity-logs" id="client-client-activity-logs"></a>

The Patch My PC Client writes these logs on each managed device.

**Location**\
`%ProgramData%\PatchMyPC\Logs`

<table><thead><tr><th width="232" valign="top">File</th><th valign="top">What it shows</th></tr></thead><tbody><tr><td valign="top"><code>Client.log</code></td><td valign="top">Patch My PC Client activity after installation, including inventory collection.</td></tr><tr><td valign="top"><code>Client-*.log</code></td><td valign="top">Older Client activity, kept when <code>Client.log</code> rolls over.</td></tr></tbody></table>

{% hint style="info" %}
**Note**

If setup fails, `Client.log` may not exist yet. Start troubleshooting with the [Installation Logs](patch-my-pc-client.md#client-installation-logs).
{% endhint %}

## Cloud Events <a href="#client-cloud-events" id="client-cloud-events"></a>

### Client Deployment Events <a href="#client-client-deployment-events" id="client-client-deployment-events"></a>

Sign in to the [Patch My PC Cloud portal](https://portal.patchmypc.com/) as a **Full Admin** and open **Events**. Filter by **Client** and date.

| Event                     | What it shows                                                                              |
| ------------------------- | ------------------------------------------------------------------------------------------ |
| Client Deployment Created | The Client deployment was created.                                                         |
| Client Deployment Updated | The assigned Microsoft Entra groups changed or an administrator selected Uninstall Client. |
| Client Deployment Deleted | The Client deployment was removed.                                                         |

Select **Export** to download the filtered events as `events_log_entries.csv`. The portal keeps events for 30 days.

| File                     | What it shows                                                                               |
| ------------------------ | ------------------------------------------------------------------------------------------- |
| `events_log_entries.csv` | Filtered portal activity, including the date, user, operation, app version and description. |

## See Also <a href="#client-see-also" id="client-see-also"></a>

* Intune app installation logs
* [Client inventory data and collection schedules](https://docs.patchmypc.com/patch-my-pc-cloud/insights-intune/technical-references/client-data-collection)
* [Client deployment event reference](https://docs.patchmypc.com/patch-my-pc-cloud/events/technical-references/general#client)
