# Advanced Insights for Intune

_Applies to: Advanced Insights for Intune_

## Client Logs

### Client Inventory Logs

**Location**\
`%ProgramData%\PatchMyPC\Logs`

| File         | What it shows                                                |
| ------------ | ------------------------------------------------------------ |
| `Client.log` | Patch My PC Client activity, including inventory collection. |

### Installation Logs

**Location**\
`%WinDir%\Temp`

| File                                 | What it shows                                              |
| ------------------------------------ | ---------------------------------------------------------- |
| `PatchMyPC_Client_Installer_msi.log` | Patch My PC Client installation progress and setup errors. |

## Cloud Events

### Client Deployment Events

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

## See Also <a href="#advanced-insights-for-intune-see-also" id="advanced-insights-for-intune-see-also"></a>

* [Client deployment event reference](https://docs.patchmypc.com/patch-my-pc-cloud/events/technical-references/general#client)
* [Cloud events](../../../patch-my-pc-cloud/events/)

