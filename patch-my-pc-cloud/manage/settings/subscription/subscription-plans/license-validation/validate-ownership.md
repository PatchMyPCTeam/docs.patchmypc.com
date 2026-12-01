# Validate Ownership of Your Patch My PC Cloud License

_Applies to: Patch My PC Cloud_

{% hint style="danger" %}
**Private Preview**

This feature is currently available only through an invitation-only Private Preview, as both the feature and the documentation are under development, incomplete, and subject to change.

Please do not share links to these docs with others outside of the Private Preview.

Once this feature is released, it will be announced, and this banner will be removed.
{% endhint %}

The **Validate License Ownership** screen is used to submit a license validation request. It is shown when you click **Learn More** beside the **License Validation Required** banner/section on the **Home** page.

{% hint style="info" %}
**Note**

See [Overview of License Validation](overview.md) for more information about the **License Validation Required** banner/section.
{% endhint %}

<figure><img src="../../../../../../.gitbook/assets/image (1717).png" alt="‘Validate License Ownership’ screen" width="563"><figcaption></figcaption></figure>

&#x20;

## To submit a License Validation request

Review all of the information on the **Validate License Ownership** screen carefully, and if you want to submit a License Validation request to confirm that this license is used with this Cloud Company, click **Submit**.

{% hint style="danger" %}
**Important**

As noted in the warning section of this screen, submit the validation request from the Cloud Company you want to use this license with going forward.

If you submit the validation request from a different Cloud Company, the current License Owners will receive the request and can either decline or, if it was approved in error, [reclaim the license](reclaim-license.md).

Once your Cloud Company that should have license management capabilities has had its license validated, you can [invite your other Cloud Companies as Environments](../../environments/add-environment.md). It is also supported to leave them completely separate, which would have no negative impact
{% endhint %}

Once you click **Submit**, we check that the email address of the person submitting the License Validation request matches the License Owners we have on record.

Depending on the outcome, we display one of the following validation status messages:

* [License Validation Has Been Completed Successfully](validation-status/license-validation-completed-successfully.md)
* [Validation Pending](validation-status/validation-pending.md)
* [License Validation Pending](validation-status/license-validation-pending.md)
* [License Already in Use](validation-status/license-already-use.md)
* [Validation Declined](validation-status/validation-declined.md)
* [Validation Request Couldn’t Be Sent](validation-status/validation-request-not-sent.md)
* [Validation Request Expired](validation-status/validation-request-expired.md)

Whilst License Validation is in progress, if you are validating:

* An existing Cloud Company, it will continue to function as normal.
* A new Cloud Company, it will operate in Read-Only mode until you successfully complete License Validation.

You will also see the following behaviors:

* A persistent banner indicating the status of License Validation is shown at the top of Cloud Portal and is shown across all pages.
* A banner on the **Home** page indicating the status of License Validation and any required action.
* The **Subscription** page shows a more detailed status of License Validation and any available actions.
* Various pop-ups are shown at user sign-in or immediately afterward to indicate important state changes with License Validation.
* Various emails are sent to the License Owners, the user submitting the License Validation request, or affected Cloud Company administrators depending on the event.

{% hint style="info" %}
**Note**

When submitting a License Validation request, you do not receive an email confirmation. You only receive an email when the License Owner acts on your License Validation request.
{% endhint %}

The License Validation request remains valid for seven days, after which time it expires. At this point (or if your request is declined), you can submit a new License Validation request.

{% hint style="info" %}
**Note**

See [Manage License Validation Requests](manage-license-validation-requests.md) for more details.
{% endhint %}
