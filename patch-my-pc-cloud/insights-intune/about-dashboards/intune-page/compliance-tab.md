---
description: Dashboard items for Intune device and policy compliance.
---

# Compliance tab

All dashboard items in this view are populated using properties from a collection of Intune objects, including managed device compliance state and compliance policy information.

<figure><img src="../../../../.gitbook/assets/image (3880).png" alt="Compliance tab" width="563"><figcaption></figcaption></figure>

### Managed Devices (Dash-stat)

Provides a total count of all Windows and macOS devices. The footer item uses the **complianceState** property to show a count of non-compliant devices.

<figure><img src="../../../../.gitbook/assets/image (140).png" alt="Managed Devices (Dash-stat)" width="442"><figcaption></figcaption></figure>

Clicking this item loads a table list view of the full dataset. Each device listed in the table can also be clicked to launch the specific device modal.

### Non-compliant devices (Dash-stat)

Provides a total count of all Windows and macOS devices that are reporting a device compliance state not equal to **Compliant**. This item uses the **complianceState** property for the count.

<figure><img src="../../../../.gitbook/assets/image (3882).png" alt="Non-compliant devices (Dash-stat)" width="443"><figcaption></figcaption></figure>

Clicking this item loads a table list view of the full dataset. Each device listed in the table can also be clicked to launch the specific device modal.

### Non-compliant policies (Dash-stat)

Provides a total count of compliance policies targeting Windows and macOS devices that have one or more devices reporting non-compliant against the specific policy.

<figure><img src="../../../../.gitbook/assets/image (3883).png" alt="Non-compliant policies (Dash-stat)" width="442"><figcaption></figcaption></figure>

Clicking this item loads a table list view of the full dataset. Items in the table list cannot be clicked.

<figure><img src="../../../../.gitbook/assets/image (3884).png" alt="Table list view of the full dataset" width="563"><figcaption></figcaption></figure>

### Intune compliance policies (Dash-stat)

Provides a total count of compliance policies targeting Windows and macOS devices.

<figure><img src="../../../../.gitbook/assets/image (3885).png" alt="Intune compliance policies (Dash-stat)" width="443"><figcaption></figcaption></figure>

Clicking this item loads a table list view of the full dataset. Items in table list cannot be clicked.

### Device Compliance State (Donut chart)

Provides a count of Windows and macOS managed devices and their compliance state. This item uses the **complianceState** property for the count.

<figure><img src="../../../../.gitbook/assets/image (3886).png" alt="Device Compliance State (Donut chart)" width="363"><figcaption></figcaption></figure>

Clicking any item in the donut chart opens a table view of the full dataset for that item. Each device listed in the table can also be clicked to launch the specific device modal.

### Device Compliance By Type (Donut chart)

Provides a count of Windows and macOS managed devices and their compliance state grouped by device type. This item uses the **operatingSystem** and **complianceState** property for the counts.

<figure><img src="../../../../.gitbook/assets/image (3887).png" alt="Device Compliance By Type (Donut chart)" width="362"><figcaption></figcaption></figure>

Clicking any item in the donut chart opens a table view of the full dataset for that item. Each device listed in the table can also be clicked to launch the specific device modal.

### Policy Non-Compliant By Platforms (Donut chart)

Provides a total count of compliance policies targeting Windows and macOS devices that have one or more devices reporting non-compliant against the specific policy. The donut chart data is grouped by compliance policy platform targeted type property (**UnifiedPolicyPlatformType**).

<figure><img src="../../../../.gitbook/assets/image (3888).png" alt="Policy Non-Compliant By Platforms (Donut chart)" width="443"><figcaption></figcaption></figure>

Clicking any item in the donut chart opens a table view of the full dataset for that item. Items in the table list cannot be clicked.

### Compliance Policies By Platforms (Donut chart)

Provides a total count of compliance policies targeting Windows and macOS devices. The donut chart data is grouped by compliance policy platform, targeted type, and property (**windows10CompliancePolicy** or **macOSCompliancePolicy**).

<figure><img src="../../../../.gitbook/assets/image (3889).png" alt="Compliance Policies By Platforms (Donut chart)" width="442"><figcaption></figcaption></figure>

Clicking any item in the donut chart opens a table view of the full dataset for that item. Items in the table list cannot be clicked.

### Non-Compliant devices (Table list)

Provides a table list view including properties of Windows and macOS managed devices that have their **complianceState** property not equal to **Compliant**. Clicking any item in the table list launches the specific device modal.

<figure><img src="../../../../.gitbook/assets/image (3890).png" alt="Non-Compliant devices (Table list)" width="563"><figcaption></figcaption></figure>
