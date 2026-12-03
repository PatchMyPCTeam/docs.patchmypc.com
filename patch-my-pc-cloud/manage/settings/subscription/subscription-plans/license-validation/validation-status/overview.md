# Overview of License Validation Status in Patch My PC Cloud

_Applies to: Patch My PC Cloud_

{% hint style="danger" %}
**Private Preview**

This feature is currently available only through an invitation-only Private Preview, as both the feature and the documentation are under development, incomplete, and subject to change.

Please do not share links to these docs with others outside of the Private Preview.

Once this feature is released, it will be announced, and this banner will be removed.
{% endhint %}

After a License Validation request has been [submitted](../validate-ownership.md#to-submit-a-license-validation-request), we check that the email address of the person submitting the request matches the License Owners we have on record.

Depending on the outcome, we display one of the following validation status messages:

* [License Validation Has Been Completed Successfully](license-validation-completed-successfully.md)
* [Validation Pending](validation-pending.md)
* [License Validation Pending](license-validation-pending.md)
* [License Already in Use](../../../technical-references/license-already-use.md)
* [License Validation Request Declined](license-validation-request-declined.md)
* [Validation Request Couldn’t Be Sent](validation-request-not-sent.md)
* [Validation Request Expired](validation-request-expired.md)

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

See [Manage License Validation Requests](../manage-license-validation-requests.md) for more details.
{% endhint %}
