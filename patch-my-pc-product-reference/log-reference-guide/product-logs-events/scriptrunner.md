# Patch My PC ScriptRunner Logs and Events

_Applies to: Patch My PC ScriptRunner_

## Client Logs

### ScriptRunner Log

`PatchMyPC-ScriptRunner.log` records app installations, updates and uninstalls on the device.

<table><thead><tr><th width="119" valign="top">Deployment</th><th width="311" valign="top">System installation</th><th valign="top">User installation</th></tr></thead><tbody><tr><td valign="top">Intune</td><td valign="top"><code>%ProgramData%\PatchMyPCIntuneLogs</code></td><td valign="top"><code>%LocalAppData%\PatchMyPCIntuneLogs</code></td></tr><tr><td valign="top">ConfigMgr</td><td valign="top"><code>%WinDir%\CCM\Logs</code></td><td valign="top"><code>%LocalAppData%\PatchMyPCLogs</code></td></tr><tr><td valign="top">WSUS</td><td valign="top"><code>%WinDir%\CCM\Logs</code></td><td valign="top">N/A</td></tr></tbody></table>

{% hint style="info" %}
**Note**

* **ConfigMgr:** ScriptRunner writes to the ConfigMgr Client's log folder. This is `%WinDir%\CCM\Logs` unless the Client was installed to a different folder. To confirm, check `LogDirectory` under `HKLM\SOFTWARE\Microsoft\CCM\Logging\@Global`.
* **WSUS:** On devices without the ConfigMgr Client, ScriptRunner creates `%WinDir%\CCM\Logs` and writes there.
* **User installations:** `%LocalAppData%` is in the targeted user's profile, `C:\Users\<username>\AppData\Local`.
{% endhint %}

### Detection Script Logs

Detection scripts record whether an app or update is installed on the device. Each app type writes its own log.

**Location**

<table><thead><tr><th width="152" valign="top">Deployment</th><th width="361" valign="top">System installation</th><th valign="top">User installation</th></tr></thead><tbody><tr><td valign="top">Intune</td><td valign="top"><code>%ProgramData%\PatchMyPCIntuneLogs</code></td><td valign="top"><code>%TEMP%</code></td></tr><tr><td valign="top">ConfigMgr</td><td valign="top"><code>%WinDir%\CCM\Logs</code></td><td valign="top"><code>%TEMP%</code></td></tr><tr><td valign="top">WSUS</td><td valign="top">N/A</td><td valign="top">N/A</td></tr></tbody></table>

<table><thead><tr><th width="473" valign="top">File</th><th valign="top">What it shows</th></tr></thead><tbody><tr><td valign="top"><code>PatchMyPC-SoftwareDetectionScript.log</code></td><td valign="top">App detection results.</td></tr><tr><td valign="top"><code>PatchMyPC-SoftwareUpdateDetectionScript.log</code></td><td valign="top">Update detection results.</td></tr><tr><td valign="top"><code>PatchMyPC-CustomSoftwareDetectionScript.log</code></td><td valign="top">Custom app detection results.</td></tr><tr><td valign="top"><code>PatchMyPC-CustomSoftwareUpdateDetectionScript.log</code></td><td valign="top">Custom update detection results.</td></tr><tr><td valign="top"><code>PatchMyPC-ExternalSoftwareDetectionScript.log</code></td><td valign="top">WinGet app detection results.</td></tr><tr><td valign="top"><code>PatchMyPC-ExternalSoftwareUpdateDetectionScript.log</code></td><td valign="top">WinGet update detection results.</td></tr></tbody></table>

{% hint style="info" %}
**Note**

* **ConfigMgr:** Detection scripts use the same client log folder as ScriptRunner. Check `LogDirectory` under `HKLM\SOFTWARE\Microsoft\CCM\Logging\@Global`.
* **User installations:** `%TEMP%` is in the targeted user's profile, `C:\Users\<username>\AppData\Local\Temp`.
{% endhint %}

### Installer Logs

When installation logging is enabled, check these default folders on the device for logs from the app's installer.

