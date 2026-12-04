# Product Logs and Events

_Applies to: All Patch My PC Products_

These are the logs and portal events from Patch My PC products. Use them to troubleshoot a Patch My PC product. They are also what support may ask for when you open a case. Deployment issues may also need the related Management Platform Logs, listed on each tab.

## Start Troubleshooting Here

Select a product to see which logs and audit events to collect to aid troubleshooting. Our support team may ask for these too when you open a case.

<details>

<summary><strong>Advanced Insights for ConfigMgr</strong></summary>

**Where to look**

* **Server issues**\
  The Advanced Insights API log on the Advanced Insights server, `C:\ProgramData\AdvancedInsights\Logs\AdvancedInsightsApi.log`
* **Errors and crashes**\
  The Windows Application event log, filtered on ".NET Runtime" and "Advanced Insights"
* **Installation issues**\
  `%temp%\AdvInsights.log` from the account that ran the installer
* **Inventory Extensions issues**\
  `%ProgramData%\PatchMyPC\Logs\InventoryExtensions.log` on the affected device

**For a support case**

* In Advanced Insights, go to **Administration > Settings** and select **Export Debug File**.
* If the export fails, run `AdvancedInsightsLogDiag.exe` from `<install directory>\Api\LogCollector\` on the server. The ZIP is saved to the desktop.

{% hint style="info" %}
**Note**

For what the ZIP contains, see [Advanced Insights Log Collector](../../patch-my-pc-insights/advanced-insights-log-collector.md).
{% endhint %}

</details>

<details>

<summary><strong>Advanced Insights for Intune</strong></summary>



</details>

<details>

<summary><strong>Patch My PC Cloud</strong></summary>



</details>

<details>

<summary><strong>Patch My PC Client</strong></summary>



</details>

<details>

<summary><strong>Patch My PC Publisher</strong></summary>



</details>

<details>

<summary><strong>Patch My PC ScriptRunner</strong></summary>



</details>

## Reference

Details for each log and audit event: where to find it, any rolled over or alternative names, and what it records. Use this section to identify a file or understand what it shows.

### Advanced Insights for ConfigMgr

<table><thead><tr><th width="191" valign="top">Log name</th><th width="82" valign="top">Device</th><th valign="top">Path</th><th valign="top">Description</th></tr></thead><tbody><tr><td valign="top"><code>AdvancedInsightsApi.log</code></td><td valign="top">Server</td><td valign="top"><code>C:\\ProgramData\\AdvancedInsights\\Logs</code></td><td valign="top">Advanced Insights API activity. Start here for most server issues.</td></tr><tr><td valign="top"><code>AdvInsights.log</code></td><td valign="top">Server</td><td valign="top"><code>%temp%</code> of the account that ran the installer</td><td valign="top">Installation activity.</td></tr><tr><td valign="top"><code>AdvInsights_Ver&#x3C;x.x.x>.zip</code></td><td valign="top">Server</td><td valign="top"><code>C:\\ProgramData\\AdvancedInsights\\Logs</code></td><td valign="top">Saved copy of the installation log for each installed version.</td></tr><tr><td valign="top"><code>AdvancedInsights_Diag_&#x3C;date>_&#x3C;time>.zip</code></td><td valign="top">Server</td><td valign="top">Desktop, or the folder set with <code>-o</code></td><td valign="top">Diagnostic ZIP created by the log collector or <strong>Export Debug File</strong>. Send this to support.</td></tr><tr><td valign="top"><code>InventoryExtensions.log</code></td><td valign="top">Client</td><td valign="top"><code>%ProgramData%\\PatchMyPC\\Logs</code></td><td valign="top">Inventory Extensions activity on ConfigMgr clients.</td></tr><tr><td valign="top"><code>PMPCInventory.log</code></td><td valign="top">Client</td><td valign="top"><code>%WinDir%\\CCM\\Logs</code></td><td valign="top">Older versions only. Replaced by <code>InventoryExtensions.log</code>.</td></tr></tbody></table>

{% hint style="info" %}
**Note**

On the Advanced Insights server, the Windows Application event log may also show errors. In Event Viewer, go to **Windows Logs > Application** and filter on the sources ".NET Runtime" and "Advanced Insights", or "MsiInstaller" for installation issues. The diagnostic ZIP includes these entries as `Application_EventLog.log`.
{% endhint %}

### Advanced Insights for Intune

### Patch My PC Cloud

### Patch My PC Client

### Patch My PC Publisher

### Patch My PC ScriptRunner
