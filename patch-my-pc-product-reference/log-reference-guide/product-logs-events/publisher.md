# Patch My PC Publisher Logs and Events

_Applies to: Patch My PC Publisher_

## Server Logs <a href="#publisher-server-logs" id="publisher-server-logs"></a>

### Diagnostic Logs <a href="#publisher-diagnostic-logs" id="publisher-diagnostic-logs"></a>

In the Patch My PC (PMPC) Publisher console, select **Logs | Collect Logs** and choose where to save the ZIP. The filename includes `PMPCPublisherDiagFiles-` and the date and time.

<figure><img src="../../../.gitbook/assets/image (2452).png" alt="Collect Publisher Logs" width="563"><figcaption></figcaption></figure>

<table><thead><tr><th width="224" valign="top">Where you run the console</th><th valign="top">What the ZIP contains</th></tr></thead><tbody><tr><td valign="top">On the Publisher server</td><td valign="top">The folders in the table below.</td></tr><tr><td valign="top">On a remote workstation</td><td valign="top">A <code>UI-&#x3C;ComputerName></code> folder with your console logs from the workstation, and <code>Service.zip</code> with the folders in the next table, collected on the Publisher server.</td></tr></tbody></table>

<table data-search="false"><thead><tr><th width="209" valign="top">Folder</th><th valign="top">What it contains</th></tr></thead><tbody><tr><td valign="top"><code>PatchMyPC</code></td><td valign="top">Download and publishing history and settings files.</td></tr><tr><td valign="top"><code>Service Logs</code></td><td valign="top">Publisher service logs, including rolled-over logs.</td></tr><tr><td valign="top"><code>User Logs\&#x3C;UserName></code></td><td valign="top">Console logs for each user who ran the console on the Publisher server.</td></tr><tr><td valign="top"><code>Backups</code></td><td valign="top">Settings backups and earlier publishing history.</td></tr><tr><td valign="top"><code>UpdateServices</code></td><td valign="top"><code>SoftwareDistribution.log</code> and <code>SoftwareDistribution.log.old</code>, if WSUS is on the Publisher server.</td></tr><tr><td valign="top"><code>SiteServer</code></td><td valign="top"><ul><li><code>wsyncmgr.log</code></li><li><code>WSUSCtrl.log</code></li><li><code>WCM.log</code></li><li><code>ruleengine.log</code></li><li><code>SMS_ISVUPDATES_SYNCAGENT.log</code></li><li><code>SMSProv.log</code>, if Publisher connects to ConfigMgr.</li></ul></td></tr><tr><td valign="top"><code>Client</code></td><td valign="top"><code>PatchDownloader.log</code> from the ConfigMgr Client on the Publisher server, if installed.</td></tr></tbody></table>

{% hint style="info" %}
**Note**

If the remote console can't retrieve the service logs, the ZIP contains only your console logs and a `SERVICE-LOGS-UNAVAILABLE.txt` file, and Publisher displays a warning. To get the service logs, select **Logs > Collect Logs** on the Publisher server.
{% endhint %}

### Publishing Logs <a href="#publisher-publishing-logs" id="publisher-publishing-logs"></a>

The Publisher service writes these files on the server.

**Location**\
`%ProgramFiles%\Patch My PC\Patch My PC Publishing Service\Logs`

The Publisher service writes its main log to this folder on the server.

<table><thead><tr><th width="180.11114501953125" valign="top">File</th><th valign="top">What it shows</th></tr></thead><tbody><tr><td valign="top"><code>PatchMyPC.log</code></td><td valign="top">Service startup and a timeline of activity across components.</td></tr><tr><td valign="top"><code>PatchMyPC.lo_</code></td><td valign="top">An earlier copy of the main log, when available.</td></tr></tbody></table>

{% hint style="info" %}
**Note**

These paths assume the default installation folder. Older versions store the main log directly in `%ProgramFiles%\Patch My PC\Patch My PC Publishing Service`.
{% endhint %}

### Publisher Component Logs <a href="#publisher-publisher-v3-component-logs" id="publisher-publisher-v3-component-logs"></a>

Publisher also writes a log per component to the same folder. Component logs can contain debug entries not found in the main log. In CMTrace, use the **Component** column to identify the matching file.

**Location**\
`%ProgramFiles%\Patch My PC\Patch My PC Publishing Service\Logs`

To open it from the console, select **Logs | Open Logs Folder**.

<figure><img src="../../../.gitbook/assets/image (2578).png" alt="Open Logs Folder" width="563"><figcaption></figcaption></figure>

{% hint style="info" %}
**Note**

For earlier activity, look for the same filename with a date and time, such as `PatchMyPC-UiSession-YYYY-MM-DD_HH-MM-SS.log`, or a `.lo_` extension. Check the timestamps inside the file.
{% endhint %}

**Intune, ConfigMgr and WSUS**

