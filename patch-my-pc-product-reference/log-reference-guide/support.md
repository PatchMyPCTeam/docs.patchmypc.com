# Logs for Patch My PC Support

_Applies to: All Patch My PC Products_



This article is designed to help you find which logs to collect for common issues and how to send them to Patch My PC (PMPC) Support.

{% hint style="success" %}
**Tip**

Instead of collecting single logs, consider adding the whole log folder to a ZIP file, such as `%WinDir%\CCM\Logs`, `%ProgramData%\Microsoft\IntuneManagementExtension\Logs` or `%ProgramFiles%\Microsoft Configuration Manager\Logs`. This is quicker and includes rolled-over logs, but the ZIP file is larger.

Either way, check the lists below for each **Location** and also collect any logs stored in a different folder.
{% endhint %}

## Server Issues

Use this section for issues on your servers or in the Patch My PC Cloud portal, such as apps or updates that fail to publish or sync.

<details>

<summary>Advanced Insights for ConfigMgr</summary>

Collect these from the Advanced Insights server.

<table><thead><tr><th valign="top">Issue</th><th valign="top">Collect</th></tr></thead><tbody><tr><td valign="top">Advanced Insights fails to install</td><td valign="top"><code>AdvInsights.log</code></td></tr><tr><td valign="top">Advanced Insights shows errors</td><td valign="top">Advanced Insights diagnostic ZIP</td></tr></tbody></table>

**Locations**

* `AdvInsights.log`: `%TEMP%` of the account that ran setup
* Diagnostic ZIP: in Advanced Insights, go to **Administration | Settings** and select **Export Debug File**. If the export fails or is unavailable, see [Diagnostic Logs](../../patch-my-pc-insights/advanced-insights-log-collector.md).

<figure><img src="../../.gitbook/assets/image (2514).png" alt="Export Advanced Insights Diagnostic ZIP" width="563"><figcaption></figcaption></figure>

</details>

<details>

<summary>ConfigMgr Server</summary>

Use these for Microsoft Configuration manager (ConfigMgr) issues outside Publisher, such as in-console publishing and automatic deployment rules.

<table><thead><tr><th valign="top">Issue</th><th valign="top">Collect from</th><th valign="top">Collect</th></tr></thead><tbody><tr><td valign="top">Software update point fails to sync</td><td valign="top">Site server and SUP</td><td valign="top"><ul><li><code>WCM.log</code></li><li><code>WSUSCtrl.log</code></li><li><code>wsyncmgr.log</code></li></ul></td></tr><tr><td valign="top">Updates fail to sync with in-console publishing</td><td valign="top">Site server</td><td valign="top"><ul><li><code>SMS_ISVUPDATES_SYNCAGENT.log</code></li><li><code>WCM.log</code></li><li><code>wsyncmgr.log</code></li></ul></td></tr><tr><td valign="top">Automatic deployment rule fails</td><td valign="top">Site server</td><td valign="top"><ul><li><code>PatchDownloader.log</code></li><li><code>ruleengine.log</code></li></ul></td></tr><tr><td valign="top">Updates fail to download from the console</td><td valign="top">Computer running the console</td><td valign="top"><code>PatchDownloader.log</code></td></tr></tbody></table>

**Locations**

* Site server logs: `%ProgramFiles%\Microsoft Configuration Manager\Logs`
* `PatchDownloader.log` for automatic deployment rules: `%ProgramFiles%\SMS_CCM\Logs` on the site server
* `PatchDownloader.log` for console downloads: `%TEMP%` on the computer for the account running the console

{% hint style="info" %}
**Note**

* If the Software Update Point (SUP) is on a remote site system, `SMS_ISVUPDATES_SYNCAGENT.log` and `WSUSCtrl.log` are in `SMS\Logs` on that server.
* If `PatchDownloader.log` isn't in `%ProgramFiles%\SMS_CCM\Logs`, check `LogDirectory` under `HKLM\SOFTWARE\Microsoft\CCM\Logging\@Global` on the Site Server.
* In a Remote Desktop session, `%TEMP%` can be a numbered subfolder, such as `%TEMP%\2`.
* If Support asks, also collect `SoftwareDistribution.log` from `%ProgramFiles%\Update Services\LogFiles` on the WSUS server.
{% endhint %}

