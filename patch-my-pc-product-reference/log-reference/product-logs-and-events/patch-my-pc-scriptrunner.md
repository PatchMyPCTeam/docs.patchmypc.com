# Patch My PC ScriptRunner

_Applies to: Patch My PC ScriptRunner_

## Client Logs

### ScriptRunner Log

`PatchMyPC-ScriptRunner.log` records app installations, updates and uninstalls on the device.

<table><thead><tr><th width="119" valign="top">Deployment</th><th width="311">System installation</th><th valign="top">User installation</th></tr></thead><tbody><tr><td valign="top">Intune</td><td><code>%ProgramData%\PatchMyPCIntuneLogs</code></td><td valign="top"><code>%LocalAppData%\PatchMyPCIntuneLogs</code></td></tr><tr><td valign="top">ConfigMgr</td><td><code>%WinDir%\CCM\Logs</code></td><td valign="top"><code>%LocalAppData%\PatchMyPCLogs</code></td></tr><tr><td valign="top">WSUS</td><td><code>%WinDir%\CCM\Logs</code></td><td valign="top">N/A</td></tr></tbody></table>

{% hint style="info" %}
**Note**

* **ConfigMgr:** ScriptRunner writes to the ConfigMgr client's log folder. This is `%WinDir%\CCM\Logs` unless the client was installed to a different folder. To confirm, check `LogDirectory` under `HKLM\SOFTWARE\Microsoft\CCM\Logging\@Global`.
* **WSUS:** On devices without the ConfigMgr client, ScriptRunner creates `%WinDir%\CCM\Logs` and writes there.
* **User installations:** `%LocalAppData%` is in the affected user's profile, `C:\Users\<username>\AppData\Local`.
{% endhint %}

### Detection Script Logs

Detection scripts record whether an app or update is installed on the device. Each type of app writes its own log.

<table><thead><tr><th width="473" valign="top">File</th><th valign="top">What it shows</th></tr></thead><tbody><tr><td valign="top"><code>PatchMyPC-SoftwareDetectionScript.log</code></td><td valign="top">App detection results.</td></tr><tr><td valign="top"><code>PatchMyPC-SoftwareUpdateDetectionScript.log</code></td><td valign="top">Update detection results.</td></tr><tr><td valign="top"><code>PatchMyPC-CustomSoftwareDetectionScript.log</code></td><td valign="top">Custom app detection results.</td></tr><tr><td valign="top"><code>PatchMyPC-CustomSoftwareUpdateDetectionScript.log</code></td><td valign="top">Custom update detection results.</td></tr><tr><td valign="top"><code>PatchMyPC-ExternalSoftwareDetectionScript.log</code></td><td valign="top">WinGet app detection results.</td></tr><tr><td valign="top"><code>PatchMyPC-ExternalSoftwareUpdateDetectionScript.log</code></td><td valign="top">WinGet update detection results.</td></tr></tbody></table>

<table><thead><tr><th width="159" valign="top">Deployment</th><th width="361" valign="top">System installation</th><th valign="top">User installation</th></tr></thead><tbody><tr><td valign="top">Intune</td><td valign="top"><code>%ProgramData%\PatchMyPCIntuneLogs</code></td><td valign="top"><code>%TEMP%</code></td></tr><tr><td valign="top">ConfigMgr</td><td valign="top"><code>%WinDir%\CCM\Logs</code></td><td valign="top"><code>%TEMP%</code></td></tr><tr><td valign="top">WSUS</td><td valign="top">Not applicable</td><td valign="top">N/A</td></tr></tbody></table>

{% hint style="info" %}
**Note**

* **ConfigMgr:** Detection scripts use the same client log folder as ScriptRunner. Check `LogDirectory` under `HKLM\SOFTWARE\Microsoft\CCM\Logging\@Global`.
* **User installations:** `%TEMP%` is in the targeted user's profile, `C:\Users\<username>\AppData\Local\Temp`.
{% endhint %}

### Installer Logs

