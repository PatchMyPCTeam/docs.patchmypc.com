---
description: Dashboard items for managed Intune devices.
---

# Devices tab

All dashboard items in this view are populated using properties from managed devices.

<figure><img src="../../../../.gitbook/assets/image (22).png" alt="&#x27;Devices&#x27; tab" width="563"><figcaption></figcaption></figure>

### Managed Devices (Dash-stat)

Provides a total count of all Windows and macOS devices. The footer item uses the **complianceState** property to show a count of non-compliant devices.

<figure><img src="../../../../.gitbook/assets/image (140).png" alt="Managed Devices (Dash-stat)" width="442"><figcaption></figcaption></figure>

Clicking this item loads a table list view of the full dataset. Each device listed in the table can also be clicked to launch the specific device modal.

**General** tab shows managed device properties.

<figure><img src="../../../../.gitbook/assets/image (4404).png" alt="&#x27;General&#x27; tab" width="563"><figcaption></figcaption></figure>

**Apps** tab shows the managed app installation states for the specific device. The additional tabs (**Required Apps** and **Available Apps**), show lists of apps based on their install intent, which is read from the **assignments** property. Each item in the list can be clicked to launch the specific app modal.

<figure><img src="../../../../.gitbook/assets/image (4402).png" alt="&#x27;App&#x27; tab" width="563"><figcaption></figcaption></figure>

**Discovered apps** tab shows a list of discovered apps from Intune device inventory.

<figure><img src="../../../../.gitbook/assets/image (4403).png" alt="&#x27;Discovered apps&#x27; tab" width="563"><figcaption></figcaption></figure>

Each item in the list can be clicked to launch the specific discovered app modal.

### Low Disk Space % (Dash-stat)

Provides a count of all Windows and macOS devices with less than 20% free space of the system drive. This item uses both the **totalStorageSpaceInBytes** and **freeStorageSpaceInBytes** properties to calculate the counts.

<figure><img src="../../../../.gitbook/assets/image (277).png" alt="Low Disk Space % (Dash-stat)" width="438"><figcaption></figcaption></figure>

Clicking this item loads a table list view of the full dataset. Each device listed in the table can be clicked to launch the specific device modal.

### Device Encryption (Dash-stat)

Provides a count of the encryption status of all Windows and macOS devices, and uses the **isEncrypted** property for the count.

<figure><img src="../../../../.gitbook/assets/image (259).png" alt="Device Encryption (Dash-stat)" width="438"><figcaption></figcaption></figure>

Clicking this item loads a table list view of the full dataset. Each device listed in the table can also be clicked to launch the specific device modal.

### Stale Devices (Dash-stat)

Provides a count of all Windows and macOS devices that have not reported a successful Intune device check-in for over 45 days. This item uses the **lastSyncDateTime** property for the count.

<figure><img src="../../../../.gitbook/assets/image (260).png" alt="Stale Devices (Dash-stat)" width="438"><figcaption></figcaption></figure>

Clicking this item loads a table list view of the full dataset. Each device listed in the table can be clicked to launch the specific device modal.

### Device Types (Donut chart)

Provides a count of Windows and macOS managed device types. This uses the **deviceOperatingSystemSummary** property from the **ManagedDeviceOverview** endpoint.

<figure><img src="../../../../.gitbook/assets/image (261).png" alt="Device Types (Donut chart)" width="434"><figcaption></figcaption></figure>

Clicking any item in the donut chart loads a table list view of the full dataset related to the clicked item. Each device listed in the table can be clicked to open the corresponding device modal.

### Device Details (Donut chart)

Provides a count of Windows and macOS managed device models, and uses the **model** for the counts.

<figure><img src="../../../../.gitbook/assets/image (4287).png" alt="Device Details" width="196"><figcaption></figcaption></figure>

Clicking any item in the donut chart loads a table list view of the full dataset related to the clicked item. Each device listed in the table can be clicked on to launch the specific device modal.

You can also switch between **Device Manufacturer** and **Device Model** by clicking the hamburger menu for this donut.

### Managed Devices - Last Check-in (Donut chart)

Provides a count of Windows and macOS managed device last check-in data/time. This uses the **lastSyncDateTime** for **Today**, **Last 3 Days**, **Over 7 Days**, **Over 14 Days**, and **Over 30 Days** counts.

<figure><img src="../../../../.gitbook/assets/image (265).png" alt="Managed Devices - Last Check-in (Donut chart)" width="439"><figcaption></figcaption></figure>

Clicking any item in the donut chart loads a table list view of the full dataset related to the clicked item. Each device listed in the table can be clicked on to launch the specific device modal.

### Devices Not Encrypted (Table list)

Provides a table list view for all Windows and macOS managed devices that are not encrypted. This uses the **isEncrypted** property equals **false**. Clicking on any item in the table list launches the specific device modal.

<figure><img src="../../../../.gitbook/assets/image (267).png" alt="Devices Not Encrypted (Table list)" width="563"><figcaption></figcaption></figure>
