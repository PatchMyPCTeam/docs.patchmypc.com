# Manage your License Key in Patch My PC Cloud

_Applies to: Patch My PC Cloud_

{% hint style="danger" %}
**Private Preview**

This feature is currently available only through an invitation-only Private Preview, as both the feature and the documentation are under development, incomplete, and subject to change.

Please do not share links to these docs with others outside of the Private Preview.

Once this feature is released, it will be announced, and this banner will be removed.
{% endhint %}

You can perform the following management-related tasks for your Patch My PC (PMPC) Cloud License Key:

* [View your License Key](license-key.md#to-view-your-license-key)
* [Copy your License Key](license-key.md#to-copy-your-license-key)
* [Activate a new License](license-key.md#to-activate-a-new-license)
* [Use a Different License Key](license-key.md#to-use-a-different-license-key)

{% hint style="info" %}
**Note**

To perform any of the actions in this article, you need to be signed in to the Cloud Company with one of the following user roles:

* License Admin
* Full Admin
* Full Admin with access management”
{% endhint %}

## To perform any of these tasks

{% stepper %}
{% step %}
### Sign in

Sign in to the Cloud Portal.
{% endstep %}

{% step %}
### **Navigate to 'Subscription Plans'**

Navigate to **Settings | Subscription | Subscription Plans**

{% hint style="info" %}
**Note**

If you do not see the **Subscription Plans** and **Environments** tabs, you are not part of the Private Preview for these and should use [this version](../../license/license-key.md) of this article instead.
{% endhint %}

<figure><img src="../../../../../../.gitbook/assets/image (2211).png" alt="Navigating to &#x27;Settings | Subscription | Subscription Plans&#x27;" width="563"><figcaption></figcaption></figure>
{% endstep %}
{% endstepper %}

## To view your License Key

{% stepper %}
{% step %}
### Click the _eye_ icon

<figure><img src="../../../../../../.gitbook/assets/image (2212).png" alt="Clicking the eye icon" width="224"><figcaption></figcaption></figure>
{% endstep %}
{% endstepper %}

Your full license key is shown:

<figure><img src="../../../../../../.gitbook/assets/image (2162).png" alt="Full license key shown" width="220"><figcaption></figcaption></figure>

## To copy your License Key

Click your license key.

<figure><img src="../../../../../../.gitbook/assets/image (2169).png" alt=""><figcaption></figcaption></figure>

The **Success - License Key copied** notification is shown.

<figure><img src="../../../../../../.gitbook/assets/image (2170).png" alt="&#x27;Success - License Key copied&#x27; notification" width="563"><figcaption></figcaption></figure>

{% hint style="info" %}
**Note**

Only user accounts granted the following roles can copy license keys:

* License Admin (only once License Validation has been completed successfully)
* Full Admin With Access Management
* Full Admin
* Intune App Admin

See [User Roles](../../../users/user-roles-reference.md) for more information.
{% endhint %}

## To activate a new License

{% stepper %}
{% step %}
### Click the '+' icon

Click the '**+**' icon beside the **License Key** field.

<figure><img src="../../../../../../.gitbook/assets/image (2234).png" alt="Click the &#x27;+&#x27; icon beside the License Key field" width="232"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### **Paste the license key and click 'Activate Now'**

Paste/type the license key into the **Enter License Key** field, then click **Activate Now**.

<figure><img src="../../../../../../.gitbook/assets/image (2251).png" alt="Entering the license key in the &#x27;Enter License Key&#x27; field and clicking &#x27;Activate Now&#x27;." width="510"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### **Click 'Close'**

Click **Close** on the **You have successfully activated your license** screen.

<figure><img src="../../../../../../.gitbook/assets/image (2261).png" alt="Clicking &#x27;Close&#x27; on the &#x27;You have successfully activated your license&#x27; screen" width="317"><figcaption></figcaption></figure>
{% endstep %}
{% endstepper %}

The **License Key** field updates to show the newly activated license.

<figure><img src="../../../../../../.gitbook/assets/image (2268).png" alt="&#x27;License Key&#x27; field updates" width="232"><figcaption></figcaption></figure>

## To use a different License Key

{% stepper %}
{% step %}
### **Click the pencil icon**

Click the pencil icon beside the **License Key** field.

<figure><img src="../../../../../../.gitbook/assets/image (4224).png" alt="Clicking the pencil icon" width="213"><figcaption></figcaption></figure>


{% endstep %}

{% step %}
### Review the 'Edit License' screen

The **Edit License** screen is shown, prompting you to enter the new license key in the **Enter License Key** field.

{% hint style="danger" %}
**Important**

There are two different versions of this screen, depending on whether your Cloud Company is an Environment of another Cloud Company. See [About the Versions of the 'Edit License' screen](license-key.md#about-the-versions-of-the-edit-license-screen) for more details as you need to understand the implications before proceeding.
{% endhint %}
{% endstep %}

{% step %}
### Enter the License Key and click 'Change License'

Enter the new license key in the **Enter License Key** field, then click **Change License**.

<figure><img src="../../../../../../.gitbook/assets/image (2270).png" alt="Entering the new license key in the &#x27;Enter License Key&#x27; field, then clicking &#x27;Change License&#x27;." width="563"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Complete License Validation

To be able to use the new license key you will need to submit a [License Validation](../license-validation/validate-ownership.md#to-submit-a-license-validation-request) request.
{% endstep %}
{% endstepper %}

## About the Versions of the 'Edit License' screen

Whenever you either [activate a new License](license-key.md#to-activate-a-new-license) or [use a different License Key](license-key.md#to-use-a-different-license-key), the version of the **Edit License** screen you see depends on whether or not the Cloud Company whose license you are changing is an [Environment](../../environments/overview.md) of another Cloud Company.

* If the Cloud Company is not an Environment of another Cloud Company, you will see the version of the **Edit License** screen below.

<figure><img src="../../../../../../.gitbook/assets/image (2208).png" alt="Edit License screen for a Cloud Company that is not part of an Environment" width="563"><figcaption></figcaption></figure>

* If the Cloud Company is [an Environment](../../environments/overview.md) of another Cloud Company, you will see the version of the **Edit License** screen below, which states this under the **Change License** heading.

<figure><img src="../../../../../../.gitbook/assets/image (2269).png" alt="Edit License screen for a Cloud Company that is part of an Environment" width="563"><figcaption></figcaption></figure>