When installation logging is enabled, check these default folders on the affected device for logs from the app's installer.

<table><thead><tr><th width="122" valign="top">Deployment</th><th valign="top">System installation</th><th valign="top">User installation</th></tr></thead><tbody><tr><td valign="top">Intune</td><td valign="top"><code>%ProgramData%\PatchMyPCInstallLogs</code></td><td valign="top"><code>%LocalAppData%\PatchMyPCIntuneLogs</code></td></tr><tr><td valign="top">ConfigMgr</td><td valign="top"><code>%WinDir%\CCM\Logs\PatchMyPCInstallLogs</code></td><td valign="top"><code>%LocalAppData%\PatchMyPCLogs</code></td></tr><tr><td valign="top">WSUS</td><td valign="top"><code>%WinDir%\CCM\Logs\PatchMyPCInstallLogs</code></td><td valign="top">N/A</td></tr></tbody></table>

{% hint style="info" %}
**Note**

* **Patch My PC Cloud** enables installation logging by default for apps whose installers support it.
* In **Patch My PC Publisher**, check **Manage Installation Logging > Folder Path** for a custom location. For more detail, select **Enable verbose logging for MSI installation** if the installer supports it.
{% endhint %}

### User Notification Logs

ScriptRunner logs the notifications it shows to users, such as conflicting-process prompts and post-install messages. The log location depends on the notification branding used.

<table><thead><tr><th width="206" valign="top">Product</th><th width="114" valign="top">Branding</th><th valign="top">Log</th></tr></thead><tbody><tr><td valign="top">Patch My PC Publisher</td><td valign="top">Classic</td><td valign="top"><code>%ProgramData%\PatchMyPC\PatchMyPC-UserNotification.log</code></td></tr><tr><td valign="top">Patch My PC Cloud</td><td valign="top">Classic</td><td valign="top"><code>%ProgramData%\PatchMyPC\PatchMyPC-UserNotification.log</code></td></tr><tr><td valign="top">Patch My PC Cloud</td><td valign="top">Modern</td><td valign="top"><code>PatchMyPC-ScriptRunner.log</code> (see <a href="patch-my-pc-scriptrunner.md#scriptrunner-log">ScriptRunner Log</a>), between the <code>Start of Powershell runspace logging</code> and <code>End of Powershell runspace logging</code> markers</td></tr></tbody></table>

{% hint style="info" %}
**Note**

With modern branding, `PatchMyPC-UserNotification.log` can still have entries. ScriptRunner uses `UserNotification.exe` to close conflicting apps, which shows nothing to the user.

Patch My PC Cloud also writes `%ProgramData%\PatchMyPC\Notification\PatchMyPC-NotificationBranding.log` when it installs the branding files on the device. This log shows the branding installation activity, not the user notification activity.
{% endhint %}

## Known Exit Codes

ScriptRunner returns an exit code to Intune, ConfigMgr or WSUS when it finishes. The code also appears in `PatchMyPC-ScriptRunner.log`. Use this table to see why an installation failed, was skipped or needs a restart.

| Exit code | What it means                                                                                                    |
| --------- | ---------------------------------------------------------------------------------------------------------------- |
| `0`       | The script or installation completed successfully.                                                               |
| `1602`    | The user selected **Snooze installation** when prompted to close a conflicting app.                              |
| `1618`    | Another installation was running, or a conflicting app or Focus Assist caused ScriptRunner to skip installation. |
| `3010`    | Installation succeeded. Restart the device to finish.                                                            |
| `32767`   | The update stopped because a custom pre-install script returned a code other than `0` or `3010`.                 |
| `32768`   | The pre-install script recommended by Patch My PC failed.                                                        |

{% hint style="info" %}
**Note**

ScriptRunner can also return the vendor installer's exit code. For other codes, check the vendors installer documentation.
{% endhint %}

## See Also

* [ScriptRunner exit codes](https://patchmypc.com/kb/script-runner-exit-codes/)
* Intune app installation logs
* ConfigMgr application logs
