# Accept an Invitation to join an Environment in Patch My PC Cloud

_Applies to: Patch My PC Cloud_

{% hint style="danger" %}
**Private Preview**

This feature is currently available only through an invitation-only Private Preview, as both the feature and the documentation are under development, incomplete, and subject to change.

Please do not share links to these docs with others outside of the Private Preview.

Once this feature is released, it will be announced, and this banner will be removed.
{% endhint %}

When a Cloud Company [invites](add-environment.md#to-add-an-environment) another Cloud Company to share its license key, the invited user receives the **You’ve Been Invited to Connect a Company** email.

{% hint style="info" %}
**Note**

See [Example "You’ve Been Invited to Connect a Company" Email](../technical-references/example-environments-emails/you-been-invited-connect-company.md) for an example.
{% endhint %}

If the invitation is accepted, the invited Cloud Company can use the license allocation provided by the Cloud Company managing the license.

## To review an invitation

{% stepper %}
{% step %}
### Open the invitation email

Open the **You’ve Been Invited to Connect a Company** email.
{% endstep %}

{% step %}
### Click 'Review Invitation'

Click **Review Invitation**, which opens a browser window prompting you to sign in to your Cloud Company (if you are not already), followed by the **Environment Invitation** screen showing a list of Cloud Companies in which you are at least a Full Admin and from which you can choose to attach to the Cloud Company you are being invited to attach to.

{% hint style="info" %}
**Note**

Invitations expire after seven days. If you click **Review Invitation** on an expired invitation, you will see the **Request Expired** screen. You will need to request a new invitation so that you can accept.

!['Request Expired' screen](<../../../../../.gitbook/assets/image (1950).png>)
{% endhint %}

<figure><img src="../../../../../.gitbook/assets/image (1972).png" alt="‘Environment Invitation’ screen" width="563"><figcaption></figcaption></figure>

{% hint style="info" %}
**Note**

A Cloud Company can be linked as an Environment only when eligible.

Cloud Companies are not eligible if they already:

* Manage another license and have their own Environments.
* Have an association with an MSP Plus license (applies to both Parent and Child customers).
* Invited a user who does not hold the **Full Admin** or **License Admin** user roles.
{% endhint %}
{% endstep %}

{% step %}
### Select the relevant Cloud Company, and Decline or Accept

Select the relevant Cloud Company, then either:

* Click **Decline** or ignore the invitation to reject it.
* Check the **Accept all terms and Conditions** checkbox, followed by **Accept Invitation** to accept it.

<figure><img src="../../../../../.gitbook/assets/image (1990).png" alt="Checking the ‘Accept all terms and conditions’ checkbox, followed by ‘Accept Invitation’ to accept it" width="563"><figcaption></figcaption></figure>
{% endstep %}
{% endstepper %}

The user accepting the invitation is signed in to the Cloud Portal of the Cloud Company that accepted the invitation. The **Subscription** page updates to show the:

* **Environment Status** section, which shows **Connected** to indicate this Cloud Company’s subscription is connected to another Cloud Company.
* **Allocated Devices** to show the number of devices allocated to this Cloud Company from the connected Cloud Company.

<figure><img src="../../../../../.gitbook/assets/image (2004).png" alt="‘Subscription’ page updating on the Cloud Company that accepted the invitation" width="563"><figcaption></figcaption></figure>

When an invitation is accepted, the **Devices** and **Environments** sections of the **Environments** tab in the Cloud Company that sent the invite are updated. The **Status** of the invited Cloud Company that has accepted the invitation is also updated to **Active**.

<figure><img src="../../../../../.gitbook/assets/image (2031).png" alt="Updated ‘Environment’ tab on the Cloud Company that added the Environment" width="563"><figcaption></figcaption></figure>