<table><thead><tr><th width="111" valign="top">Deployment</th><th width="325" valign="top">System installation</th><th valign="top">User installation</th></tr></thead><tbody><tr><td valign="top">Intune</td><td valign="top"><code>%ProgramData%\PatchMyPCInstallLogs</code></td><td valign="top"><code>%LocalAppData%\PatchMyPCIntuneLogs</code></td></tr><tr><td valign="top">ConfigMgr</td><td valign="top"><code>%WinDir%\CCM\Logs\PatchMyPCInstallLogs</code></td><td valign="top"><code>%LocalAppData%\PatchMyPCLogs</code></td></tr><tr><td valign="top">WSUS</td><td valign="top"><code>%WinDir%\CCM\Logs\PatchMyPCInstallLogs</code></td><td valign="top">N/A</td></tr></tbody></table>

{% hint style="info" %}
**Note**

* **Patch My PC Cloud** enables installation logging by default for apps whose installers support it.
* In **Patch My PC Publisher**, check **Manage Installation Logging | Folder Path** for a custom location. For more detail, select **Enable verbose logging for MSI installation** if the installer supports it.
{% endhint %}

### User Notification Logs

ScriptRunner logs the notifications it shows to users, such as conflicting process prompts. The log location depends on the notification branding used.

<table><thead><tr><th width="198.22222900390625" valign="top">Product</th><th width="85.111083984375" valign="top">Branding</th><th valign="top">Log</th></tr></thead><tbody><tr><td valign="top">Patch My PC Publisher</td><td valign="top">Classic</td><td valign="top"><code>%ProgramData%\PatchMyPC\PatchMyPC-UserNotification.log</code></td></tr><tr><td valign="top">Patch My PC Cloud</td><td valign="top">Classic</td><td valign="top"><code>%ProgramData%\PatchMyPC\PatchMyPC-UserNotification.log</code></td></tr><tr><td valign="top">Patch My PC Cloud</td><td valign="top">Modern</td><td valign="top"><code>PatchMyPC-ScriptRunner.log</code></td></tr></tbody></table>

{% hint style="info" %}
**Note**

With modern branding, ScriptRunner still runs `PatchMyPC-UINotification.exe` in the background to close conflicting apps after the user agrees. This activity is logged in `PatchMyPC-UserNotification.log`.

Patch My PC Cloud delivers modern branding files to the device as a Win32 app. That installation is logged separately; see [Notification Branding Logs](cloud.md#notification-branding-logs).
{% endhint %}

## Known Exit Codes

ScriptRunner returns an exit code to Intune, ConfigMgr or WSUS when it finishes. The code also appears in `PatchMyPC-ScriptRunner.log`. Use this table to see why an installation failed, was skipped or needs a restart.

<table data-search="false"><thead><tr><th width="89.888916015625" valign="top">Exit code</th><th valign="top">What it means</th></tr></thead><tbody><tr><td valign="top"><code>0</code></td><td valign="top">The installation or uninstallation completed successfully.</td></tr><tr><td valign="top"><code>1602</code></td><td valign="top">A user deferred instead of closing a conflicting app, or ScriptRunner couldn't show the prompt, for example because Focus Assist was on.</td></tr><tr><td valign="top"><code>1618</code></td><td valign="top">A conflicting app set to skip the installation was running, or another MSI installation was in progress.</td></tr><tr><td valign="top"><code>1641</code></td><td valign="top">The installation succeeded and the installer started a restart.</td></tr><tr><td valign="top"><code>3010</code></td><td valign="top">The installation succeeded. Restart the device to finish.</td></tr><tr><td valign="top"><code>32767</code></td><td valign="top">A custom pre-install or pre-uninstall script returned a code other than <code>0</code> or <code>3010</code>.</td></tr><tr><td valign="top"><code>32768</code></td><td valign="top">The pre-install script recommended by Patch My PC failed.</td></tr><tr><td valign="top"><code>32769</code></td><td valign="top">A pre-install script required by Patch My PC failed.</td></tr></tbody></table>

{% hint style="info" %}
**Note**

ScriptRunner returns the installer's exit code. The return codes configured for the app or update decide whether it counts as success. For other codes, see [Windows Installer error codes](https://learn.microsoft.com/windows/win32/msi/error-codes) for MSI installers, or the vendor's documentation for EXE installers.
{% endhint %}

## See Also

* [Intune app installation logs](../management-platform/intune.md#intune-app-installation-logs)
* [ConfigMgr application logs](../management-platform/configuration-manager.md#application-installation-logs)
* [Patch My PC Cloud Branding](../../../patch-my-pc-cloud/manage/settings/branding/)
