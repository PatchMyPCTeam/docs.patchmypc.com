# Overview of License Validation in Patch My PC Cloud

_Applies to: Patch My PC Cloud_

{% hint style="danger" %}
**Private Preview**

This feature is currently available only through an invitation-only Private Preview, as both the feature and the documentation are under development, incomplete, and subject to change.

Please do not share links to these docs with others outside of the Private Preview.

Once this feature is released, it will be announced, and this banner will be removed.
{% endhint %}

The _License Validation_ feature of Patch My PC (PMPC) Cloud is designed to improve how licenses and customer information are managed in PMPC Cloud.

It is a one-time process that establishes a clear, trusted relationship between a PMPC Cloud license, the Cloud Company, and the License Owners (each license can have several owners) we have on record.

{% hint style="info" %}
**Note**

If you are unsure who the License Owner(s) are for your PMPC Cloud license, please look at the obfuscated email address in the emails you will receive during the License Validation process to help you determine who to contact. See [Example License Validation Emails](../../technical-references/example-license-validation-emails/) for more information.

Likewise, if the License Owners for your PMPC Cloud license changes, please inform us by contacting [sales@patchmypc.com](mailto:sales@patchmypc.com) before starting the [Validate Ownership](validate-ownership.md) process.
{% endhint %}

The _License Validation_ feature also lays the foundation for additional license capabilities and account management we plan to introduce in the future, making it easier to manage contacts, licensing information, and visibility into support cases directly from PMPC Cloud.

{% hint style="danger" %}
**Important**

The functionality of existing Cloud Companies is unaffected if License Validation has not been started or is in progress.

However, all new Cloud Companies will need to successfully complete license validation and will be in read-only mode  until they do so.
{% endhint %}

As License Validation is required to be completed for all Cloud Companies, if you sign in to your Cloud Company with a user account with the [Full Admin](../../../users/user-roles-reference.md) role, you will see the **Validate License Ownership** screen, which means you can start the License Validation process.

<figure><img src="../../../../../../.gitbook/assets/image (1693).png" alt="‘Validate License Ownership’ screen" width="563"><figcaption></figcaption></figure>

If this appears, it does not mean there is a problem with your Cloud Company. We are simply asking you to confirm which Cloud Company is authorized to manage the license through a process we call a _License Validation Request._

Your Cloud Company will continue to function normally unless you:

* Change the license key your Cloud Company uses from one that has been validated to one that has not. Functionality of your Cloud Company will be paused until License Validation is completed successfully. Whilst validation is pending, or if the validation fails or cannot be completed, then functionality of your Cloud Company will remain paused.
* Are a new customer and enter a license key for which you are not the License Owner.

If you click **Close**, you will see the **License Validation Required** banner/section appear on the **Home** and **Subscription** pages.

<figure><img src="../../../../../../.gitbook/assets/image (1694).png" alt="‘License Validation Required’" width="563"><figcaption></figcaption></figure>

{% hint style="info" %}
**Note**

Clicking **Learn More** re-opens the [Validate License Ownership](validate-ownership.md) screen where you can find out more information.

You will see the **License Validation Required** banner/section appear if you [Use a Different License Key](../license/license-key.md#use-a-different-license-key).
{% endhint %}

The **License Validation Required** banner/section will continue to appear until you have completed [License Validation](validation-status/license-validation-completed-successfully.md) successfully.

{% hint style="info" %}
**Note**

New customers onboarding a new Cloud Company must complete the License Validation process as part of the onboarding process. Until License Validation has been completed successfully, the Cloud Company will remain in Read-Only node.
{% endhint %}