<table><thead><tr><th width="251.22222900390625" valign="top">File</th><th valign="top">What it shows</th></tr></thead><tbody><tr><td valign="top"><code>PatchMyPC-Intune.log</code></td><td valign="top">Intune sign-in attempts, Microsoft Graph requests, tenant checks and cached app metadata.</td></tr><tr><td valign="top"><code>PatchMyPC-ConfigMgr.log</code></td><td valign="top">SMS Provider connections, heartbeat checks, Site Database queries, and content distribution.</td></tr><tr><td valign="top"><code>PatchMyPC-WSUS.log</code></td><td valign="top">WSUS connection tests, administration tool checks and maintenance tasks.</td></tr><tr><td valign="top"><code>PatchMyPC-Migration.log</code></td><td valign="top">Migration service connections, retries and app migrations from ConfigMgr to Intune.</td></tr></tbody></table>

**Synchronization and publishing**

<table><thead><tr><th width="263.4444580078125" valign="top">File</th><th valign="top">What it shows</th></tr></thead><tbody><tr><td valign="top"><code>PatchMyPC-Sync.log</code></td><td valign="top">Service startup, sync schedules, run status, Intune metadata sync and republished updates.</td></tr><tr><td valign="top"><code>PatchMyPC-Products.log</code></td><td valign="top">Catalog imports, product matching and architecture selection.</td></tr><tr><td valign="top"><code>PatchMyPC-Download.log</code></td><td valign="top">Content downloads, proxy use, timeouts, retries and file cache activity.</td></tr><tr><td valign="top"><code>PatchMyPC-Publishing.log</code></td><td valign="top">Publishing order, priorities and actions for Intune, ConfigMgr and WSUS.</td></tr><tr><td valign="top"><code>PatchMyPC-Certificate.log</code></td><td valign="top">Signing certificates, file signing, certificate validation and settings encryption.</td></tr><tr><td valign="top"><code>PatchMyPC-Notifications.log</code></td><td valign="top">Email and webhook delivery, sync reports and scheduled digests.</td></tr></tbody></table>

**Console and remote access**

<table><thead><tr><th width="266.77777099609375" valign="top">File</th><th valign="top">What it shows</th></tr></thead><tbody><tr><td valign="top"><code>PatchMyPC-UI.log</code></td><td valign="top">Console launches, feature use, dialogs and display preferences.</td></tr><tr><td valign="top"><code>PatchMyPC-UiSession.log</code></td><td valign="top">Remote console session checks, renewals, ownership changes and session closures.</td></tr><tr><td valign="top"><code>PatchMyPC-ConfigApi.log</code></td><td valign="top">Configuration API startup, requests, permission checks and heartbeats.</td></tr><tr><td valign="top"><code>PatchMyPC-Auth.log</code></td><td valign="top">Patch My PC and Microsoft Entra sign-ins and token requests.</td></tr><tr><td valign="top"><code>PatchMyPC-Cloud.log</code></td><td valign="top">Requests to Patch My PC cloud services and file uploads.</td></tr><tr><td valign="top"><code>PatchMyPC-Settings.log</code></td><td valign="top">Settings loaded or saved, default values and features disabled in the registry.</td></tr></tbody></table>

**Service and diagnostics**

<table data-search="false"><thead><tr><th width="271.22216796875" valign="top">File</th><th valign="top">What it shows</th></tr></thead><tbody><tr><td valign="top"><code>PatchMyPC-Core.log</code></td><td valign="top">Service startup, component load times and proxy selection.</td></tr><tr><td valign="top"><code>PatchMyPC-Jobs.log</code></td><td valign="top">Jobs queued, started or cancelled by Publisher.</td></tr><tr><td valign="top"><code>PatchMyPC-Resiliency.log</code></td><td valign="top">Background message processing, including migration messages and connections to the inbox database.</td></tr><tr><td valign="top"><code>PatchMyPC-License.log</code></td><td valign="top">License checks, access to features and trial catalog use.</td></tr><tr><td valign="top"><code>PatchMyPC-SelfUpdate.log</code></td><td valign="top">Publisher update checks, rollout decisions and installer launches.</td></tr><tr><td valign="top"><code>PatchMyPC-Libraries.log</code></td><td valign="top">File and database operations, catalog extraction, backup cleanup and MSI activity.</td></tr><tr><td valign="top"><code>PatchMyPC-Diagnostics.log</code></td><td valign="top">Diagnostic ZIP creation, network connectivity checks, response times and connection failures.</td></tr><tr><td valign="top"><code>PatchMyPC-Audit.log</code></td><td valign="top">Which requests Publisher audited or skipped, event IDs and errors writing audit records.</td></tr></tbody></table>

### Download and Publishing History <a href="#publisher-download-and-publishing-history" id="publisher-download-and-publishing-history"></a>

The Publisher service writes these files on the server.

**Location**\
`%ProgramFiles%\Patch My PC\Patch My PC Publishing Service`

<table><thead><tr><th valign="top">File</th><th valign="top">What it shows</th></tr></thead><tbody><tr><td valign="top"><code>PatchMyPC-DownloadHistory.csv</code></td><td valign="top">Content download history.</td></tr><tr><td valign="top"><code>PatchMyPC-PublishingHistory.csv</code></td><td valign="top">Publishing history.</td></tr></tbody></table>

