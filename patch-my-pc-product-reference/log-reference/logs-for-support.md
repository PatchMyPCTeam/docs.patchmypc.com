# Logs for Support

_Applies to: All Patch My PC Products_

Find which logs to collect for common issues and how to send them to Patch My PC Support.

## Server Issues

Use this section for issues on your servers or in the Patch My PC Cloud portal, such as apps or updates that fail to publish or sync.

### Patch My PC Publisher

For any Publisher issue, collect the Publisher diagnostic ZIP from the Publisher server. At the bottom of the Publisher console, select **Logs** > **Collect Logs**.

{% hint style="info" %}
**Note**

If Publisher connects to ConfigMgr, the ZIP includes ConfigMgr logs from the site server in a `SiteServer` folder. If that folder is missing, for example because the site server is a different server and its logs share can't be reached, collect these yourself:

* `WCM.log` and `wsyncmgr.log` from `%ProgramFiles%\Microsoft Configuration Manager\Logs` on the site server
* `SMSProv.log` from the SMS Provider. On a remote SMS Provider, it's in `SMS\Logs`
{% endhint %}

### Patch My PC Cloud

Collect these from the Cloud portal.

| Issue                                     | Collect                                             |
| ----------------------------------------- | --------------------------------------------------- |
| Apps or updates fail to publish to Intune | Company ID, Deployment ID, `events_log_entries.csv` |
| Apps or settings changed unexpectedly     | Company ID, `events_log_entries.csv`                |

{% hint style="info" %}
**Note**

* **Company ID** Select **Settings > Company**. On the **General** tab, select the copy icon beside **Company ID**
* **Deployment ID** Select **Deployments** and edit the deployment. The Deployment ID is the last part of the address in your browser, after `/deployments/deploy/`
* **events\_log\_entries.csv** Sign in as a **Full Admin** and select **Events**. Filter by app and date, then select **Export**
{% endhint %}

### ConfigMgr

Use these for ConfigMgr issues outside Publisher, such as in-console publishing and automatic deployment rules.

| Issue                                           | Collect from                 | Collect                                                   |
| ----------------------------------------------- | ---------------------------- | --------------------------------------------------------- |
| Updates fail to sync with in-console publishing | Site server                  | `SMS_ISVUPDATES_SYNCAGENT.log`, `WCM.log`, `wsyncmgr.log` |
| Automatic deployment rule fails                 | Site server                  | `PatchDownloader.log`, `ruleengine.log`                   |
| Updates fail to download from the console       | Computer running the console | `PatchDownloader.log`                                     |

**Locations**

* Site server logs: `%ProgramFiles%\Microsoft Configuration Manager\Logs`
* `PatchDownloader.log` for automatic deployment rules: `%ProgramFiles%\SMS_CCM\Logs` on the site server
* `PatchDownloader.log` for console downloads: `%TEMP%` on the computer for the account running the console

{% hint style="info" %}
**Note**

If the software update point is on a remote site system, `SMS_ISVUPDATES_SYNCAGENT.log` is in `SMS\Logs` on that server.
{% endhint %}

### Advanced Insights for ConfigMgr

Collect these from the Advanced Insights server.

| Issue                              | Collect                          |
| ---------------------------------- | -------------------------------- |
| Advanced Insights fails to install | `AdvInsights.log`                |
| Advanced Insights shows errors     | Advanced Insights diagnostic ZIP |

**Locations**

