# Logs for Support

_Applies to: All Patch My PC Products_

Find which logs to collect for common issues and how to send them to Patch My PC Support.

## Server Issues

Use this section if apps or updates don't appear, don't update, or fail to sync in Intune, ConfigMgr or WSUS.

### Patch My PC Publisher

For any Publisher issue, collect the Publisher diagnostic ZIP from the Publisher server. At the bottom of the Publisher console, select **Logs** > **Collect Logs**.

{% hint style="info" %}
**Note**

If Publisher connects to ConfigMgr, the ZIP includes ConfigMgr logs from the site server in a `SiteServer` folder. If that folder is missing, for example because the site server is a different server and its logs share can't be reached, collect these yourself:

* `WCM.log` and `wsyncmgr.log` from the site server
* `SMSProv.log` from the SMS Provider
{% endhint %}

### Patch My PC Cloud

Collect these from the Cloud portal.

| Issue                                     | Collect                                                                           |
| ----------------------------------------- | --------------------------------------------------------------------------------- |
| Apps or updates fail to publish to Intune | Company ID, Deployment ID, `events_log_entries.csv` exported from the Events page |
| Apps or settings changed unexpectedly     | Company ID, `events_log_entries.csv` exported from the Events page                |

{% hint style="info" %}
**Note**

* **Company ID**\
  Select **Settings** > **Company**. On the **General** tab, select the copy icon beside **Company ID**.
* **Deployment ID**\
  Select **Deployments** and edit the deployment. The Deployment ID is the last part of the address in your browser, after `/deployments/deploy/`.
{% endhint %}

### ConfigMgr

Use these for ConfigMgr issues outside Publisher, such as in-console publishing and automatic deployment rules.

| Issue                                           | Collect from                 | Collect                                                   |
| ----------------------------------------------- | ---------------------------- | --------------------------------------------------------- |
| Updates fail to sync with in-console publishing | Site server                  | `SMS_ISVUPDATES_SYNCAGENT.log`, `WCM.log`, `wsyncmgr.log` |
| Automatic deployment rule fails                 | Site server                  | `PatchDownloader.log`, `ruleengine.log`                   |
| Updates fail to download from the console       | Computer running the console | `PatchDownloader.log`                                     |

## Device Issues

Use this section if apps or updates are in Intune, ConfigMgr or WSUS but fail to install on devices. Collect these from the affected device. The logs are the same whether you created the apps with Publisher or Cloud.

### Intune

Use these for apps and updates deployed with Intune.

| Issue                           | Collect                                                                                                                                                           |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Apps or updates fail to install | `AgentExecutor.log`, `AppActionProcessor.log`, `AppWorkload.log`, `IntuneManagementExtension.log`, `PatchMyPC-*DetectionScript.log`, `PatchMyPC-ScriptRunner.log` |
| Notifications don't appear      | `PatchMyPC-NotificationBranding.log`, `PatchMyPC-ScriptRunner.log`, `PatchMyPC-UserNotification.log`                                                              |

{% hint style="info" %}
**Note**

For apps installed in the user context, `PatchMyPC-ScriptRunner.log` is in `%LocalAppData%\PatchMyPCIntuneLogs` and the detection script logs are in `%Temp%`.
{% endhint %}

### ConfigMgr

Use these for applications and updates deployed with ConfigMgr.

| Issue                          | Collect                                                                                                                                                                                                                                                                                      |
| ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Applications fail to install   | `AppDiscovery.log`, `AppEnforce.log`, `AppIntentEval.log`, `CAS.log`, `CIAgent.log`, `DataTransferService.log`, `PatchMyPC-*DetectionScript.log`, `PatchMyPC-ScriptRunner.log`, `StateMessage.log`                                                                                           |
| Updates fail to install        | `CAS.log`, `DataTransferService.log`, `DeltaDownload.log`, `ScanAgent.log`, `StateMessage.log`, `UpdatesDeployment.log`, `UpdatesHandler.log`, `UpdatesStore.log`, `WindowsUpdate.log`, `WUAHandler.log`. If present, also `PatchMyPC-*DetectionScript.log` and `PatchMyPC-ScriptRunner.log` |
| Stuck at Preparing to download | `CAS.log`, `CIAgent.log`, `ContentTransferManager.log`, `DataTransferService.log`, `LocationServices.log`, `StateMessage.log`, `UpdatesDeployment.log`, `UpdatesHandler.log`, `UpdatesStore.log`. If present, also `PatchMyPC-ScriptRunner.log`                                              |
| Notifications don't appear     | `PatchMyPC-ScriptRunner.log`, `PatchMyPC-UserNotification.log`                                                                                                                                                                                                                               |

### WSUS

Use these for updates deployed with WSUS without ConfigMgr.

| Issue                   | Collect                                                                                                                                                            |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Updates fail to install | `WindowsUpdate.log`, `WindowsUpdateClient/Operational` events saved as `.evtx`. If present, also `PatchMyPC-*DetectionScript.log` and `PatchMyPC-ScriptRunner.log` |

## Patch My PC Client and Advanced Insights

Use these for issues with the Patch My PC Client or Advanced Insights. The **Collect from** column shows which computer to use.

| Issue                                                       | Collect from             | Collect                              |
| ----------------------------------------------------------- | ------------------------ | ------------------------------------ |
| Patch My PC Client fails to install                         | Affected device          | `PatchMyPC_Client_Installer_msi.log` |
| Advanced Insights for Intune data is missing or out of date | Affected device          | `Client.log`                         |
| Advanced Insights for ConfigMgr fails to install            | Advanced Insights server | `AdvInsights.log`                    |
| Advanced Insights for ConfigMgr errors                      | Advanced Insights server | Advanced Insights diagnostic ZIP     |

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
