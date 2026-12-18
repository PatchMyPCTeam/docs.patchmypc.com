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

* **Co-managed devices:** If the ConfigMgr client is installed, Intune detection logs go to `%WinDir%\CCM\Logs`, not `PatchMyPCIntuneLogs`. The ScriptRunner log for the same app stays in `PatchMyPCIntuneLogs`.
* **ConfigMgr:** Detection scripts use the same client log folder as ScriptRunner. Check `LogDirectory` under `HKLM\SOFTWARE\Microsoft\CCM\Logging\@Global`.
* **User installations:** `%TEMP%` is in the affected user's profile, `C:\Users\<username>\AppData\Local\Temp`.
{% endhint %}

#### Installer Logs

When installation logging is enabled, check these default folders on the affected device for logs from the app's installer.

| Deployment | System installation                      | User installation                    |
| ---------- | ---------------------------------------- | ------------------------------------ |
| Intune     | `%ProgramData%\PatchMyPCInstallLogs`     | `%LocalAppData%\PatchMyPCIntuneLogs` |
| ConfigMgr  | `%WinDir%\CCM\Logs\PatchMyPCInstallLogs` | `%LocalAppData%\PatchMyPCLogs`       |
| WSUS       | `%WinDir%\CCM\Logs\PatchMyPCInstallLogs` | N/A                                  |

{% hint style="info" %}
**Note**

* User installations can't write to the default folders, so ScriptRunner moves installer logs to the user's profile. A custom folder is kept, so the user needs write access to it.
* **Patch My PC Cloud** enables verbose installation logging by default for apps whose installers support it.
* In **Patch My PC Publisher**, check **Manage Installation Logging > Folder Path** for a custom location. For more detail, select **Enable verbose logging for MSI installation** if the installer supports it.
{% endhint %}

#### Notification Logs

**Location**\
`%ProgramData%\PatchMyPC`

| File                             | What it shows                        |
| -------------------------------- | ------------------------------------ |
| `PatchMyPC-UserNotification.log` | Notification activity on the device. |

### Known Exit Codes

| Exit code | What it means                                                                                                    |
| --------- | ---------------------------------------------------------------------------------------------------------------- |
| `0`       | The script or installation completed successfully.                                                               |
| `1602`    | The user selected **Snooze installation** when prompted to close a conflicting app.                              |
| `1618`    | Another installation was running, or a conflicting app or Focus Assist caused ScriptRunner to skip installation. |
| `3010`    | Installation succeeded. Restart the device to finish.                                                            |
| `32767`   | The update stopped because a custom pre-install script returned a code other than `0` or `3010`.                 |
| `32768`   | The pre-install script recommended by Patch My PC failed.                                                        |

ScriptRunner can also return the installer's exit code. For other codes, check the installer documentation.

### See Also

* [ScriptRunner exit codes](https://patchmypc.com/kb/script-runner-exit-codes/)
* Intune app installation logs
* ConfigMgr application logs
