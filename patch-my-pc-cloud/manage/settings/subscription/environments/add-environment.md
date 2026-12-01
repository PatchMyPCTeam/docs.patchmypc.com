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

<figure><img src="../../../../../.gitbook/assets/image (1912).png" alt=""><figcaption></figcaption></figure>
{% endstep %}
{% endstepper %}















