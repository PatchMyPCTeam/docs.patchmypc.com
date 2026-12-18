# Patch My PC Client

_Applies to: Patch My PC Client_

## Client Logs <a href="#client-client-logs" id="client-client-logs"></a>

### Installation Logs <a href="#client-installation-logs" id="client-installation-logs"></a>

**Location**\
`%WinDir%\Temp`

| File                                 | What it shows                                              |
| ------------------------------------ | ---------------------------------------------------------- |
| `PatchMyPC_Client_Installer_msi.log` | Patch My PC Client installation progress and setup errors. |

{% hint style="info" %}
**Note**

If setup stops before the Client starts, only the installer log may be available.
{% endhint %}

### Client Activity Logs <a href="#client-client-activity-logs" id="client-client-activity-logs"></a>

**Location**\
`%ProgramData%\PatchMyPC\Logs`

| File         | What it shows                                                                   |
| ------------ | ------------------------------------------------------------------------------- |
| `Client.log` | Patch My PC Client activity after installation, including inventory collection. |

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
