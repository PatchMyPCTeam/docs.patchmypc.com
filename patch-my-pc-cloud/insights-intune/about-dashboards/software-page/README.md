# 'Software' Page of the Patch My PC Advanced/Patch Insights for Intune Dashboard

_Applies to: Advanced Insights for Intune_

_Enhanced Software Inventory_ is one of many significant facets of Patch My PC (PMPC) Advanced Insights for Intune. The PMPC Client gathers inventory data across a range of inventory properties to improve visibility and management of your estate.

{% hint style="info" %}
**Note**

The **Software** page is only available in Patch My Advanced Insights for Intune, which requires an Enterprise Premium license.

Also, only devices running the PMPC Client will appear on this page. See [Manage the Patch My PC Client](../../../manage/settings/client.md) for more details on deploying and managing the PMPC Client.
{% endhint %}

The **Software** page consists of the following tabs, which contain a collection of dashboard items:

<table data-header-hidden><thead><tr><th valign="top"></th><th valign="top"></th><th valign="top"></th><th valign="top"></th></tr></thead><tbody><tr><td valign="top"><a href="./#system-apps">System Apps</a></td><td valign="top"><a href="./#user-apps">User Apps</a></td><td valign="top"><a href="./#browser-extensions">Browser Extensions</a></td><td valign="top"><a href="./#msi-source-health">MSI Source Health</a></td></tr></tbody></table>

{% hint style="info" %}
**Note**

See [About Advanced/Patch Insights for Intune Dashboards](../) and [Working with Advanced/Patch\
for Intune Dashboards](../../working-dashboards.md) for more information.
{% endhint %}



The layout of the views differs depending on the tab you select.

## System Apps

The **System Apps** tab lists each system app, with an app icon shown next to the title where available.

<figure><img src="../../../../.gitbook/assets/image (2648).png" alt="&#x27;System Apps&#x27; tab" width="563"><figcaption></figcaption></figure>

<table><thead><tr><th width="331.2222900390625">Column</th><th>Shows information about the…</th></tr></thead><tbody><tr><td>Display Name</td><td>Name of the software</td></tr><tr><td>Publisher</td><td>Name of the publisher of the software</td></tr><tr><td>Versions</td><td>Total number of different versions installed</td></tr><tr><td>Total Installed</td><td>Total number of instances of the software installed</td></tr></tbody></table>

{% hint style="success" %}
**Tip**

Use the **Normalize Data** toggle above the table to consolidate related entries. When enabled, PMPC normalizes appn names by removing versions, years, architecture, and other extraneous information, so that variants of the same app are grouped together.

!['Normalize Data'](<../../../../.gitbook/assets/image (2612).png>)
{% endhint %}

### **Application details**

Clicking an individual record opens the application details modal for the selected application.&#x20;

<figure><img src="../../../../.gitbook/assets/image (2638).png" alt="Application details modal" width="563"><figcaption></figcaption></figure>

This modal aggregates information about the application across your estate and is organized into the following tabs:

<table><thead><tr><th width="350.111083984375">Tab</th><th>Shows…</th></tr></thead><tbody><tr><td>Overview</td><td>Aggregated distribution charts for the app</td></tr><tr><td>Devices</td><td>The devices on which the app is installed</td></tr><tr><td>Metadata</td><td>Metadata collected for the app</td></tr></tbody></table>

#### **'Overview' tab**

The **Overview** tab summarizes how the app is distributed across your environment:

<table><thead><tr><th width="225.6666259765625" valign="top">Item</th><th valign="top">Displays a breakdown of installations by…</th></tr></thead><tbody><tr><td valign="top">Version Sprawl</td><td valign="top">Version, as a table of each app version, showing the number of installations and the percentage of the estate for each version</td></tr><tr><td valign="top">Application Architectures</td><td valign="top">Architecture variant, such as x86, x64, and ARM64</td></tr><tr><td valign="top">Installer Types</td><td valign="top">Installer type, such as MSI and EXE</td></tr><tr><td valign="top">Language Localizations</td><td valign="top">Language localization specified in Add/remove programs</td></tr><tr><td valign="top">Installation Origins</td><td valign="top">The service identified as responsible for installing the app (Intune, ConfigMgr, Winget, Chocolatey, Manual Download, etc.)</td></tr></tbody></table>

Each row in the **Version Sprawl** table and each segment of the distribution charts can be clicked to drill down into the specific devices that match that version, architecture, installer type, language, or installation origin.

#### **'Devices' tab**

The **Devices** tab lists every device that has the app installed, so you can see exactly where each installation lives and how it varies across the estate.

