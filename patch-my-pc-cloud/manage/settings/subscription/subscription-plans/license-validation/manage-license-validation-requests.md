# Manage License Validation Requests in Patch My PC Cloud

_Applies to: Patch My PC Cloud_

{% hint style="danger" %}
**Private Preview**

This feature is currently available only through an invitation-only Private Preview, as both the feature and the documentation are under development, incomplete, and subject to change.

Please do not share links to these docs with others outside of the Private Preview.

Once this feature is released, it will be announced, and this banner will be removed.
{% endhint %}

If you are registered as a License Owner of a Patch My PC (PMPC) Cloud license and someone submits a [License Validation request](validate-ownership.md#to-submit-a-license-validation-request), you will receive a License Validation request email.

This email allows you to validate a license associated with your organization.

{% hint style="info" %}
**Note**

You do not need a Cloud Portal account to respond to the License Validation request, as everything is handled via the links in the email.
{% endhint %}

## To review a License Validation request

{% stepper %}
{% step %}
### Open the email

Open the **License Validation** request email.

{% hint style="info" %}
**Note**

If there are several License Owners, all of them will receive the License Validation request email. See [Example License Ownership Validation Required Email](../../technical-references/example-license-validation-emails/license-ownership-validation-required.md) for an example.
{% endhint %}
{% endstep %}

{% step %}
### Review the request

The request email contains all the relevant details you need to confirm whether you recognize the Cloud Company and user who submitted the License Validation request and is requesting authorization to manage the license.
{% endstep %}

{% step %}
### Click either 'Decline' or 'Approve'

Click either **Decline** or **Approve**.

<figure><img src="../../../../../../.gitbook/assets/image (1726).png" alt="‘Approve’ or ‘Decline’" width="534"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Click 'Decline'

Click **Decline** if you do not recognize the Cloud Company or do not want it to manage the license. The **Request Declined** screen is displayed, confirming your decision and providing additional information.

<figure><img src="../../../../../../.gitbook/assets/image (1848).png" alt="‘Request Declined’ screen" width="563"><figcaption></figcaption></figure>

The user submitting the License Validation request will receive the [License Validation Request Declined](../../technical-references/example-license-validation-emails/license-validation-request-declined.md) email informing them that their License Validation request has been declined and they cannot co-manage the license.

They will also be able to resubmit a new License Validation request if they disagree with their request being declined.

{% hint style="info" %}
**Note**

Up to three License Validation requests can be submitted in a 24-hour period. If someone tries to submit more, they will be prevented and see the following:

**You’ve reached the maximum number of send validation attempts. Please try again later.**
{% endhint %}
{% endstep %}

{% step %}
### Click 'Approve'

Click **Approve** if you recognize the Cloud Company and are happy for the person submitting the License Validation request to assign it to this Cloud Company. The **Request Approved** screen is displayed, confirming your decision and providing additional information. The user submitting the License Validation request will receive the [License Validation Request Approved](../../technical-references/example-license-validation-emails/license-validation-request-approved.md) email informing them that their License Validation request has been approved and they can now manage the license.

<figure><img src="../../../../../../.gitbook/assets/image (1809).png" alt="‘Request Approved’ screen" width="563"><figcaption></figcaption></figure>
{% endstep %}
{% endstepper %}

## Multiple License Owners

If the license has more than one License Owner, only the first approved response is recorded. If either:

* One License Owner has already responded to a License Validation request and a second License Owner then responds to the same request

or

* A License Owner changes their mind and tries to click a different option on the License Validation request that they previously actioned; then the **Request Already Processed** screen is displayed.

<figure><img src="../../../../../../.gitbook/assets/image (1855).png" alt="‘Request Already Processed’ screen" width="563"><figcaption></figcaption></figure>

## Request Expired

If a License Owner attempts to action a License Validation request that has expired (requests expire after seven days), the **Request Expired** screen is shown.

<figure><img src="../../../../../../.gitbook/assets/image (1866).png" alt="‘Request Expired’ screen" width="563"><figcaption></figcaption></figure>

At this point, the only option is for the user who submitted the original License Validation request to resubmit it.

{% hint style="info" %}
**Note**

See [Validation Request Expired](validation-status/validation-request-expired.md) for more information.
{% endhint %}
