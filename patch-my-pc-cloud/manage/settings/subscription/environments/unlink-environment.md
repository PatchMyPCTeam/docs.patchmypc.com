# Unlink an Environment in Patch My PC Cloud

_Applies to: Patch My PC Cloud_

{% hint style="danger" %}
**Private Preview**

This feature is currently available only through an invitation-only Private Preview, as both the feature and the documentation are under development, incomplete, and subject to change.

Please do not share links to these docs with others outside of the Private Preview.

Once this feature is released, it will be announced, and this banner will be removed.
{% endhint %}

As detailed in the [Overview of Environments](overview.md), multiple Patch My PC (PMPC) Cloud Companies can share the same Cloud license without changing which Cloud Company is responsible for managing the license.

After [adding an Environment](add-environment.md), you may want to unlink a Cloud Company to prevent it from being associated with your license.

{% hint style="danger" %}
**Important**

Unlinking a Cloud Company as an Environment does not delete the Cloud Company, its deployments, or its configuration. It simply removes the association between that Cloud Company and the license.

Once unlinked, that Cloud Company will no longer have access to licensed functionality unless another license is associated with it.
{% endhint %}

## To unlink an Environment

{% stepper %}
{% step %}
### Sign in to the relevant Cloud Company

Sign in to the relevant Cloud Company that added the additional Cloud Company.
{% endstep %}

{% step %}
### Navigate to the 'Environments' tab

Navigate to **Settings | Subscription** and click the **Environments** tab.
{% endstep %}

{% step %}
### **Unlink the relevant environment**

On the **Environments** tab, click the ellipsis (“**⋮**”) beside the relevant environment and select **Unlink environment**.

<figure><img src="../../../../../.gitbook/assets/image (2054).png" alt="Clicking ‘Unlink environment’" width="563"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Complete the 'Reason' field and click 'Unlink'

On the **Unlink Environment** screen, complete the **Reason** field with the reason for unlinking, then click **Unlink**.

<figure><img src="../../../../../.gitbook/assets/image (2062).png" alt="Completing the ‘Reason’ field and clicking ‘Unlink’" width="523"><figcaption></figcaption></figure>
{% endstep %}
{% endstepper %}

The **Success - Environment unlinked successfully** notification is shown.

<figure><img src="../../../../../.gitbook/assets/image (2063).png" alt=""><figcaption></figcaption></figure>