<table data-search="false"><thead><tr><th width="179">Column</th><th>Displays the…</th></tr></thead><tbody><tr><td>Computer Name</td><td>Name of the device on which the app is installed</td></tr><tr><td>User Name</td><td>Name of the user signed in when the software inventory scan ran</td></tr><tr><td>Registry Key</td><td>Registry key created for the app when it was installed</td></tr><tr><td>Display Version</td><td>Version of the app installed on the device</td></tr><tr><td>Publisher</td><td>Publisher of the app</td></tr><tr><td>Is MSI</td><td>Whether the installation is an MSI package</td></tr><tr><td>Language</td><td>Language localization of the installation</td></tr><tr><td>Architecture</td><td>Architecture variant of the installation, such as x86, x64, or ARM64</td></tr><tr><td>Origin</td><td>Service identified as responsible for installing the app</td></tr><tr><td>Installed On</td><td>Date the appl was installed on the device</td></tr></tbody></table>

Clicking a device opens that device's details, where the **Software** and **System Apps** views let you continue drilling into the applications installed on the selected device.

## User Apps

The **User Apps** tab is split into the following sections:

* [Statistics](./#statistics-1)
* [Total User Applications](./#total-user-applications)

### Statistics

The top row of the **User Apps** page is called _Statistics_ and displays the following statistics.

<table><thead><tr><th width="193.77783203125" valign="top">Statistic</th><th valign="top">Shows the number of…</th></tr></thead><tbody><tr><td valign="top">Total user applications</td><td valign="top">Applications installed in any user profiles, including the app title, publisher, and number of instances found.</td></tr></tbody></table>

<figure><img src="../../../../.gitbook/assets/image (4397).png" alt="&#x27;User Apps&#x27; page" width="563"><figcaption></figcaption></figure>

When you click a statistic, the device list modal for that statistic opens, displaying more information.

<figure><img src="../../../../.gitbook/assets/image (4398).png" alt="Device list modal" width="563"><figcaption></figcaption></figure>

### Total User Applications

The _Total User Applications_ section shows the following.

<table><thead><tr><th width="193.77783203125" valign="top">Statistic</th><th valign="top">Shows information about the…</th></tr></thead><tbody><tr><td valign="top">Title</td><td valign="top">Name of the software.</td></tr><tr><td valign="top">Publisher</td><td valign="top">Name of the publisher of the software.</td></tr><tr><td valign="top">Total Installed</td><td valign="top">Total number of instances of the software installed.</td></tr></tbody></table>

Clicking an individual record shows the **Devices With User Application: <**_**software\_name**_**> version** view, which displays the following:

<table><thead><tr><th width="193.77783203125" valign="top">Field</th><th valign="top">Displays the...</th></tr></thead><tbody><tr><td valign="top">Computer Name</td><td valign="top">Name of the device on which this software is installed.</td></tr><tr><td valign="top">Installed For User</td><td valign="top">Name of the user for whom the software is installed.</td></tr><tr><td valign="top">Display Version</td><td valign="top">Version of the software.</td></tr><tr><td valign="top">Publisher</td><td valign="top">Publisher of the software.</td></tr></tbody></table>

{% hint style="success" %}
**Tip**

As is standard, clicking a record in a device list modal allows you to drill down to display more information about the selected record.
{% endhint %}

## Browser Extensions

The **Browser Extensions** tab is split into the following sections:

* [Statistics](./#statistics-2)
* [Total Browser Extensions](./#total-browser-extensions)

### Statistics

The top row of the **Browser Extensions** page is called _Statistics_ and displays the following statistics.

<table><thead><tr><th width="193.77783203125" valign="top">Statistic</th><th valign="top">Shows the number of…</th></tr></thead><tbody><tr><td valign="top">Total browser extensions</td><td valign="top">Firefox, Chrome, and Edge browser extensions installed in your environment, including the title of the extension and the number of instances found.</td></tr></tbody></table>

<figure><img src="../../../../.gitbook/assets/image (4399).png" alt="&#x27;Total browser extensions&#x27;" width="563"><figcaption></figcaption></figure>

When you click a statistic, the device list modal for that statistic opens, displaying more information.

<figure><img src="../../../../.gitbook/assets/image (4400).png" alt="Device list modal" width="563"><figcaption></figcaption></figure>

### Total Browser Extensions

The _Total Browser Extensions_ section shows the following.

<table><thead><tr><th width="193.77783203125" valign="top">Statistic</th><th valign="top">Shows information about the…</th></tr></thead><tbody><tr><td valign="top">Title</td><td valign="top">Name of the browser extension.</td></tr><tr><td valign="top">Publisher</td><td valign="top">Name of the publisher of the browser extension.</td></tr><tr><td valign="top">Total Installed</td><td valign="top">Total number of instances of the browser extension installed.</td></tr></tbody></table>

Clicking an individual record shows the **Devices With Browser Extension: \<extension**_**\_name**_**>** view, which displays the following:

<table><thead><tr><th width="193.77783203125" valign="top">Field</th><th valign="top">Displays the...</th></tr></thead><tbody><tr><td valign="top">Computer Name</td><td valign="top">Name of the device on which this browser extension is installed.</td></tr><tr><td valign="top">Installed For User</td><td valign="top">Name of the user the browser extension is installed for.</td></tr><tr><td valign="top">Version</td><td valign="top">Version of the browser extension.</td></tr><tr><td valign="top">Browser</td><td valign="top">Name of the browser.</td></tr><tr><td valign="top">Browser Profile</td><td valign="top">Name of the browser profile where the browser extension is installed.</td></tr></tbody></table>

{% hint style="success" %}
**Tip**

As is standard, clicking a record in a device list modal allows you to drill down to display more information about the selected record.
{% endhint %}

## MSI Source Health

The **MSI Source Health** tab provides visibility into devices that may experience MSI repair, update, uninstall, or patching failures because the original MSI installation source is missing. It helps administrators proactively identify and troubleshoot affected devices before software management issues occur.

It is split into the following sections:

* [Statistics](./#statistics-3)
* [Missing MSI Sources](./#missing-msi-sources)
* [All Missing MSI Sources](./#all-missing-msi-sources)

### Statistics

The top row of the **MSI Source Health** page is called _Statistics_ and displays the following statistics.

<table><thead><tr><th width="193.77783203125" valign="top">Statistic</th><th valign="top">Shows the number of…</th></tr></thead><tbody><tr><td valign="top">Count of devices where MSI sources are missing</td><td valign="top">Devices where MSI source health issues have been detected.</td></tr><tr><td valign="top">Missing MSI sources detected across all devices</td><td valign="top">Devices where MSI source health issues have been detected.</td></tr></tbody></table>

<figure><img src="../../../../.gitbook/assets/image (4401).png" alt="&#x27;Software&#x27; page" width="563"><figcaption></figcaption></figure>

### Missing MSI Sources

The _Missing MSI Sources_ section shows MSI installations that cannot resolve their installation source and will encounter 'System Error 1612' on installation actions. Grouped by MSI Code. This section shows the following.

<table><thead><tr><th width="193.77783203125" valign="top">Statistic</th><th valign="top">Shows information about the…</th></tr></thead><tbody><tr><td valign="top">MSI Code</td><td valign="top">MSI code for the software.</td></tr><tr><td valign="top">Display Name</td><td valign="top">Name of the software.</td></tr><tr><td valign="top">Publisher</td><td valign="top">Name of the publisher of the software.</td></tr><tr><td valign="top">Package Name</td><td valign="top">Name of the MSI package.</td></tr><tr><td valign="top">Devices</td><td valign="top">The total number of devices affected.</td></tr></tbody></table>

Clicking an individual record shows the **Devices With MSI Source Issues: <**_**software\_name**_**>** view, which displays the following:

<table><thead><tr><th width="193.77783203125" valign="top">Statistic</th><th valign="top">Shows information about the…</th></tr></thead><tbody><tr><td valign="top">MSI Code</td><td valign="top">MSI code for the software.</td></tr><tr><td valign="top">Display Name</td><td valign="top">Name of the software.</td></tr><tr><td valign="top">Display Version</td><td valign="top">Version of the software.</td></tr><tr><td valign="top">Publisher</td><td valign="top">Name of the publisher of the software.</td></tr><tr><td valign="top">Package Name</td><td valign="top">Name of the MSI package.</td></tr><tr><td valign="top">Computer Name</td><td valign="top">Name of the affected device.</td></tr><tr><td valign="top">User Name</td><td valign="top">Username affected.</td></tr></tbody></table>

{% hint style="success" %}
**Tip**

As is standard, clicking a record in a device list modal allows you to drill down to display more information about the selected record.
{% endhint %}

### All Missing MSI Sources

The _All Missing MSI Sources_ section shows a flat table of all missing MSI source instances. This section shows the following.

<table><thead><tr><th width="193.77783203125" valign="top">Statistic</th><th valign="top">Shows information about the…</th></tr></thead><tbody><tr><td valign="top">MSI Code</td><td valign="top">MSI code for the software.</td></tr><tr><td valign="top">Display Name</td><td valign="top">Name of the software.</td></tr><tr><td valign="top">Publisher</td><td valign="top">Name of the publisher of the software.</td></tr><tr><td valign="top">Package Name</td><td valign="top">Name of the MSI package.</td></tr><tr><td valign="top">Computer Name</td><td valign="top">Name of the affected device.</td></tr><tr><td valign="top">User Name</td><td valign="top">Username affected.</td></tr></tbody></table>

{% hint style="success" %}
**Tip**

As is standard, clicking a record in a device list modal allows you to drill down to display more information about the selected record.
{% endhint %}