* `AdvInsights.log`: `%TEMP%` of the account that ran setup
* Diagnostic ZIP: in Advanced Insights, go to **Administration > Settings** and select **Export Debug File**. If the export fails or is unavailable, see [Diagnostic Logs](https://docs.patchmypc.com/patch-my-pc-product-reference/log-reference/product-logs-and-events/advanced-insights-for-configmgr#diagnostic-logs)

## Device Issues

Use this section for issues on devices, such as apps or updates that fail to install. Collect these from the affected device. The logs are the same whether you created the apps with Publisher or Cloud.

### Intune

Use these for apps and updates deployed with Intune.

| Issue                           | Collect                                                                                                                                                           |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Apps or updates fail to install | `AgentExecutor.log`, `AppActionProcessor.log`, `AppWorkload.log`, `IntuneManagementExtension.log`, `PatchMyPC-*DetectionScript.log`, `PatchMyPC-ScriptRunner.log` |
| Notifications don't appear      | `PatchMyPC-NotificationBranding.log`, `PatchMyPC-ScriptRunner.log`, `PatchMyPC-UserNotification.log`                                                              |

**Locations**

* Intune logs: `%ProgramData%\Microsoft\IntuneManagementExtension\Logs`
* `PatchMyPC-ScriptRunner.log` and detection logs: `%ProgramData%\PatchMyPCIntuneLogs`
* `PatchMyPC-NotificationBranding.log`: `%ProgramData%\PatchMyPC\Notification`
* `PatchMyPC-UserNotification.log`: `%ProgramData%\PatchMyPC`

{% hint style="info" %}
**Note**

For apps installed for a user, `PatchMyPC-ScriptRunner.log` is in `%LocalAppData%\PatchMyPCIntuneLogs` and the detection logs are in `%TEMP%`. Both are in that user's profile.
{% endhint %}

### ConfigMgr

Use these for applications and updates deployed with ConfigMgr.

| Issue                          | Collect                                                                                                                                                                                                                                                                                      |
| ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Applications fail to install   | `AppDiscovery.log`, `AppEnforce.log`, `AppIntentEval.log`, `CAS.log`, `CIAgent.log`, `DataTransferService.log`, `PatchMyPC-*DetectionScript.log`, `PatchMyPC-ScriptRunner.log`, `StateMessage.log`                                                                                           |
| Updates fail to install        | `CAS.log`, `DataTransferService.log`, `DeltaDownload.log`, `ScanAgent.log`, `StateMessage.log`, `UpdatesDeployment.log`, `UpdatesHandler.log`, `UpdatesStore.log`, `WindowsUpdate.log`, `WUAHandler.log`. If present, also `PatchMyPC-ScriptRunner.log` and `PatchMyPC-*DetectionScript.log` |
| Stuck at Preparing to download | `CAS.log`, `CIAgent.log`, `ContentTransferManager.log`, `DataTransferService.log`, `LocationServices.log`, `StateMessage.log`, `UpdatesDeployment.log`, `UpdatesHandler.log`, `UpdatesStore.log`. If present, also `PatchMyPC-ScriptRunner.log` and `PatchMyPC-*DetectionScript.log`         |
| Notifications don't appear     | `PatchMyPC-ScriptRunner.log`, `PatchMyPC-UserNotification.log`                                                                                                                                                                                                                               |

**Locations**

* ConfigMgr and Patch My PC logs: `%WinDir%\CCM\Logs`
* `PatchMyPC-UserNotification.log`: `%ProgramData%\PatchMyPC`
* `WindowsUpdate.log`: run `Get-WindowsUpdateLog` in PowerShell. It saves the log to your desktop.

{% hint style="info" %}
**Note**

* For applications installed for a user, `PatchMyPC-ScriptRunner.log` is in `%LocalAppData%\PatchMyPCLogs` and the detection logs are in `%TEMP%`. Both are in that user's profile.
* If the ConfigMgr client is installed in a different folder, check `LogDirectory` under `HKLM\SOFTWARE\Microsoft\CCM\Logging\@Global`.
{% endhint %}

### WSUS

Use these for updates deployed with WSUS without ConfigMgr.

| Issue                   | Collect                                                                                                                                                            |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Updates fail to install | `WindowsUpdate.log`, `WindowsUpdateClient/Operational` events saved as `.evtx`. If present, also `PatchMyPC-ScriptRunner.log` and `PatchMyPC-*DetectionScript.log` |

**Locations**

* `WindowsUpdate.log`: run `Get-WindowsUpdateLog` in PowerShell. It saves the log to your desktop.
* Events: in Event Viewer, go to **Applications and Services Logs > Microsoft > Windows > WindowsUpdateClient > Operational**. Right-click **Operational** and select **Save All Events As**.
* `PatchMyPC-ScriptRunner.log`: `%WinDir%\CCM\Logs`

### Patch My PC Client

Use these for issues with the Patch My PC Client, including Advanced Insights for Intune data that the client collects.

| Issue                                                       | Collect                              |
| ----------------------------------------------------------- | ------------------------------------ |
| Patch My PC Client fails to install                         | `PatchMyPC_Client_Installer_msi.log` |
| Advanced Insights for Intune data is missing or out of date | `Client.log`                         |

**Locations**

* `PatchMyPC_Client_Installer_msi.log`: `%WinDir%\Temp`
* `Client.log`: `%ProgramData%\PatchMyPC\Logs`

### Patch My PC Inventory Extension for ConfigMgr

Use these if Advanced Insights for ConfigMgr is missing inventory data for a device.

| Issue                                           | Collect                   |
| ----------------------------------------------- | ------------------------- |
| Device inventory data is missing or out of date | `InventoryExtensions.log` |

**Location**\
`%ProgramData%\PatchMyPC\Logs`

## Share Logs with Support

After you collect the logs, send them to Support in one ZIP file.

1. Add the logs to a ZIP file. Include any rolled-over copies, which start with the same name.
2. Attach the ZIP file to your support case.

{% hint style="info" %}
**Note**

* Rolled-over logs have a different ending, for example `AppEnforce.lo_` in ConfigMgr and `AppWorkload-20261206-011244.log` in Intune.
* Logs can include server, device and user names. Review them before you share them if your organization requires it.
{% endhint %}

### Share Large Files

If the ZIP file is too large to attach:

1. Go to [patchmypc.com/share](https://patchmypc.com/share).
2. Enter the first and last name you used on your support case.
3. Upload the ZIP file.
4. Reply to your case with the file name so Support can find it.
