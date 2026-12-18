# Patch My PC ScriptRunner

_Applies to: Patch My PC ScriptRunner_

## Client Logs <a href="#scriptrunner-client-logs" id="scriptrunner-client-logs"></a>

### Installation and Detection Logs <a href="#scriptrunner-installation-and-detection-logs" id="scriptrunner-installation-and-detection-logs"></a>

<table><thead><tr><th valign="top">File</th><th valign="top">What it shows</th></tr></thead><tbody><tr><td valign="top"><code>PatchMyPC-ScriptRunner.log</code></td><td valign="top">Installer and update activity.</td></tr><tr><td valign="top"><code>PatchMyPC-SoftwareDetectionScript.log</code></td><td valign="top">Application detection results.</td></tr><tr><td valign="top"><code>PatchMyPC-SoftwareUpdateDetectionScript.log</code></td><td valign="top">Update detection results.</td></tr></tbody></table>

### Intune Logs <a href="#scriptrunner-intune-logs" id="scriptrunner-intune-logs"></a>

<table><thead><tr><th valign="top">Installation type</th><th valign="top">Location</th></tr></thead><tbody><tr><td valign="top">System installation</td><td valign="top"><code>%ProgramData%\PatchMyPCIntuneLogs</code></td></tr><tr><td valign="top">User installation (ScriptRunner)</td><td valign="top"><code>%LocalAppData%\PatchMyPCIntuneLogs</code></td></tr><tr><td valign="top">User installation (detection scripts)</td><td valign="top"><code>%TEMP%</code></td></tr></tbody></table>

{% hint style="info" %}
**Default folders for user installations**

Replace `<username>` with the affected user’s folder name under `C:\Users`.

* **ScriptRunner**\
  `C:\Users\<username>\AppData\Local\PatchMyPCIntuneLogs`
* **Detection scripts**\
  `C:\Users\<username>\AppData\Local\Temp`
{% endhint %}

On devices with ConfigMgr, some Patch My PC logs may also be in `%WinDir%\CCM` or its `Logs` subfolder.

### ConfigMgr Logs <a href="#scriptrunner-configmgr-logs" id="scriptrunner-configmgr-logs"></a>

**Location**\
`%WinDir%\CCM\Logs`

This folder contains the ScriptRunner and application detection logs for ConfigMgr installations.

{% hint style="info" %}
**Note**

For an installation started in Software Center, check `%ProgramData%\PatchMyPC` for ScriptRunner. For an available app, the detection log may be in the installing user’s `%TEMP%` folder.
{% endhint %}

### Notification Logs <a href="#scriptrunner-notification-logs" id="scriptrunner-notification-logs"></a>

**Location**\
`%ProgramData%\PatchMyPC`

| File                             | What it shows                        |
| -------------------------------- | ------------------------------------ |
| `PatchMyPC-UserNotification.log` | Notification activity on the device. |

## Known Exit Codes <a href="#scriptrunner-known-exit-codes" id="scriptrunner-known-exit-codes"></a>

<table><thead><tr><th valign="top">Exit code</th><th valign="top">What it means</th></tr></thead><tbody><tr><td valign="top"><code>0</code></td><td valign="top">The script or installation completed successfully.</td></tr><tr><td valign="top"><code>1602</code></td><td valign="top">The user selected <strong>Snooze installation</strong> when prompted to close a conflicting app.</td></tr><tr><td valign="top"><code>1618</code></td><td valign="top">Another installation was running, or a conflicting app or Focus Assist caused ScriptRunner to skip installation.</td></tr><tr><td valign="top"><code>3010</code></td><td valign="top">Installation succeeded. Restart the device to finish.</td></tr><tr><td valign="top"><code>32767</code></td><td valign="top">The update stopped because a custom pre-install script returned a code other than <code>0</code> or <code>3010</code>.</td></tr><tr><td valign="top"><code>32768</code></td><td valign="top">The pre-install script recommended by Patch My PC failed.</td></tr></tbody></table>

ScriptRunner can also return the installer’s exit code. For other codes, check the installer documentation.

## See Also <a href="#scriptrunner-see-also" id="scriptrunner-see-also"></a>

* [ScriptRunner exit codes](https://patchmypc.com/kb/script-runner-exit-codes/)
* Intune app installation logs
* ConfigMgr application logs
