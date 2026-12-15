# Manage Usage Limits in your Patch My PC Cloud Company

_Applies to: Patch My PC Cloud_

As Patch My PC (PMPC) Cloud is hosted on Cloud infrastructure, it has several usage limits which are determined by the type of license your PMPC Cloud company is running.

{% hint style="info" %}
**Note**

See [Cloud Product Limits](../../../product-limits.md) for more information.
{% endhint %}

The _Usage_ feature is designed to help you monitor these usage limits so you can ensure you do not exceed them.

{% hint style="info" %}
**Note**

The **Usage** tab is not available to MSPs and their child companies.
{% endhint %}

## To see the usage information for your Cloud Company

{% stepper %}
{% step %}
### Sign in to the Cloud Portal


{% endstep %}

{% step %}
### **Navigate to 'Settings | Company'.**

<figure><img src="../../../../.gitbook/assets/image (3399).png" alt="Navigating to “Settings | Company”" width="563"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### **Click the 'Usage' tab**

On the **Company** page, click the **Usage** tab.

<figure><img src="../../../../.gitbook/assets/image (2410).png" alt=""><figcaption></figcaption></figure>
{% endstep %}
{% endstepper %}







1.
2. On the **Company** page, click the **Usage** tab.

<figure><img src="../../../../.gitbook/assets/image (3400).png" alt="Clicking the “Usage” tab" width="563"><figcaption></figcaption></figure>

The **Usage Info** for this company is shown, which is explained below.

{% hint style="info" %}
**Note**

The usage information displayed is determined by the user role assigned to the user viewing the **Usage** tab. For example, a user assigned the **Custom App Admin** role will not see any of the deployment-related usage information.

See [Cloud User Roles Reference](../users/user-roles-reference.md) for more information.

Also, any devices managed by Microsoft Defender for Endpoint (MDE) are not included in device counts.
{% endhint %}

<figure><img src="../../../../.gitbook/assets/image (2401).png" alt="&#x27;Usage&#x27; information" width="431"><figcaption></figcaption></figure>

<table><thead><tr><th width="211" valign="top">Field</th><th valign="top">Shows the...</th></tr></thead><tbody><tr><td valign="top">License Type</td><td valign="top">Type of PMPC License this company is running, which determines the limits.</td></tr><tr><td valign="top">Devices Patched</td><td valign="top"><p>Displays the count of devices patched based on the following rules:</p><p></p><ul><li>If at least one deployment is assigned to <strong>All Users</strong> or <strong>All Devices</strong>, the tile displays the total number of Windows devices active within the last 21 days (macOS devices are excluded).</li><li>If no deployments are assigned to <strong>All Users</strong> or <strong>All Devices</strong>, the device count is calculated separately for each deployed app by adding together the number of devices (in the following deployment states: Failed, Installed, Not Applicable, Not Installed, and Pending Install). The highest total across all apps is then used as the <strong>Devices Patched</strong> count.</li><li>If no Deployments exist, the device count is <strong>0</strong>.</li></ul></td></tr><tr><td valign="top">Windows Deployments</td><td valign="top">The number of Windows deployments that have been created out of the total allowed.</td></tr><tr><td valign="top">macOS Deployments</td><td valign="top"><p>The number of macOS deployments that have been created out of the total allowed.</p><p><mark style="color:blue;"><strong>NOTE:</strong></mark></p><p>If you do not have the macOS license feature enabled, the usage will show as <strong>N/A</strong>.</p><p>You can click <strong>Request a Quote</strong> if you would like a quote for managing your macOS devices using PMPC Cloud.</p></td></tr><tr><td valign="top">Number of Custom Apps</td><td valign="top">The number of Custom Apps you have created out of the total allowed.</td></tr><tr><td valign="top">Max Storage Size (GB)</td><td valign="top">Total upload size of all files.</td></tr><tr><td valign="top">Deployments with Files</td><td valign="top">Total number of deployments you have created with extra files out of the total allowed.</td></tr></tbody></table>

{% hint style="info" %}
**Note**

Most usage values are updated dynamically. For example, if you create or delete something affected by a limit (such as a deployment), the usage information updates in real time. The only exception to this is the **Number of Devices**, which is updated hourly.

The color used to display each limit helps you easily see what your utilization rate is:

* <mark style="color:$success;">**Green**</mark> if you are using less than 50%
* <mark style="color:yellow;">**Yellow**</mark> if you are using between 50% and 99%
* <mark style="color:$danger;">**Red**</mark> if you have reached the limit.

If any item exceeds 90% utilization, a warning banner is displayed in the Portal, warning you of this.
{% endhint %}
