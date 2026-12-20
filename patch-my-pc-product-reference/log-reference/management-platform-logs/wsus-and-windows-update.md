# WSUS and Windows Update

_Applies to: WSUS, Windows Update Agent_

## Server Logs

### WSUS Server Logs

WSUS writes this log on the WSUS server.

**Location**\
`%ProgramFiles%\Update Services\LogFiles`

| File                       | What it shows                                                           |
| -------------------------- | ----------------------------------------------------------------------- |
| `SoftwareDistribution.log` | WSUS service activity, including synchronization and update publishing. |

{% hint style="info" %}
**Note**

This log can grow very large. When it reaches its size limit, WSUS renames it to `SoftwareDistribution.log.old` and starts a new log. Collect both, if present.
{% endhint %}

## Client Logs

### Windows Update Agent Logs

The Windows Update Agent writes trace files on each device. They aren't readable as written.

**Location**\
`%WinDir%\Logs\WindowsUpdate`

| File                              | What it shows                                                |
| --------------------------------- | ------------------------------------------------------------ |
| `WindowsUpdate.<date>.<time>.etl` | Windows Update Agent scan, download and installation traces. |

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
Event Viewer, **Applications and Services Logs > Microsoft > Windows > WindowsUpdateClient > Operational**. Right-click **Operational** and select **Save All Events As**.

| Event log                         | What it shows                                                                   |
| --------------------------------- | ------------------------------------------------------------------------------- |
| `WindowsUpdateClient/Operational` | Scan, download and installation results for each update, including error codes. |

<figure><img src="../../../.gitbook/assets/image (2561).png" alt="Obtain Windows Update Client Event Logs" width="563"><figcaption></figcaption></figure>

{% hint style="info" %}
**Note**

Updates published with customizations can include Patch My PC ScriptRunner. If an update includes it, see [Patch My PC ScriptRunner](../product-logs-and-events/patch-my-pc-scriptrunner.md) for installation and notification logs.
{% endhint %}

## See Also

* [ConfigMgr logs](configuration-manager.md)
* [Patch My PC Publisher logs and events](../product-logs-and-events/patch-my-pc-publisher.md)
* [Patch My PC ScriptRunner logs](../product-logs-and-events/patch-my-pc-scriptrunner.md)
* [Windows Update log files](https://learn.microsoft.com/windows/deployment/update/windows-update-logs)
* [Get-WindowsUpdateLog](https://learn.microsoft.com/powershell/module/windowsupdate/get-windowsupdatelog)