### Windows Event Log <a href="#publisher-windows-event-log" id="publisher-windows-event-log"></a>

Open **Event Viewer** on the Publisher server.

* **Publishing service events**\
  Open **Applications and Services Logs | Patch My PC Publishing Service** to see synchronization results, publishing activity, and service errors.

<figure><img src="../../../.gitbook/assets/image (2588).png" alt="Patch My PC Publishing Service events" width="563"><figcaption></figcaption></figure>

* **Audit events**\
  Open **Windows Logs | Application** to see who changed what and when. Select **Filter Current Log**, choose `PatchMyPcService` under **Event sources**, and select **OK**.

<figure><img src="../../../.gitbook/assets/image (2593).png" alt="PatchMyPCService filtered Application events" width="563"><figcaption></figcaption></figure>

* **Export events**\
  In either log, select **Filter Current Log**, set the time range and select **OK**. Right-click the log, select **Save Filtered Log File As**, and save the file in `.evtx` format.

<figure><img src="../../../.gitbook/assets/image (2595).png" alt="Export filtered events" width="563"><figcaption></figcaption></figure>

<details>

<summary>Publisher event IDs</summary>

Check the **Source** and **Event ID** together. Some IDs, such as `3009`, can appear in both logs.

<table data-search="false"><thead><tr><th width="126" valign="top">Event ID</th><th valign="top">What it shows</th></tr></thead><tbody><tr><td valign="top"><code>1000</code></td><td valign="top">Synchronization started.</td></tr><tr><td valign="top"><code>1001</code></td><td valign="top">Publisher requested a read lock.</td></tr><tr><td valign="top"><code>1002</code></td><td valign="top">Publisher requested a write lock.</td></tr><tr><td valign="top"><code>1003</code></td><td valign="top">Publisher released a read lock.</td></tr><tr><td valign="top"><code>1004</code></td><td valign="top">Publisher released a write lock.</td></tr><tr><td valign="top"><code>2000</code></td><td valign="top">Publisher published, revised or expired a WSUS update.</td></tr><tr><td valign="top"><code>3000</code></td><td valign="top">Publisher could not publish, revise or expire a WSUS update.</td></tr><tr><td valign="top"><code>3001</code></td><td valign="top">Synchronization failed.</td></tr><tr><td valign="top"><code>3002</code></td><td valign="top">Publisher detected a license problem.</td></tr><tr><td valign="top"><code>3003</code></td><td valign="top">Publisher could not verify the catalog signature.</td></tr><tr><td valign="top"><code>3004</code></td><td valign="top">Publisher could not publish or update a ConfigMgr application.</td></tr><tr><td valign="top"><code>3006</code></td><td valign="top">Publisher could not publish or update an Intune app.</td></tr><tr><td valign="top"><code>3007</code></td><td valign="top">Publisher could not publish or revise an Intune update.</td></tr><tr><td valign="top"><code>3008</code></td><td valign="top">The downloaded catalog has an older signing date than the existing catalog.</td></tr><tr><td valign="top"><code>3009</code></td><td valign="top">Publisher saved the settings.</td></tr><tr><td valign="top"><code>3010</code></td><td valign="top">Publisher could not save the settings.</td></tr><tr><td valign="top"><code>3011</code></td><td valign="top">A console session was taken over or forcibly disconnected.</td></tr><tr><td valign="top"><code>3012</code></td><td valign="top">The Publisher console opened.</td></tr><tr><td valign="top"><code>3015</code></td><td valign="top">Publisher created a missing permissions group.</td></tr><tr><td valign="top"><code>3019</code></td><td valign="top">A change was made through the Publisher console.</td></tr><tr><td valign="top"><code>3023</code></td><td valign="top">Publisher applied a self-update.</td></tr><tr><td valign="top"><code>3024</code></td><td valign="top">An additional content file was uploaded.</td></tr><tr><td valign="top"><code>3028</code></td><td valign="top">The email OAuth permission test failed.</td></tr><tr><td valign="top"><code>3030</code></td><td valign="top">The Publisher console closed.</td></tr><tr><td valign="top"><code>4000</code></td><td valign="top">Publisher published or updated a ConfigMgr application.</td></tr><tr><td valign="top"><code>5000</code></td><td valign="top">Publisher published or updated an Intune app.</td></tr><tr><td valign="top"><code>6000</code></td><td valign="top">Publisher published or revised an Intune update.</td></tr><tr><td valign="top"><code>9000</code></td><td valign="top">Synchronization ended. The event may include the duration and publishing totals.</td></tr><tr><td valign="top"><code>9001</code></td><td valign="top">Publisher could not create or write to a log file.</td></tr><tr><td valign="top"><code>9002</code> to <code>9005</code></td><td valign="top">A synchronization or background service error occurred.</td></tr></tbody></table>

</details>

## See Also <a href="#publisher-see-also" id="publisher-see-also"></a>

* [Configuration Manager logs](../management-platform/configuration-manager.md)
* [WSUS and Windows Update logs](../management-platform/wsus-windows-update.md)
