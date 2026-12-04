---
description: Dashboard items for configuration profiles, Autopilot, and Defender.
---

# Configuration tab

All dashboard items in this view are populated from properties of a collection of Intune objects, including managed device properties, Autopilot state events, and Windows Defender properties.

<figure><img src="../../../../.gitbook/assets/image (4289).png" alt="Configuration tab" width="563"><figcaption></figcaption></figure>

### Managed Devices (Dash-stat)

Provides a total count of all Windows and macOS devices. The footer item uses the **complianceState** property to show a count of non-compliant devices.

<figure><img src="../../../../.gitbook/assets/image (140).png" alt="Managed Devices (Dash-stat)" width="442"><figcaption></figcaption></figure>

Clicking this item loads a table list view of the full dataset. Each device listed in the table can also be clicked to launch the specific device modal.

### Device Configuration Profile Issues (Dash-stat)

Provides a total count of all device configuration profiles (targeting Windows and macOS devices) that have either **conflict** or **error** assignment status.

<figure><img src="../../../../.gitbook/assets/image (3893).png" alt="Device Configuration Profile Issues (Dash-stat)" width="411"><figcaption></figcaption></figure>

Clicking this item loads a table list view of the full dataset. The table lists the policy name and the number of devices reporting ‘conflict’ or ‘error’ assignment status. Items in the table list cannot be clicked.

<figure><img src="../../../../.gitbook/assets/image (3894).png" alt="Table list view of the full dataset" width="563"><figcaption></figcaption></figure>

### Autopilot Events (Dash-stat)

Provides a total count of all Autopilot events. The footer item uses the **DeploymentState** property with the value **Failure** to show the count of events reporting **failure**.

<figure><img src="../../../../.gitbook/assets/image (151).png" alt="Autopilot Events (Dash-stat)" width="359"><figcaption></figcaption></figure>

Clicking this item loads a table list view of the full dataset. Items in the table list cannot be clicked on in the current release.

<figure><img src="../../../../.gitbook/assets/image (152).png" alt="Example table list" width="563"><figcaption></figcaption></figure>

### Autopilot Devices (Dash-stat)

Provides the total count of Autopilot-registered devices.

<figure><img src="../../../../.gitbook/assets/image (153).png" alt="Autopilot Devices (Dash-stat)" width="359"><figcaption></figcaption></figure>

Clicking this item loads a table list view of the full dataset. Items in the table list cannot be clicked on in the current release.

<figure><img src="../../../../.gitbook/assets/image (154).png" alt="Example table" width="563"><figcaption></figcaption></figure>

Clicking any item in the donut chart opens a table view of the full dataset for that item. Clicking any item in the table opens the corresponding device modal.

### Device Encryption Summary (Donut chart)

Provides a total count of managed device encryption status. The donut chart data is grouped by **EncryptionStatus** property.

<figure><img src="../../../../.gitbook/assets/image (4356).png" alt="Device Encryption Summary (Donut chart)" width="211"><figcaption></figcaption></figure>

Clicking any item in the donut chart opens a table view of the full dataset for that item. Clicking any item in the table list launches the specific device modal.

Also, clicking the hamburger menu allows you to switch between **Encryption Status** and **Encryption Readiness**.

### Configuration Profile Issues (Donut chart)

Provides a total count of all device configuration profile types (targeting Windows and macOS devices) that have either **conflict** or **error** assignment events; grouped by policy type.

<figure><img src="../../../../.gitbook/assets/image (3968).png" alt="Configuration Profile Issues (Donut chart)" width="355"><figcaption></figcaption></figure>

Clicking any item in the donut chart opens a table view of the full dataset for that item. The table lists the policy name and the number of devices reporting ‘conflict’ or ‘error’ assignment status. Items in the table cannot be clicked.

<figure><img src="../../../../.gitbook/assets/image (3969).png" alt="Example table" width="563"><figcaption></figcaption></figure>

### Autopilot Deployment States (Donut chart)

Provides a total count of Autopilot events. The donut chart data is grouped by **DeploymentState** property.

<figure><img src="../../../../.gitbook/assets/image (3970).png" alt="Autopilot Deployment States (Donut chart)" width="438"><figcaption></figcaption></figure>

Clicking any item in the donut chart opens a table view of the full dataset for that item. Items in the table list cannot be clicked.

<figure><img src="../../../../.gitbook/assets/image (3971).png" alt="Example table" width="563"><figcaption></figcaption></figure>

### Autopilot Device Enrollment States (Donut chart)

Provides a total count of Autopilot events. The donut chart data is grouped by **EnrollmentState** property.

<figure><img src="../../../../.gitbook/assets/image (3972).png" alt="Autopilot Device Enrollment States (Donut chart)" width="356"><figcaption></figcaption></figure>

Clicking any item in the donut chart loads a table list view of the full dataset related to the clicked item. Items in the table list cannot be clicked.

<figure><img src="../../../../.gitbook/assets/image (3973).png" alt="Example table" width="563"><figcaption></figcaption></figure>

### Unhealthy Defender Agents (Donut chart)

Provides a total count of specific properties reported in the **Unhealthy endpoints** dataset from Intune (**Endpoint security > Antivirus**).

The donut chart data is grouped by the following properties:

* **MalwareProtectionEnabled**
* **NetworkInspectionSystemEnabled**
* **RealTimeProtectionEnabled**
* **SignatureUpdateOverdue**

<figure><img src="../../../../.gitbook/assets/image (3975).png" alt="Unhealthy Defender Agents (Donut chart)" width="416"><figcaption></figcaption></figure>

Clicking any item in the donut chart opens a table view of the full dataset for that item. Clicking any item in the table opens the corresponding device modal.

<figure><img src="../../../../.gitbook/assets/image (3976).png" alt="Example table" width="563"><figcaption></figcaption></figure>

### Device Enrollment Types (Donut chart)

Provides a count based on the **DeviceEnrollmentType** property for Windows and macOS managed devices. Clicking any segment opens the corresponding device modal.

<figure><img src="../../../../.gitbook/assets/image (4291).png" alt=""><figcaption></figcaption></figure>

### Autopilot Enrollment Profile States (Donut chart)

Provides a total count of Autopilot devices by enrolment profile assignment state. The donut chart data is grouped by **DeploymentProfileAssignmentStatus** property.

<figure><img src="../../../../.gitbook/assets/image (3977).png" alt="Autopilot Enrollment Profile States (Donut chart)" width="363"><figcaption></figcaption></figure>

Clicking any item in the donut chart opens a table view of the full dataset for that item. Items in the table list cannot be clicked.

<figure><img src="../../../../.gitbook/assets/image (3978).png" alt="Example table" width="563"><figcaption></figcaption></figure>