</details>

<details>

<summary>Patch My PC Cloud</summary>

For any Patch My PC (PMPC) Cloud issue, such as apps or updates that fail to publish to Intune, or apps or settings that changed unexpectedly, collect these from the Cloud portal:

* **Company ID**. Select **Settings | Company**. On the **General** tab, select the copy icon beside **Company ID**.

<figure><img src="../../.gitbook/assets/image (2476).png" alt="Obtain the Company ID" width="563"><figcaption></figcaption></figure>

* **Deployment ID**, if the issue affects a specific deployment. Select **Deployments** and **Edit** the deployment. The Deployment ID is the last part of the address in your browser, after `/deployments/deploy/`.

<figure><img src="../../.gitbook/assets/image (2493).png" alt="Obtain the Deployment ID" width="563"><figcaption></figcaption></figure>

* **`events_log_entries.csv`**. Sign in as a **Full Admin** and select **Events**. Filter by app and date, then select **Export**.

<figure><img src="../../.gitbook/assets/image (2454).png" alt="Export Cloud Portal events"><figcaption></figcaption></figure>

</details>

<details>

<summary>Patch My PC Publisher</summary>

For any Patch My PC (PMPC) Publisher issue, collect the Publisher diagnostic ZIP from the Publisher server. At the bottom of the Publisher console, select **Logs** | **Collect Logs**.

<figure><img src="../../.gitbook/assets/image (2452).png" alt="Collect Publisher Logs" width="563"><figcaption></figcaption></figure>

{% hint style="info" %}
**Note**

