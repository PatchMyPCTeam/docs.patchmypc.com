---
hidden: true
noIndex: true
---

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
### Download the Client Bootstrapper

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

On the **Welcome** page of the **PMPC Client Installer**, click **Next**.

<figure><img src="../../../../.gitbook/assets/image (2338).png" alt="‘Welcome’ page of the PMPC Client Installer" width="563"><figcaption></figcaption></figure>

{% hint style="info" %}
**Note**

If the Client is already installed on this computer, you will see the **PMPC Client Already Installed** dialog, prompting whether to uninstall it.

![Clicking ‘Yes’ to uninstall the existing Client, if detected](<../../../../.gitbook/assets/image (2339).png>)



Click **Yes** to uninstall the current Client so the latest version can be installed.
{% endhint %}
{% endstep %}

{% step %}
### Select the relevant 'Location'

On the **Configuration** page, select the relevant **Location** from the dropdown for where the PMPC Client will be downloaded from.

<figure><img src="../../../../.gitbook/assets/image (2345).png" alt="Selecting the relevant location" width="563"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Select the Release Channel

From the **Release Channel** dropdown, select the channel this computer should use to receive updates to the Client. We release new versions of the Client to the **Preview** channel first.
{% endstep %}

{% step %}
### Enter the unique 'Company ID' and click 'Next'

In the **Company ID** field, enter the unique Company ID of the Cloud Company you want to enroll this Client in and click **Next**.

{% hint style="info" %}
**Note**

See [Manage Company Settings](../../../manage/settings/company-settings/) for more information.
{% endhint %}

<figure><img src="../../../../.gitbook/assets/image (2373).png" alt="Entering the ‘Company ID’ and clicking ‘Next’." width="563"><figcaption></figcaption></figure>

When you click **Next**, the:

* Existing Client (if installed) will be removed.
* Client installer is downloaded and invoked.
* Latest version of the Client is installed.
{% endstep %}

{% step %}
### Click 'Next'

Click **Next** once the installation is complete.

<figure><img src="../../../../.gitbook/assets/image (2374).png" alt="Clicking ‘Next’ once the installation is complete." width="563"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Decide whether to uncheck the 'Launch Interactive Enrollment' option

On the **Complete** page, leave the **Launch Interactive Enrollment** option checked if you want to interactively enroll the Client now.

{% hint style="info" %}
**Note**

If you leave the **Launch Interactive Enrollment** option checked, when you click **Close**, a browser page opens where you can enter credentials to complete the Client enrollment process. Only users with the Full Admin role can successfully complete interactive enrollment.

If you cannot enroll the Client at this time, uncheck the **Launch Interactive Enrollment** option, and you will need to [manually enroll the Client interactively](without-intune.md#manual-client-enrollment).
{% endhint %}

{% hint style="danger" %}
**Important**

The newly installed Client will not function until it has been successfully enrolled.
{% endhint %}

<figure><img src="../../../../.gitbook/assets/image (2375).png" alt="‘Installation Complete’ screen" width="563"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Click 'Close'
{% endstep %}
{% endstepper %}

## Manual Client Enrollment

A Patch My PC Client can be interactively enrolled manually if required.

{% hint style="info" %}
**Note**

This process can also be used to re-enroll a non-Intune-enrolled device that has lost its trust with the PMPC Cloud services.
{% endhint %}

### To interactively enroll a Client manually

1. Sign in to the relevant computer using an account with local **Administrator** rights.
2. Run `%ProgramFiles%\PatchMyPC\Client\Enroll.exe`
3. In the browser window that opens, sign in with the credentials of a user with the Full Admin role in the PMPC Cloud Company the Client is being enrolled with.\
   \
   If successful, a message stating authentication is complete is displayed.\
   \
   The Client will automatically detect the change in enrollment state on its next check.

{% hint style="info" %}
**Note**&#x20;

The Client does an enrollment check on startup. If this fails, the Client will use an exponential retry delay (to avoid frequent retries/spamming the Client), where the next cycle could be delayed for up to 12 hours. Restarting the **Patch My PC Client** service resets this interval and forces the Client to perform an enrollment check.
{% endhint %}
