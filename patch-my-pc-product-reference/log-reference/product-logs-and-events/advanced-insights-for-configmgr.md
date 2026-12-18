# Advanced Insights for ConfigMgr

_Applies to: Advanced Insights for ConfigMgr_

### Server Logs

#### Diagnostic Logs

In Advanced Insights 2.6.3 or later, sign in as an administrator. Go to **Administration > Settings**. On the first tab, select **Export Debug File** and wait for the ZIP to download.

<details>

<summary>Run the collector manually if the export fails or is unavailable</summary>

1. Sign in to the server hosting Advanced Insights and open File Explorer.
2. In Windows Explorer, navigate to the following folder.\
   `C:\Program Files (x86)\Advanced Insights\Api\LogCollector`\
   If you installed Advanced Insights elsewhere, open `Api\LogCollector` in the installation folder.
3. Double-click `AdvancedInsightsLogDiag.exe`. Wait for it to finish.
4. Find the newest `AdvancedInsights_Diag_*.zip` on the server desktop. Check the date and time in the filename.

**Optional output folder**

To save the ZIP in `C:\Temp`, run this in PowerShell instead of double-clicking the file. Use an existing folder you can write to and adjust the installation path if needed.

```powershell
& "C:\Program Files (x86)\Advanced Insights\Api\LogCollector\AdvancedInsightsLogDiag.exe" -o "C:\Temp"
```

Look for `AdvancedInsights_Diag_*.zip` in `C:\Temp` or the folder you chose.

</details>

{% hint style="info" %}
**Note**

The ZIP includes server and database details. If required, review [what the collector includes](https://docs.patchmypc.com/patch-my-pc-insights/advanced-insights-log-collector) before sharing it.
{% endhint %}

#### Installation Logs

**Location**\
`%TEMP%`

| File              | What it shows                     |
| ----------------- | --------------------------------- |
| `AdvInsights.log` | Installation progress and errors. |

{% hint style="info" %}
**Note**

Open `%TEMP%` using the account that ran setup. A copy of the installation log is also saved as `AdvInsights_Ver*.zip` in `%ProgramData%\AdvancedInsights\Logs\Installer`.
{% endhint %}

#### API Logs

**Location**\
`%ProgramData%\AdvancedInsights\Logs`

| File                      | What it shows                   |
| ------------------------- | ------------------------------- |
| `AdvancedInsightsApi.log` | API requests and server errors. |

#### Windows Event Log

In Event Viewer, open **Windows Logs → Application**. Filter by the time of the issue and the relevant event sources.

* `.NET Runtime`
* `Advanced Insights`
* `MsiInstaller` for installation events

### Client Logs

#### Inventory Extensions

**Location on the affected ConfigMgr device**\
`%ProgramData%\PatchMyPC\Logs`

| File                      | What it shows                                          |
| ------------------------- | ------------------------------------------------------ |
| `InventoryExtensions.log` | Inventory Extensions activity on the ConfigMgr client. |

## See Also <a href="#advanced-insights-for-configmgr-see-also" id="advanced-insights-for-configmgr-see-also"></a>

* [Advanced Insights Log Collector](https://docs.patchmypc.com/patch-my-pc-insights/advanced-insights-log-collector)
