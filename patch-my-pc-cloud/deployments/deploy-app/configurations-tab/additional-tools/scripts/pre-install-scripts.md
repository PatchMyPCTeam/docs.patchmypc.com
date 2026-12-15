# Using Pre-Install Scripts in a Patch My PC Cloud Deployment

_Applies to: Patch My PC Cloud_

A _Pre-Install Script_ is a script that runs before the installer.

## To add a Pre-Install script

{% stepper %}
{% step %}
### **Click 'Add' beside Pre-Install'**

Click **Add** beside the **Pre-Install** option.

<figure><img src="../../../../../../.gitbook/assets/image (3307).png" alt="Clicking “Add” beside the “Pre-Install” option" width="419"><figcaption></figcaption></figure>

The **Add Pre-Install Script** page is shown, highlighting that the default **Script Format** is **.ps1**, with built-in support for PSADT functions.

<figure><img src="../../../../../../.gitbook/assets/image (4248).png" alt="&#x27;Add Pre-Install Script&#x27; page highlighting that the default Script Format is .ps1, with built-in support for PSADT functions." width="563"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### **Click 'Import' to import an existing script**

To import an existing script, click **Import,** then browse to the location containing the script and select it.

<figure><img src="../../../../../../.gitbook/assets/image (4189).png" alt="Clicking &#x27;Import&#x27; to import an existing script" width="563"><figcaption></figcaption></figure>

The **Script Name** field is populated with the filename of the script selected, and the **Add Pre-Install Script** page is populated with the imported script.

<figure><img src="../../../../../../.gitbook/assets/image (4190).png" alt="The &#x27;Add Pre-Install Script&#x27; page is populated with the imported script." width="563"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### **Enter a unique name in the 'Script Name' field**

To manually add a script, enter a unique name in the **Script Name** field.

<figure><img src="../../../../../../.gitbook/assets/image (4191).png" alt="Entering a unique name for the script in the &#x27;Script Name&#x27; field" width="563"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### **Select the type of script from the dropdown**

Select the type of script from the **Script Format** dropdown.

<figure><img src="../../../../../../.gitbook/assets/image (4192).png" alt="Selecting the type of script from the &#x27;Script Format&#x27; dropdown." width="563"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Type your script

In the script editor, type your script.

<figure><img src="../../../../../../.gitbook/assets/image (4190).png" alt="Typing your script in the Script Editor" width="563"><figcaption></figcaption></figure>

{% hint style="info" %}
**Note**

We currently have a limit of 50,000 characters per script. Use the **Number of characters used** counter to keep track of the number of characters you’ve entered in the script editor.

If PSADT commands are detected in the Script Editor, the **Script Format** field is updated to show **.ps1 +** the PSADT logo.

<img src="../../../../../../.gitbook/assets/image (4368).png" alt="Script Format modified to show .ps1 and PSADT logo" data-size="original">
{% endhint %}

{% hint style="success" %}
**Tip**

Under the script editor, we include example syntax to help you understand the required syntax for referencing any additional files you've uploaded, which updates depending on the **Script Format** selected.
{% endhint %}
{% endstep %}

{% step %}
### Enter any arguments i**n the 'Arguments' field**

In the **Arguments** field, enter any arguments you want to provide to the script.

<figure><img src="../../../../../../.gitbook/assets/image (4196).png" alt="Entering any arguments you want to provide to the script by specifying them in the &#x27;Arguments&#x27; field" width="563"><figcaption></figcaption></figure>

{% hint style="success" %}
**Tip**

You can use variable names as arguments, provided they are enclosed by percentage signs (`%`). We provide common variables under this field, which you can add by clicking the plus (+) symbol or relevant variable name.
{% endhint %}

{% hint style="danger" %}
**Important**

Using script Arguments is currently unsupported when deploying an app to macOS.

Also, if you add any PSADT scripts to your deployments, you need to ensure .NET version 4.7.2 is installed on any devices to which this app will be deployed.
{% endhint %}
{% endstep %}

{% step %}
### **Check the 'Don’t attempt software update...' checkbox as required**

Check the **Don’t attempt software update if the pre-script returns an exit code other than 0 or 3010** checkbox if you don’t want the app to be installed if the pre-script returns an exit code other than **0** or **3010**.

If you do not check this checkbox, we will attempt to install the app regardless of the exit code returned by the pre-install script.

<figure><img src="../../../../../../.gitbook/assets/image (4197).png" alt="Checking the &#x27;Don’t attempt software update if the pre script returns an exit code other than 0 or 3010&#x27; checkbox" width="563"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### **Check the 'Run the pre-update...' checkbox as required**

Check the **Run the pre-update script before performing any auto-close or skip process checks** checkbox if you want to run the pre-install script before the conflicting process notification is displayed (if relevant).

If you do not check this checkbox, we will run the pre-install script after the conflicting process notification.

<figure><img src="../../../../../../.gitbook/assets/image (4198).png" alt="Checking the &#x27;Run the pre-update script before performing any auto-close or skip process checks&#x27; checkbox" width="563"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### **Click 'Save'**

Click **Save** to save your script.

<figure><img src="../../../../../../.gitbook/assets/image (4199).png" alt="Clicking &#x27;Save&#x27; to save your script." width="563"><figcaption></figcaption></figure>

The **Configurations** tab is re-displayed with the name of the configured script beside it.

<figure><img src="../../../../../../.gitbook/assets/image-(93).png" alt="“Configurations” tab re-displayed with the name of the configured script beside it" width="416"><figcaption></figcaption></figure>

{% hint style="success" %}
**Tip**

You can click **Edit** to edit a script or its settings. You can also click the red “`x`” beside a script to delete it.
{% endhint %}
{% endstep %}
{% endstepper %}

## Next Steps

If you do not want to configure any additional settings, click **Next** to move to the [Assignments](../../../assignments-tab/) tab.

Otherwise, navigate to the relevant tool to configure the required settings, which are explained in the relevant section.
