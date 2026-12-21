# Patch My PC Advanced Insights for ConfigMgr Logs and Events

_Applies to: Advanced Insights for ConfigMgr_

## Server Logs

### Diagnostic Logs

In Patch My PC (PMPC) Advanced Insights 2.6.3 or later:

1. Sign in as an administrator.
2. Navigate to **Administration | Settings**.&#x20;
3. On the first tab, select **Export Debug File** and wait for the ZIP to download.

<figure><img src="../../../.gitbook/assets/image (2564).png" alt="Export Advanced Insights Diagnostic ZIP" width="563"><figcaption></figcaption></figure>

<details>

<summary>Run the collector manually if the export fails or is unavailable</summary>

1. Sign in to the server hosting Advanced Insights and open File Explorer.
2. Go to `C:\Program Files (x86)\Advanced Insights\Api\LogCollector`.\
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

### Installation Logs

Advanced Insights setup writes this log on the server, in the `%TEMP%` folder of the account that ran setup.

**Location**\
`%TEMP%`

| File              | What it shows                     |
| ----------------- | --------------------------------- |
| `AdvInsights.log` | Installation progress and errors. |

{% hint style="info" %}
**Note**

A copy of the installation log is also saved as `AdvInsights_Ver*.zip` in `%ProgramData%\AdvancedInsights\Logs\Installer`.
{% endhint %}

### API Logs

The Advanced Insights API writes these logs on the server.

**Location**\
`%ProgramData%\AdvancedInsights\Logs\Api`

| File                      | What it shows            |
| ------------------------- | ------------------------ |
| `AdvancedInsightsApi.log` | API warnings and errors. |

### Windows Event Log

Open **Event Viewer** on the Advanced Insights server and navigate to **Windows Logs | Application**. Filter by these event sources:

* `.NET Runtime`
* `Advanced Insights`
* `MsiInstaller` for installation events

<figure><img src="../../../.gitbook/assets/image (2568).png" alt="Windows Event Viewer filtered" width="563"><figcaption></figcaption></figure>

## Client Logs

### Inventory Extensions Logs

Inventory Extensions writes this log on each ConfigMgr client.

**Location**\
`%ProgramData%\PatchMyPC\Logs`

<table><thead><tr><th width="317.888916015625">File</th><th>What it shows</th></tr></thead><tbody><tr><td><code>InventoryExtensions.log</code></td><td>Inventory Extensions activity on the ConfigMgr client.</td></tr></tbody></table>

## See Also

* [Advanced Insights Log Collector](../../../patch-my-pc-insights/advanced-insights-log-collector.md)
