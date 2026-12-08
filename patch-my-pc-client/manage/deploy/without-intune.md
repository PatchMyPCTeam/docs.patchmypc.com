# Deploy the Patch My PC Client without Microsoft Intune

_Applies to: Patch My PC Client_

The Patch My PC (PMPC) Client can be deployed without Microsoft Intune.

{% hint style="info" %}
**Note**

The Client can also be deployed with [Microsoft Intune.](with-intune.md)
{% endhint %}

## To deploy the Client without Intune

{% stepper %}
{% step %}
### Download the Client Installer

Download [PatchMyPC.Client.Tools.Bootstrap.exe](https://api.patchmypc.com/downloads/exe/PatchMyPC.Client.Bootstrapper.exe).
{% endstep %}

{% step %}
### Sign in as a local Administrator

Sign in to the relevant computer on which you want to install the Client using an account with local **Administrator** rights.
{% endstep %}

{% step %}
### Run the Client Installer.

Run **PatchMyPC.Client.Tools.Bootstrap.exe**
{% endstep %}

{% step %}
### Click 'Next'.

On the **Welcome** page of the PMPC Client Installer, click **Next**.

<figure><img src="../../../.gitbook/assets/image (2338).png" alt="‘Welcome’ page of the PMPC Client Installer" width="563"><figcaption></figcaption></figure>

{% hint style="info" %}
**Note**

If the Client is already installed on this computer, you will see the **PMPC Client Already Installed** dialog, prompting whether to uninstall it.

![Clicking ‘Yes’ to uninstall the existing Client, if detected](<../../../.gitbook/assets/image (2339).png>)



Click **Yes** to uninstall the current Client so the latest version can be installed.
{% endhint %}
{% endstep %}

{% step %}
### Select the relevant 'Location'

On the **Configuration** page, select the relevant **Location** from the dropdown for where the PMPC Client will be downloaded from.

<figure><img src="../../../.gitbook/assets/image (2345).png" alt=""><figcaption></figcaption></figure>
{% endstep %}
{% endstepper %}





{% hint style="danger" %}
Under development
{% endhint %}



