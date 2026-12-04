---
description: Dashboard items for managed and discovered Intune applications.
---

# Applications tab

All dashboard items in this view are populated using properties from managed apps (Windows and macOS) and the install state data from the Intune tenant.

<figure><img src="../../../../.gitbook/assets/image (3861).png" alt="Applications tab" width="563"><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (3862).png" alt="Applications tab 2" width="563"><figcaption></figcaption></figure>

### Managed Apps (Dash-stat)

Provides a count of all Windows and macOS managed apps. The footer item uses the **isAssigned** property to show a count of unassigned apps.

<figure><img src="../../../../.gitbook/assets/image (3863).png" alt="Managed Apps (Dash-stat)" width="438"><figcaption></figcaption></figure>

Clicking this item loads a table list view of the full dataset. Each app listed in the table can also be clicked to launch the specific app modal.

**App modal Example:**

The **General** tab shows managed app properties, assignment, and device install state counts. Items in this view are not currently clickable.

<figure><img src="../../../../.gitbook/assets/image (4380).png" alt="App modal Example" width="563"><figcaption></figcaption></figure>

The **Install State** tab displays a donut chart of device install state, and two additional tabs show lists of device and user install states. Items in this view are not currently clickable.

<figure><img src="../../../../.gitbook/assets/image (3865).png" alt="&#x27;Install State&#x27; tab" width="563"><figcaption></figcaption></figure>

### Modified App – Last 24hrs (Dash-stat)

Provides a count of all Windows and macOS managed apps modified in the last 24hrs. This item uses the **lastModifiedDateTime** property for the count.

<figure><img src="../../../../.gitbook/assets/image (3866).png" alt="Modified App – Last 24hrs (Dash-stat)" width="436"><figcaption></figcaption></figure>

Clicking this item loads a table list view of the full dataset. Each app listed in the table can also be clicked to launch the specific app modal.

### Unassigned Apps (Dash-stat)

Provides a count of all Windows and macOS managed apps that are unassigned. This item uses the **isAssigned** property for the count.

<figure><img src="../../../../.gitbook/assets/image (3867).png" alt="Unassigned Apps (Dash-stat)" width="443"><figcaption></figcaption></figure>

Clicking this item loads a table list view of the full dataset. Each app listed in the table can also be clicked to launch the specific app modal.

### App Install Failed (Dash-stat)

Provides a count of all Windows and macOS managed apps that reporting a failed install state. This item uses the **FailedDeviceCount** property for the count. The footer item displays additional data from a slightly different perspective, showing how many apps are reporting **success** (**InstalledDeviceCount**) Vs how many apps have an active assignment (**isAssigned** is **true**).

<figure><img src="../../../../.gitbook/assets/image (3868).png" alt="App Install Failed (Dash-stat)" width="441"><figcaption></figcaption></figure>

In this example:

* 108 apps have **active** assignments
* Of those 108 apps, 32 are reporting **success**
* Of those 108 apps, 9 are reporting **failed**.

Clicking this item loads a table list view of the full dataset. Each app listed in the table can also be clicked to launch the specific app modal.

### Managed Apps (Table list)

Provides a table list view for all Windows and macOS managed apps. Clicking any item in the table list launches the specific app modal.

<figure><img src="../../../../.gitbook/assets/image (3869).png" alt="Managed Apps (Table list)" width="563"><figcaption></figcaption></figure>

### Managed App Types (Donut chart)

Provides a count of managed app types for Windows and macOS. This item uses the **platform** property for the count.

<figure><img src="../../../../.gitbook/assets/image (3870).png" alt="Managed App Types (Donut chart)" width="443"><figcaption></figcaption></figure>

Clicking any item in the donut chart loads a table list view of the full dataset related to the clicked item. Each app listed in the table can also be clicked to launch the specific app modal. For example:

<figure><img src="../../../../.gitbook/assets/image (3871).png" alt="Table list view of the full dataset related to the clicked item" width="563"><figcaption></figcaption></figure>

### Managed App Install States (Donut chart)

Provides a count of Windows and macOS managed app install states, using the following properties for the count:

* **FailedDeviceCount**
* **FailedUserCount**
* **InstalledDeviceCount**
* **InstalledUserCount**
* **PendingInstallDeviceCount**
* **PendingInstallUserCount**
* **NotApplicableDeviceCount**
* **NotApplicableUserCount**
* **NotInstalledDeviceCount**
* **NotInstalledUserCount**

In this example, the active selection of the donut chart shows that there are a total of 44 devices reporting **failed install status** across all apps.

<figure><img src="../../../../.gitbook/assets/image (3872).png" alt="Managed App Install States (Donut chart)" width="447"><figcaption></figcaption></figure>

Clicking any item in the donut chart loads a table list view of the full dataset related to the clicked item. The table view shows the **failed device count** grouped by app.

Each app listed in the table can also be clicked to launch the specific app modal. For example:

<figure><img src="../../../../.gitbook/assets/image (3873).png" alt="Table view showing the failed device count grouped by app" width="563"><figcaption></figcaption></figure>

### Discovered Apps (Dash-stat)

Provides a count of all discovered apps, collected by Intune Inventory.

<figure><img src="../../../../.gitbook/assets/image (3874).png" alt="Discovered Apps (Dash-stat)" width="438"><figcaption></figcaption></figure>

Clicking this item loads a table list view of the full dataset. Each discovered app listed in the table can also be clicked to launch the specific discovered app modal.

### Managed Devices - Discovered Apps (Table list)

Provides a table list view of all discovered apps, which are collected by Intune Inventory.

<figure><img src="../../../../.gitbook/assets/image (3875).png" alt="Managed Devices - Discovered Apps (Table list)" width="563"><figcaption></figcaption></figure>

Clicking any item in the table list launches the specific discovered app list view which shows all devices where the specific app has been discovered. For example:

<figure><img src="../../../../.gitbook/assets/image (3876).png" alt="Discovered app details example" width="563"><figcaption></figcaption></figure>
