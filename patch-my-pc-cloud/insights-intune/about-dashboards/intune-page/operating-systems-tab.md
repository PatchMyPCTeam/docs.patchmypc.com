---
description: Dashboard items for Windows and macOS operating systems.
---

# Operating Systems tab

All dashboard items in this view are populated using values from managed device properties.

<figure><img src="../../../../.gitbook/assets/image (139).png" alt="Operating Systems tab" width="563"><figcaption></figcaption></figure>

### Managed Devices (Dash-stat)

Provides a total count of all Windows and macOS devices. The footer item uses the **complianceState** property to show a count of non-compliant devices.

<figure><img src="../../../../.gitbook/assets/image (140).png" alt="Managed Devices (Dash-stat)" width="442"><figcaption></figcaption></figure>

Clicking this item loads a table list view of the full dataset. Each device listed in the table can also be clicked to launch the specific device modal.

### Windows 11 Devices (Dash-stat)

Provides a total count of all Windows 11 devices. The footer item uses the OSVersion value and total count of all devices.

<figure><img src="../../../../.gitbook/assets/image (141).png" alt="Windows 11 Devices (Dash-stat)" width="413"><figcaption></figcaption></figure>

Clicking this item loads a table list view of the full dataset. Each device listed in the table can also be clicked to launch the specific device modal.

### Windows 10 Devices (Dash-stat)

Provides a total count of all Windows 10 devices. The footer item uses the OSVersion value and total count of all devices.

<figure><img src="../../../../.gitbook/assets/image (142).png" alt="Windows 10 Devices (Dash-stat)" width="405"><figcaption></figcaption></figure>

Clicking this item loads a table list view of the full dataset. Each device listed in the table can also be clicked to launch the specific device modal.

### macOS Devices (Dash-stat)

Provides a total count of all macOS devices.

<figure><img src="../../../../.gitbook/assets/image (143).png" alt="macOS Devices (Dash-stat)" width="416"><figcaption></figcaption></figure>

Clicking this item loads a table list view of the full dataset. Each device listed in the table can also be clicked to launch the specific device modal.

### Windows OS SKU (Donut chart)

Provides a count of Windows-managed device OS editions, using the **skuFamily** and **OSVersion** properties for grouping and counting.

<figure><img src="../../../../.gitbook/assets/image (144).png" alt="Windows OS SKU (Donut chart)" width="415"><figcaption></figcaption></figure>

Clicking any item in the donut chart opens a table view of the full dataset for that item. Each device listed in the table can also be clicked to launch the specific device modal.

### Windows 11 OS Builds (Donut chart)

Provides a count of Windows-managed device OS versions, using the **osVersion** property for grouping and counts. Using the **OSVersion** property, we are able to translate that to the OS display name and build-friendly name.

<figure><img src="../../../../.gitbook/assets/image (145).png" alt="Windows 11 OS Builds (Donut chart)" width="413"><figcaption></figcaption></figure>

Clicking any item in the donut chart opens a table view of the full dataset for that item. Each device listed in the table can also be clicked to launch the specific device modal.

### Windows 10 OS Builds (Donut chart)

Provides a count of Windows-managed device OS versions, grouping by the **osVersion** property. By using this property, we are able to translate that to the OS display name and build-friendly name.

<figure><img src="../../../../.gitbook/assets/image (146).png" alt="Windows 10 OS Builds (Donut chart)" width="419"><figcaption></figcaption></figure>

Clicking any item in the donut chart opens a table view of the full dataset for that item. Each device listed in the table can also be clicked to launch the specific device modal.

### macOS Versions Count (Donut chart)

Provides a count of macOS-managed device OS versions, using the **osVersion** property for grouping and counting.

<figure><img src="../../../../.gitbook/assets/image (147).png" alt="macOS Versions Count (Donut chart)" width="413"><figcaption></figcaption></figure>

Clicking any item in the donut chart opens a table view of the full dataset for that item. Each device listed in the table can also be clicked to launch the specific device modal.

### Windows 11 Readiness Checks (Donut chart)

Provides a count of Windows devices and their Windows 11 readiness state, using the **UpgradeEligibility** property for the counts. The donut chart data is grouped by the following **UpgradeEligibility** values:

* **NotCapable**
* **Upgraded**’
* **Capable**
* **Unknown**

<figure><img src="../../../../.gitbook/assets/image (148).png" alt="Windows 11 Readiness Checks (Donut chart)" width="443"><figcaption></figcaption></figure>

Clicking any item in the donut chart opens a table view of the full dataset for that item. Each device listed in the table can also be clicked to launch the specific device modal.

<figure><img src="../../../../.gitbook/assets/image (149).png" alt="Example table" width="563"><figcaption></figcaption></figure>

### Supported Windows Versions

This data table is populated with Windows OS support lifecycle information, including release and end of support dates for Windows 10 and 11 operating systems. The data is obtained directly from Microsoft.

<figure><img src="../../../../.gitbook/assets/image (150).png" alt="Supported Windows Versions" width="563"><figcaption></figcaption></figure>
