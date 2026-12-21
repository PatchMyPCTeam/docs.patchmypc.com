# Microsoft WSUS and Windows Update Logs for Patch My PC Troubleshooting

_Applies to: WSUS, Windows Update Agent_

## Server Logs

### WSUS Server Logs

Microsoft Windows Server Update Services (WSUS) writes this log on the WSUS server.

**Location**\
`%ProgramFiles%\Update Services\LogFiles`

<table><thead><tr><th width="236.7777099609375">File</th><th>What it shows</th></tr></thead><tbody><tr><td><code>SoftwareDistribution.log</code></td><td>WSUS service activity, including synchronization and update publishing.</td></tr></tbody></table>

{% hint style="info" %}
**Note**

This log can grow very large. When it reaches its size limit, WSUS renames it to `SoftwareDistribution.log.old` and starts a new log. Collect both, if present.
{% endhint %}

## Client Logs

### Windows Update Agent Logs

The Windows Update Agent writes trace files on each device. They aren't readable as written.

**Location**\
`%WinDir%\Logs\WindowsUpdate`

<table><thead><tr><th width="302.3333740234375">File</th><th>What it shows</th></tr></thead><tbody><tr><td><code>WindowsUpdate.&#x3C;date>.&#x3C;time>.etl</code></td><td>Windows Update Agent scan, download and installation traces.</td></tr></tbody></table>

To merge the trace files into a readable log, run this command in PowerShell:

```powershell
Get-WindowsUpdateLog
```

The command saves `WindowsUpdate.log` to your desktop.

{% hint style="info" %}
**Note**

* `WindowsUpdate.log` is a snapshot. Run the command again to include newer activity.
* To also create the Update Orchestrator and notification logs, run `Get-WindowsUpdateLog -IncludeAllLogs`. This creates a folder on your desktop with `WindowsUpdate.log`, `USO.log` and `UX.log`.
{% endhint %}

### Windows Update Events

The Windows Update Agent also writes events on each device.

**Location**\
Event Viewer, **Applications and Services Logs | Microsoft | Windows | WindowsUpdateClient | Operational**. Right-click **Operational** and select **Save All Events As**.

<table><thead><tr><th width="301.22216796875">Event log</th><th>What it shows</th></tr></thead><tbody><tr><td><code>WindowsUpdateClient/Operational</code></td><td>Scan, download, and installation results for each update, including error codes.</td></tr></tbody></table>

<figure><img src="../../../.gitbook/assets/image (2561).png" alt="Obtain Windows Update Client Event Logs" width="563"><figcaption></figcaption></figure>

{% hint style="info" %}
**Note**

Updates published with customizations can include Patch My PC ScriptRunner. If an update includes it, see [Patch My PC ScriptRunner](../product-logs-events/scriptrunner.md) for installation and notification logs.
{% endhint %}

## See Also

* [ConfigMgr logs](configuration-manager.md)
* [Patch My PC Publisher logs and events](../product-logs-events/publisher.md)
* [Patch My PC ScriptRunner logs](../product-logs-events/scriptrunner.md)
* [Windows Update log files](https://learn.microsoft.com/windows/deployment/update/windows-update-logs)
* [Get-WindowsUpdateLog](https://learn.microsoft.com/powershell/module/windowsupdate/get-windowsupdatelog)
