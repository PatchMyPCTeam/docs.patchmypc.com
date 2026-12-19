# Logs for Support

_Applies to: All Patch My PC Products_

Find which logs to collect for common issues and how to send them to Patch My PC Support.

## Publisher

Collect these from the Publisher server unless otherwise specified.

<table><thead><tr><th width="368">Issue</th><th>Collect</th></tr></thead><tbody><tr><td>Apps or updates fail to publish to Intune</td><td>Publisher diagnostic ZIP</td></tr><tr><td>Applications fail to publish to ConfigMgr</td><td>Publisher diagnostic ZIP, and <code>SMSProv.log</code> from the SMS Provider</td></tr><tr><td>Updates fail to publish to WSUS</td><td>Publisher diagnostic ZIP</td></tr><tr><td>Published updates don't appear in ConfigMgr</td><td>Publisher diagnostic ZIP, and <code>wsyncmgr.log</code> and <code>WCM.log</code> from the site server</td></tr></tbody></table>

{% hint style="info" %}
**Note**

Send `SoftwareDistribution.log` only if Support asks for it. It can be very large.
{% endhint %}

### Cloud

Export these from the Cloud portal.

<table><thead><tr><th width="337">Issue</th><th>Collect</th></tr></thead><tbody><tr><td>Apps or updates fail to publish to Intune</td><td>Company ID, Deployment ID, <code>events_log_entries.csv</code> exported from the Events page</td></tr><tr><td>Apps or settings changed unexpectedly</td><td>Company ID, <code>events_log_entries.csv</code> exported from the Events page</td></tr></tbody></table>

{% hint style="info" %}
**Note**

Find the Company ID in **Settings** > **Company**. See Company Reference.
{% endhint %}

### Intune

Collect these from the affected device.

| Issue                           | Collect                                                                                                                         |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Apps or updates fail to install | `PatchMyPC-ScriptRunner.log`, the detection script log, `AppWorkload.log`, `AgentExecutor.log`, `IntuneManagementExtension.log` |
| Notifications don't appear      | `PatchMyPC-ScriptRunner.log`, `PatchMyPC-UserNotification.log`, `PatchMyPC-NotificationBranding.log`                            |

### ConfigMgr

#### Server Issues

| Issue                                           | Collect from                 | Collect                                                   |
| ----------------------------------------------- | ---------------------------- | --------------------------------------------------------- |
| Updates fail to sync with in-console publishing | Site server                  | `SMS_ISVUPDATES_SYNCAGENT.log`, `wsyncmgr.log`, `WCM.log` |
| Automatic deployment rule fails                 | Site server                  | `PatchDownloader.log`, `ruleengine.log`                   |
| Updates fail to download from the console       | Computer running the console | `PatchDownloader.log`                                     |

#### Device Issues

Collect these from the affected device.

| Issue                          | Collect                                                                                                                                                                                                                                           |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Applications fail to install   | `AppDiscovery.log`, `AppIntentEval.log`, `AppEnforce.log`, `CAS.log`, `CIAgent.log`, `DataTransferService.log`, `StateMessage.log`, `PatchMyPC-ScriptRunner.log`, the detection script log                                                        |
| Updates fail to install        | `ScanAgent.log`, `WUAHandler.log`, `UpdatesDeployment.log`, `UpdatesHandler.log`, `UpdatesStore.log`, `DeltaDownload.log`, `CAS.log`, `DataTransferService.log`, `StateMessage.log`, `WindowsUpdate.log`, `PatchMyPC-ScriptRunner.log` if present |
| Stuck at Preparing to download | `LocationServices.log`, `CAS.log`, `ContentTransferManager.log`, `DataTransferService.log`, `CIAgent.log`, `StateMessage.log`, `UpdatesDeployment.log`, `UpdatesHandler.log`, `UpdatesStore.log`, `PatchMyPC-ScriptRunner.log` if present         |
| Notifications don't appear     | `PatchMyPC-ScriptRunner.log`, `PatchMyPC-UserNotification.log`                                                                                                                                                                                    |

### WSUS

Collect these from the affected device.

| Issue                   | Collect                                                                                                                 |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Updates fail to install | `WindowsUpdate.log`, `WindowsUpdateClient/Operational` events saved as `.evtx`, `PatchMyPC-ScriptRunner.log` if present |

### Patch My PC Client and Advanced Insights

| Issue                                                       | Collect from             | Collect                              |
| ----------------------------------------------------------- | ------------------------ | ------------------------------------ |
| Patch My PC Client fails to install                         | Affected device          | `PatchMyPC_Client_Installer_msi.log` |
| Advanced Insights for Intune data is missing or out of date | Affected device          | `Client.log`                         |
| Advanced Insights for ConfigMgr fails to install            | Advanced Insights server | `AdvInsights.log`                    |
| Advanced Insights for ConfigMgr errors                      | Advanced Insights server | Advanced Insights diagnostic ZIP     |

### Share Logs with Support

1. Add the logs to a ZIP file.
2. Attach the ZIP file to your support case.

{% hint style="info" %}
**Note**

Logs can include server, device and user names. Review them before you share them if your organization requires it.
{% endhint %}

#### Share Large Files

If the ZIP file is too large to attach:

1. Go to [patchmypc.com/share](https://patchmypc.com/share).
2. Enter the first and last name you used on your support case.
3. Upload the ZIP file.
4. Reply to your case with the file name so Support can find it.
