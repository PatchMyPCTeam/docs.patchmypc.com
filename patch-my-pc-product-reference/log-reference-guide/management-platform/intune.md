# Microsoft Intune Logs for Patch My PC Troubleshooting

_Applies to: Microsoft Intune_

## Client Logs

### Intune App Installation Logs

The Intune Management Extension writes these Win32 app installation logs on each managed device.

**Location**\
`%ProgramData%\Microsoft\IntuneManagementExtension\Logs`

<table><thead><tr><th width="291.2222900390625">File</th><th>What it shows</th></tr></thead><tbody><tr><td><code>AppWorkload.log</code></td><td>Win32 app download, requirement, detection and installation activity.</td></tr><tr><td><code>AppActionProcessor.log</code></td><td>Each app's assignment intent and the action Intune takes, such as install or no action.</td></tr><tr><td><code>AgentExecutor.log</code></td><td>PowerShell detection and requirement script runs, including script output and errors.</td></tr><tr><td><code>IntuneManagementExtension.log</code></td><td>Intune Management Extension check-ins and policy processing.</td></tr></tbody></table>

{% hint style="info" %}
**Note**

Apps deployed by Patch My PC use PowerShell detection and requirement scripts.
{% endhint %}

For Patch My PC installation, detection and notification logs, see [Patch My PC ScriptRunner](../product-logs-events/scriptrunner.md).

## See Also

* [Patch My PC ScriptRunner logs](../product-logs-events/scriptrunner.md)
* [Patch My PC Cloud logs and events](../product-logs-events/cloud.md)
* [Win32 app management in Microsoft Intune](https://learn.microsoft.com/intune/app-management/deployment/win32)
* [Collect diagnostics from a Windows device](https://learn.microsoft.com/intune/device-management/actions/collect-diagnostics)
