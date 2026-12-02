# License Validation Pending in Patch My PC Cloud

_Applies to: Patch My PC Cloud_

{% hint style="danger" %}
**Private Preview**

This feature is currently available only through an invitation-only Private Preview, as both the feature and the documentation are under development, incomplete, and subject to change.

Please do not share links to these docs with others outside of the Private Preview.

Once this feature is released, it will be announced, and this banner will be removed.
{% endhint %}

If two Cloud Companies (Company A and Company B) attempt to use the same license key, the License Validation process works as follows.

Both Cloud Companies will be prompted to complete [License Validation](../overview.md).

The first Cloud Company (Company A) will [submit a License Validation request](../validate-ownership.md#to-submit-a-license-validation-request) and go through the normal flow.

If a second Cloud Company (Company B), is using the same license key as Company A,  the **License Validation Pending** screen is displayed, stating that because another Cloud Company (Company A) has already submitted a License Validation request for this license to the License Owners, and because only one request can be in progress at a time, another License Validation request from Company B for the same license key has not been submitted.

<figure><img src="../../../../../../../.gitbook/assets/image (2089).png" alt="‘License Validation Pending’ screen" width="563"><figcaption></figcaption></figure>

When you click **Close**, the **Home** page updates to show **License Validation Pending**, and the banner changes to **License validation has been requested by another Cloud Company and is awaiting review by the license owner**.

<figure><img src="../../../../../../../.gitbook/assets/image (2088).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
**Note**

If you are performing License Validation for an existing Cloud Company, it will continue to function normally whilst a Validation Request is Pending.

However, if you are performing License Validation for a new Cloud Company, it will remain in Read-Only mode until License Validation is successfully completed.
{% endhint %}

A new License Validation request can be submitted if the existing request is declined or expires (after seven days).

{% hint style="info" %}
**Note**

You can only submit a maximum of three License Validation requests in a 24-hour period. If you try to submit more, you will be unable to and will see the following error:

**You’ve reached the maximum number of send validation attempts. Please try again later.**
{% endhint %}

## License Validation request Approved

If the License Owners approve the License Validation request submitted by Company A, in Company B, the **License Validation Updated** screen is shown, stating that this license key has already been validated for a different Cloud Company by the License Owners whose obfuscated email address is shown, and that the license key is now managed by a different Cloud Company.

<figure><img src="../../../../../../../.gitbook/assets/image (2090).png" alt=""><figcaption></figcaption></figure>