If Publisher connects to ConfigMgr, the ZIP includes ConfigMgr logs from the Site Server in a `SiteServer` folder. If that folder is missing (for example, because the Site Server is a different server and its logs share can't be reached), manually collect these yourself:

* `WCM.log` and `wsyncmgr.log` from `%ProgramFiles%\Microsoft Configuration Manager\Logs` on the Site Server.
* `SMSProv.log` from the SMS Provider (on a remote SMS Provider, it's in `SMS\Logs`).
{% endhint %}

</details>

## Device Issues

Use this section for issues on devices, such as apps or updates that fail to install. Collect these from the affected device. The logs are the same whether you created the apps with Publisher or Cloud.

<details>

<summary>ConfigMgr Client</summary>

Use these for applications and updates deployed with ConfigMgr.

<table><thead><tr><th width="228" valign="top">Issue</th><th valign="top">Collect</th></tr></thead><tbody><tr><td valign="top">Applications fail to install</td><td valign="top"><ul><li><code>AppDiscovery.log</code></li><li><code>AppEnforce.log</code></li><li><code>AppIntentEval.log</code></li><li><code>CAS.log</code></li><li><code>CIAgent.log</code></li><li><code>DataTransferService.log</code></li><li><code>PatchMyPC-*DetectionScript.log</code></li><li><code>PatchMyPC-ScriptRunner.log</code></li><li><code>StateMessage.log</code></li></ul></td></tr><tr><td valign="top">Updates fail to install</td><td valign="top"><ul><li><code>CAS.log</code></li><li><code>DataTransferService.log</code></li><li><code>DeltaDownload.log</code></li><li><code>ScanAgent.log</code></li><li><code>StateMessage.log</code></li><li><code>UpdatesDeployment.log</code></li><li><code>UpdatesHandler.log</code></li><li><code>UpdatesStore.log</code></li><li><code>WindowsUpdate.log</code></li><li><code>WUAHandler.log</code></li></ul><p>Also, if present:</p><ul><li><code>PatchMyPC-ScriptRunner.log</code></li><li><code>PatchMyPC-*DetectionScript.log</code></li></ul></td></tr><tr><td valign="top">Stuck at Preparing to download</td><td valign="top"><ul><li><code>CAS.log</code></li><li><code>CIAgent.log</code></li><li><code>ClientLocation.log</code></li><li><code>CMBITSManager.log</code></li><li><code>ContentTransferManager.log</code></li><li><code>DataTransferService.log</code></li><li><code>LocationServices.log</code></li><li><code>StateMessage.log</code></li><li><code>UpdatesDeployment.log</code></li><li><code>UpdatesHandler.log</code></li><li><code>UpdatesStore.log</code></li></ul><p>Alos, if present:</p><ul><li> <code>PatchMyPC-ScriptRunner.log</code></li><li><code>PatchMyPC-*DetectionScript.log</code></li></ul></td></tr><tr><td valign="top">Notifications don't appear</td><td valign="top"><ul><li><code>PatchMyPC-ScriptRunner.log</code></li><li><code>PatchMyPC-UserNotification.log</code></li></ul></td></tr></tbody></table>

**Locations**

* ConfigMgr logs: `%WinDir%\CCM\Logs`
* `PatchMyPC-ScriptRunner.log`:
  * Installed for the device: `%WinDir%\CCM\Logs`
  * Installed for a user: `%LocalAppData%\PatchMyPCLogs` in that user's profile
* `PatchMyPC-*DetectionScript.log`:
  * Installed for the device: `%WinDir%\CCM\Logs`
  * Installed for a user: `%TEMP%` in that user's profile
* `PatchMyPC-UserNotification.log`: `%ProgramData%\PatchMyPC`
* `WindowsUpdate.log`: run `Get-WindowsUpdateLog` in PowerShell. It saves the log to your desktop.

{% hint style="info" %}
**Note**

If the ConfigMgr client is installed in a different folder, check `LogDirectory` under `HKLM\SOFTWARE\Microsoft\CCM\Logging\@Global`. The ConfigMgr, ScriptRunner and detection logs are all in that folder.
{% endhint %}

</details>

<details>

<summary>Intune Client</summary>

Use these for apps and updates deployed with Microsoft Intune.

<table><thead><tr><th width="257" valign="top">Issue</th><th valign="top">Collect</th></tr></thead><tbody><tr><td valign="top">Apps or updates fail to install</td><td valign="top"><ul><li><code>AgentExecutor.log</code></li><li><code>AppActionProcessor.log</code></li><li><code>AppWorkload.log</code></li><li><code>IntuneManagementExtension.log</code></li><li><code>PatchMyPC-*DetectionScript.log</code></li><li><code>PatchMyPC-ScriptRunner.log</code></li></ul></td></tr><tr><td valign="top">Notifications don't appear</td><td valign="top"><ul><li><code>PatchMyPC-NotificationBranding.log</code></li><li><code>PatchMyPC-ScriptRunner.log</code></li><li><code>PatchMyPC-UserNotification.log</code></li></ul></td></tr></tbody></table>

**Locations**

* Intune logs: `%ProgramData%\Microsoft\IntuneManagementExtension\Logs`
* `PatchMyPC-ScriptRunner.log`:
  * Installed for the device: `%ProgramData%\PatchMyPCIntuneLogs`
  * Installed for a user: `%LocalAppData%\PatchMyPCIntuneLogs` in that user's profile
* `PatchMyPC-*DetectionScript.log`:
  * Installed for the device: `%ProgramData%\PatchMyPCIntuneLogs`
  * Installed for a user: `%TEMP%` in that user's profile
* `PatchMyPC-NotificationBranding.log`: `%ProgramData%\PatchMyPC\Notification`
* `PatchMyPC-UserNotification.log`: `%ProgramData%\PatchMyPC`

{% hint style="info" %}
**Note**

For apps installed for a user, `PatchMyPC-ScriptRunner.log` is in `%LocalAppData%\PatchMyPCIntuneLogs` and the detection logs are in `%TEMP%`. Both are in that user's profile.
{% endhint %}

</details>

<details>

<summary>Patch My PC Client</summary>

Use these for issues with the Patch My PC (PMPC) Client, including Advanced Insights for Intune data that the client collects.

<table><thead><tr><th valign="top">Issue</th><th valign="top">Collect</th></tr></thead><tbody><tr><td valign="top">Patch My PC Client fails to install</td><td valign="top"><code>PatchMyPC_Client_Installer_msi.log</code></td></tr><tr><td valign="top">Advanced Insights for Intune data is missing or out of date</td><td valign="top"><code>Client.log</code></td></tr></tbody></table>

**Locations**

* `PatchMyPC_Client_Installer_msi.log`: `%WinDir%\Temp`
* `Client.log`: `%ProgramData%\PatchMyPC\Logs`

</details>

<details>

<summary>Patch My PC Inventory Extension for ConfigMgr</summary>

Use these if Advanced Insights for ConfigMgr is missing inventory data for a device.

<table><thead><tr><th width="386" valign="top">Issue</th><th valign="top">Collect</th></tr></thead><tbody><tr><td valign="top">Device inventory data is missing or out of date</td><td valign="top"><code>InventoryExtensions.log</code></td></tr></tbody></table>

**Location**\
`%ProgramData%\PatchMyPC\Logs`

{% hint style="info" %}
**Note**

The Inventory Extension installs like any other app. If it fails to install, collect the logs for **Applications fail to install** under [ConfigMgr Client](support.md#configmgr-client).
{% endhint %}

</details>

<details>

<summary>WSUS Agent</summary>

Use these for updates deployed with WSUS without ConfigMgr.

<table><thead><tr><th width="218" valign="top">Issue</th><th valign="top">Collect</th></tr></thead><tbody><tr><td valign="top">Updates fail to install</td><td valign="top"><ul><li><code>WindowsUpdate.log</code></li><li><code>WindowsUpdateClient/Operational</code> events saved as <code>.evtx</code></li></ul><p>Also, if present:</p><ul><li><code>PatchMyPC-ScriptRunner.log</code></li><li><code>PatchMyPC-*DetectionScript.log</code></li></ul></td></tr></tbody></table>

**Locations**

* `WindowsUpdate.log`: run `Get-WindowsUpdateLog` in PowerShell. It saves the log to your desktop.
* `PatchMyPC-ScriptRunner.log`: `%WinDir%\CCM\Logs`
* Events: in Event Viewer, go to **Applications and Services Logs > Microsoft > Windows > WindowsUpdateClient > Operational**. Right-click **Operational** and select **Save All Events As**.

<figure><img src="../../.gitbook/assets/image (2552).png" alt="Save Windows Update Client Events" width="563"><figcaption></figcaption></figure>

</details>

## Share Logs with Support

After you collect the logs, send them to Support in one ZIP file.

1. Add the logs to a ZIP file. Include any rolled-over copies, which start with the same name.
2. Send the ZIP file to Support:
   * For a new issue, [open a support case](https://patchmypc.com/technical-support/) and attach the ZIP file.
   * For an existing case, reply to the case email and attach the ZIP file.

If the ZIP file is too large to attach, see [Share Large Files](support.md#share-large-files).

{% hint style="info" %}
**Note**

* Rolled-over logs have a different ending, for example, `AppEnforce.lo_` in ConfigMgr and `AppWorkload-20261206-011244.log` in Intune.
* Logs can include server, device, and user names. Review them before sharing them if your organization requires it.
{% endhint %}

### Share Large Files

If the ZIP file is too large to attach to the case:

1. Go to [patchmypc.com/share](https://patchmypc.com/share).
2. Enter your first and last name. Use the same name as on your support case, or the name you'll use when you [open a support case](https://patchmypc.com/technical-support/).
3. Upload the ZIP file.

## See Also

* [Management Platform Logs](management-platform/)
* [Product Logs and Events](product-logs-events/)
