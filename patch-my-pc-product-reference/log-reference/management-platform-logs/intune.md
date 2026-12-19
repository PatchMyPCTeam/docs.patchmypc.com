# Intune

_Applies to: Microsoft Intune_

## Client Logs

### Intune App Installation Logs

The Intune Management Extension writes these Win32 app installation logs on each managed device.

**Location**\
`%ProgramData%\Microsoft\IntuneManagementExtension\Logs`

| File                            | What it shows                                                                           |
| ------------------------------- | --------------------------------------------------------------------------------------- |
| `AppWorkload.log`               | Win32 app download, requirement, detection and installation activity.                   |
| `AppActionProcessor.log`        | Each app's assignment intent and the action Intune takes, such as install or no action. |
| `AgentExecutor.log`             | PowerShell detection and requirement script runs, including script output and errors.   |
| `IntuneManagementExtension.log` | Intune Management Extension check-ins and policy processing.                            |

{% hint style="info" %}
**Note**

Apps deployed by Patch My PC use PowerShell detection and requirement scripts.
{% endhint %}

For Patch My PC installation, detection and notification logs, see [Patch My PC ScriptRunner](../product-logs-and-events/patch-my-pc-scriptrunner.md).

## See Also

* Win32 app management in Microsoft Intune
* Collect diagnostics from a Windows device
* Patch My PC ScriptRunner
* Patch My PC Cloud
