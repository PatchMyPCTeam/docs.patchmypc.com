# License Validation Request Declined in Patch My PC Cloud

_Applies to: Patch My PC Cloud_

{% hint style="danger" %}
**Private Preview**

This feature is currently available only through an invitation-only Private Preview, as both the feature and the documentation are under development, incomplete, and subject to change.

Please do not share links to these docs with others outside of the Private Preview.

Once this feature is released, it will be announced, and this banner will be removed.
{% endhint %}

In Patch My PC (PMPC) Cloud, if a License Owner declines your License Validation request, you will receive the [License Validation Request Declined](../../../technical-references/example-license-validation-emails/license-validation-request-declined.md) email stating this. The banner at the top of your Cloud Portal will also change to:

**A license validation request was declined**

The Cloud Portal will also display the **License Validation Request Declined** screen, allowing you to click **Resubmit** to resubmit the request if you disagree with the decline decision, at which point the [Validation Pending](validation-pending.md) screen is displayed.

<figure><img src="../../../../../../../.gitbook/assets/image (2140).png" alt="‘License Validation Request Declined’ screen" width="563"><figcaption></figcaption></figure>

{% hint style="danger" %}
**Important**

If a License Validation request is declined for an existing Cloud Company, it will continue to function normally.

However, if a License Validation Request is declined for a new Cloud Company, that company will be in Read-Only mode until License Validation is successfully completed.
{% endhint %}

{% hint style="info" %}
**Note**

If you attempt to submit more than three License Validation requests in a 24-hour period, you will be unable to and will see the following:

**You’ve reached the maximum number of send validation attempts. Please try again later.**
{% endhint %}
