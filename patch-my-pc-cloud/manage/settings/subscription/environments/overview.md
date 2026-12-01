# Overview of Environments in Patch My PC Cloud

_Applies to: Patch My PC Cloud_

{% hint style="danger" %}
**Private Preview**

This feature is currently available only through an invitation-only Private Preview, as both the feature and the documentation are under development, incomplete, and subject to change.

Please do not share links to these docs with others outside of the Private Preview.

Once this feature is released, it will be announced, and this banner will be removed.
{% endhint %}

The **Environments** tab is a new component of the _License Validation_ feature that lets multiple Patch My PC (PMPC) Cloud Companies share the same Cloud license without changing which Cloud Company manages the license.

For example, your organization may have different Intune tenants for separate business units, regions/test labs, with each one represented by its own Cloud Company, while still needing to use the same Cloud license.

Instead of moving the license between those Cloud Companies, you can add each as an _Environment_ and then decide how many of the devices associated with your license are allocated to each Cloud Company.

{% hint style="info" %}
**Note**

The _Environments_ feature is not the same as multi-tenant management. The _Environments_ feature allows multiple Cloud Companies to use the same PMPC license while keeping license management centralized in one Cloud Company. It does not provide access to another Cloud Company or cross-Cloud Company deployment management.

Also, the **Environments** tab will not be shown until you complete [License Validation](../subscription-plans/license-validation/validate-ownership.md) for this PMPC Cloud Company.
{% endhint %}

<figure><img src="../../../../../.gitbook/assets/image (1883).png" alt="‘Environments’ tab" width="563"><figcaption></figcaption></figure>

The **Environments** tab shows the following information:

* **Environment Capacity -** Shows the license type.
* **Devices -** Shows the total number of devices this license covers, as well as:
  * **Allocated –** The number of devices out of the total that are currently allocated to a Cloud Company
  * **Pending -** The number of devices out of the total that have been allocated to a Cloud Company that has been invited to join this Cloud Company, but for which the invitation is pending.
  * **Available -** The number of devices out of the total that are currently not allocated to a Cloud Company
* **Environments -** Shows the total number of Environments (each Cloud Company is classed as an Environment) that are currently using this Cloud License.

{% hint style="info" %}
**Note**

The total number of Environments you can manage for a single license key depends on both your subscription level and the number of devices purchased. The number of devices managed across all Environments cannot exceed the total number of devices covered by the license.
{% endhint %}

{% hint style="success" %}
**Tip**

If you need more devices, you can [request additional licenses](../subscription-plans/license/request-additional-devices.md).
{% endhint %}

If you also manage multiple Cloud Companies, any companies managing the licenses on behalf of other Cloud Companies will have a green key shown beside them on the **Select the Company You Want to Sign In To** screen.

<figure><img src="../../../../../.gitbook/assets/image (1885).png" alt="‘Select the Company You Want to Sign In To’ screen showing a green key beside Cloud Companies that manage licenses on behalf of other companies" width="563"><figcaption></figcaption></figure>

From the Environments tab, you can:

* [Add an Environment](add-environment.md)
* [Edit an Environment](edit-environment.md)
* [Unlink an Environment](unlink-environment.md)
