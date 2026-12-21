# Microsoft Configuration Manager Logs for Patch My PC Troubleshooting

_Applies to: Microsoft Configuration Manager_

## Server Logs

### Application Management Logs

The SMS Provider component of Microsoft Configuration Manager (ConfigMgr) writes this log when applications are created or updated, including by Patch My PC (PMPC) Publisher.

**Location**\
`%ProgramFiles%\Microsoft Configuration Manager\Logs`

<table><thead><tr><th width="132.88885498046875" valign="top">File</th><th valign="top">What it shows</th></tr></thead><tbody><tr><td valign="top"><code>SMSProv.log</code></td><td valign="top">SMS Provider access to the Site Database, including application changes.</td></tr></tbody></table>

{% hint style="info" %}
**Note**

If the SMS Provider is on a remote Site System, check the `SMS\Logs` folder on that server.
{% endhint %}

### Update Synchronization Logs

ConfigMgr writes these logs on the Site Server when it synchronizes and deploys software updates.

**Location**\
`%ProgramFiles%\Microsoft Configuration Manager\Logs`

<table><thead><tr><th width="278" valign="top">File</th><th valign="top">What it shows</th></tr></thead><tbody><tr><td valign="top"><code>wsyncmgr.log</code></td><td valign="top">Software update synchronization with WSUS.</td></tr><tr><td valign="top"><code>WCM.log</code></td><td valign="top">Software Update Point (SUP) configuration, and the categories, classifications, and languages it subscribes to.</td></tr><tr><td valign="top"><code>SMS_ISVUPDATES_SYNCAGENT.log</code></td><td valign="top">Third-party catalog synchronization when catalogs are added in the ConfigMgr console.</td></tr><tr><td valign="top"><code>ruleengine.log</code></td><td valign="top">Automatic deployment rule runs, including update selection, content download and deployment creation.</td></tr></tbody></table>

{% hint style="info" %}
**Note**

`SMS_ISVUPDATES_SYNCAGENT.log` exists only if you add third-party catalogs in the ConfigMgr console. It's on the top-level SUP. If that role is on a remote site system, check the `SMS\Logs` folder on that server.

If you publish updates to WSUS with PMPC Publisher, ConfigMgr picks them up during the SUP sync. See `wsyncmgr.log`.
{% endhint %}

### Update Download Logs

ConfigMgr writes `PatchDownloader.log` when it downloads software updates. Its location depends on how the download starts.

<table><thead><tr><th width="244.33331298828125" valign="top">Download</th><th valign="top">Location</th></tr></thead><tbody><tr><td valign="top">Manual, from the console</td><td valign="top"><code>%TEMP%</code> on the computer running the console</td></tr><tr><td valign="top">Automatic deployment rule</td><td valign="top">The CCM log folder on the Site Server, usually <code>%ProgramFiles%\SMS_CCM\Logs</code></td></tr></tbody></table>

{% hint style="success" %}
**Tip**

* To find the CCM log folder on the Site Server, check `LogDirectory` under `HKLM\SOFTWARE\Microsoft\CCM\Logging\@Global`.
* In a Remote Desktop session, `%TEMP%` can be a numbered subfolder, such as `%TEMP%\2`.
{% endhint %}

## Client Logs

### Application Installation Logs

The ConfigMgr client writes these application logs on each device.

**Location**\
`%WinDir%\CCM\Logs`

<table><thead><tr><th width="184.22222900390625" valign="top">File</th><th valign="top">What it shows</th></tr></thead><tbody><tr><td valign="top"><code>AppDiscovery.log</code></td><td valign="top">Application detection results.</td></tr><tr><td valign="top"><code>AppIntentEval.log</code></td><td valign="top">Current and intended state of each application, including requirements and dependencies.</td></tr><tr><td valign="top"><code>AppEnforce.log</code></td><td valign="top">Install and uninstall commands and their exit codes.</td></tr></tbody></table>

{% hint style="info" %}
**Note**

For Patch My PC installation, detection and notification logs, see [Patch My PC ScriptRunner](../product-logs-events/scriptrunner.md).
{% endhint %}

### Software Update Installation Logs

The ConfigMgr client writes these software update logs on each device.

**Location**\
`%WinDir%\CCM\Logs`

<table><thead><tr><th width="216.22222900390625" valign="top">File</th><th valign="top">What it shows</th></tr></thead><tbody><tr><td valign="top"><code>ScanAgent.log</code></td><td valign="top">Software update scan requests and the WSUS server used.</td></tr><tr><td valign="top"><code>WUAHandler.log</code></td><td valign="top">Windows Update Agent searches for software updates.</td></tr><tr><td valign="top"><code>UpdatesDeployment.log</code></td><td valign="top">Update deployments, including activation, evaluation and enforcement.</td></tr><tr><td valign="top"><code>UpdatesHandler.log</code></td><td valign="top">Update compliance scans, downloads and installations.</td></tr><tr><td valign="top"><code>UpdatesStore.log</code></td><td valign="top">Compliance status of each update after a scan.</td></tr><tr><td valign="top"><code>DeltaDownload.log</code></td><td valign="top">Express update and Delivery Optimization downloads.</td></tr></tbody></table>

{% hint style="info" %}
**Note**

See [WSUS and Windows Update](wsus-windows-update.md) for more Windows Update Agent logs and events.
{% endhint %}

### Content and Status Logs

The ConfigMgr client writes these logs on each device for both applications and software updates.

**Location**\
`%WinDir%\CCM\Logs`

<table data-search="false"><thead><tr><th width="256.22222900390625" valign="top">File</th><th valign="top">What it shows</th></tr></thead><tbody><tr><td valign="top"><code>LocationServices.log</code></td><td valign="top">Management Point (MP), SUP, and distribution point lookups.</td></tr><tr><td valign="top"><code>ClientLocation.log</code></td><td valign="top">Client site assignment.</td></tr><tr><td valign="top"><code>CAS.log</code></td><td valign="top">Content requests and the client cache.</td></tr><tr><td valign="top"><code>ContentTransferManager.log</code></td><td valign="top">BITS and SMB download scheduling.</td></tr><tr><td valign="top"><code>DataTransferService.log</code></td><td valign="top">BITS transfers for policy and content.</td></tr><tr><td valign="top"><code>CMBITSManager.log</code></td><td valign="top">BITS jobs on the device.</td></tr><tr><td valign="top"><code>CIAgent.log</code></td><td valign="top">Compliance evaluation for applications and software updates.</td></tr><tr><td valign="top"><code>StateMessage.log</code></td><td valign="top">State messages sent to the MP, including software update status.</td></tr></tbody></table>

{% hint style="info" %}
**Note**

The client log folder is `%WinDir%\CCM\Logs` unless the client was installed to a different folder. To confirm, check `LogDirectory` under `HKLM\SOFTWARE\Microsoft\CCM\Logging\@Global`.
{% endhint %}

## See Also

* [Patch My PC Publisher logs and events](../product-logs-events/publisher.md)
* [Patch My PC ScriptRunner logs](../product-logs-events/scriptrunner.md)
* [WSUS and Windows Update logs and events](wsus-windows-update.md)
* [Configuration Manager log file reference](https://learn.microsoft.com/intune/configmgr/core/plan-design/hierarchy/log-files)
