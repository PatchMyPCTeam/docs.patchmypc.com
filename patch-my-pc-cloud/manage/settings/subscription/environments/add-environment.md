# Add an Environment in Patch My PC Cloud

_Applies to: Patch My PC Cloud_

{% hint style="danger" %}
**Private Preview**

This feature is currently available only through an invitation-only Private Preview, as both the feature and the documentation are under development, incomplete, and subject to change.

Please do not share links to these docs with others outside of the Private Preview.

Once this feature is released, it will be announced, and this banner will be removed.
{% endhint %}

As detailed in the [Overview of Environments](overview.md), multiple Patch My PC (PMPC) Cloud Companies can share the same Cloud license without changing which Cloud Company manages the license.

{% hint style="info" %}
**Note**

You can only add an existing Cloud Company as an environment. You cannot create a new Cloud Company and add it as an Environment using the **Environments** feature. You would first need to create the new Cloud Company and then add it as an Environment once it has completed the License validation process.

See [Onboarding](../../../../onboard-cloud.md) for more information.
{% endhint %}

## To add an Environment

{% stepper %}
{% step %}
### Sign in to the relevant Cloud Company

Sign in to the relevant Cloud Company that has successfully completed [License Validation](../subscription-plans/license-validation/overview.md) as either the License Owner or using an account that has been approved to manage the license for this company.
{% endstep %}

{% step %}
### Click the 'Environments' tab

Navigate to **Settings | Subscription** and click the **Environments** tab.
{% endstep %}

{% step %}
### Click 'Add Environment'

On the **Environments** tab, click **Add Environment**.

<figure><img src="../../../../../.gitbook/assets/image (1902).png" alt="Clicking ‘Add Environment’" width="563"><figcaption></figcaption></figure>

{% hint style="info" %}
**Note**

The **Add Environment** button is greyed out in the following scenarios:

* Once the number of Environments allowed by the license has been used. In this scenario, you will need to either [Edit](edit-environment.md) or [Unlink](unlink-environment.md) an Environment.
* Once the number of devices covered by the license has been allocated across all Environments. In this scenario, you will need to either [Edit](edit-environment.md) or [Unlink](unlink-environment.md) an Environment to free up device licenses before the **Add Environment** button becomes available again.
* During a trial. Trial customers cannot add or manage environments.
{% endhint %}
{% endstep %}

{% step %}
### Complete the 'Add Environment' screen

On the **Add Environment** screen, enter a unique name in the **Environment Name** field.

<figure><img src="../../../../../.gitbook/assets/image (1903).png" alt="‘Add Environment’ screen" width="471"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Complete the '**Full Admin Email'** field

In the **Full Admin Email** field, type the email address of a user in the Cloud Company you are inviting to share your license with who has been granted at least the [Full Admin](../../users/user-roles-reference.md) role.
{% endstep %}

{% step %}
### Select the environment type

From the **Environment Type** dropdown, select the environment type you are inviting.

<figure><img src="../../../../../.gitbook/assets/image (1912).png" alt="‘Environment Type’ dropdown" width="469"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Enter a description (optional)

In the **Description** field, enter an optional description.
{% endstep %}

{% step %}
### Enter the number of devices to allocate and click 'Send'

In the **Devices Allocated** field, enter the number of **Available** devices from this license key that you want to allocate to the Cloud Company you are inviting, then click **Send**.

{% hint style="info" %}
**Note**

You cannot allocate more than the number of **Available** devices from this license key in the **Devices Allocated** field.

If you have unused devices in other Environments, you can [Edit](edit-environment.md) that environment to reduce the device count and then reallocate those devices to the new Environment you are trying to add.&#x20;

Likewise, if you have unused Environments, you can [Unlink](unlink-environment.md) them to increase the number of Environments and return the devices from those environments to the pool, where you can reallocate them to the new Environment you are trying to add.
{% endhint %}

<figure><img src="../../../../../.gitbook/assets/image (1925).png" alt="‘Devices Allocated’ field" width="477"><figcaption></figcaption></figure>

The **Success – Invitation sent successfully** notification is displayed and the **Environments** tab refreshes to show the newly invited company with a **Status** of **Pending**.

<figure><img src="../../../../../.gitbook/assets/image (1939).png" alt="‘Success’ notification and the ‘Environments’ tab updating" width="563"><figcaption></figcaption></figure>

The user who was sent the invite will receive an email with the subject **You’ve Been Invited to Connect a Company**.

{% hint style="info" %}
**Note**

See [Example ‘You’ve Been Invited to Connect a Company’ Email](../technical-references/example-environments-emails/you-been-invited-connect-company.md) for an example.?
{% endhint %}
{% endstep %}
{% endstepper %}

Whilst the invite is in a **Pending** state, you have the option of clicking the ellipsis beside it (“**⋮**”) and selecting one of the following options:

* **Copy invitation link –** Click this to copy the invitation link, which you can then send to users through means other than email if they do not have a mailbox associated with their Entra ID (for example, an admin account).
* **Resend invitation –** Click this to resend the invitation if the user has not received or has misplaced the original invitation.
* **Delete invitation –** Click this if you want to delete the invitation.

You will also notice the _history_ icon (“![](<../../../../../.gitbook/assets/image (1940).png>)”) beside any child environments, which, when you hover over it, displays a history of actions for the invite such as when it was sent, accepted, etc.

***

&#x20;\[CH1]So if I’ve already sent it and then delete the invitation, does the user get an email saying it’s been deleted, or if they try to accept the invitation I already sent, will they just get an error?

&#x20;\[LB2][@Cliff](mailto:cliff@patchmypc.com) they won't get an email that the invite was deleted.

&#x20;

I think if they try to access it, it doesn't work anymore.













