---
description: >-
  Create more than one configuration of the same app in Patch My PC Publisher so
  that different groups of devices get different install settings, transforms,
  names, and assignments.
hidden: true
noIndex: true
noRobotsIndex: true
---

# Deploy multiple configurations of an app

**Applies to:** Patch My PC Publisher (Publisher) version TBD and later

A configuration is a named set of customizations for one app in Publisher. With multiple configurations, you can publish the same app more than once, each with its own settings. For example, you can deploy one app to two departments, each with its own license file and assignments.

Multiple configurations are supported for Windows Server Update Services (WSUS) updates, Microsoft Configuration Manager (ConfigMgr/SCCM) apps, and Microsoft Intune (Intune) apps and updates.

Every app starts with its **Base Configuration**, which holds the customizations you set on the app itself. Each configuration you add can then be changed on its own without affecting the others.

## When to use multiple configurations

Use multiple configurations when different groups of devices need the same app with different deployment settings. For example:

* **A different license key for each department.** Each department installs the app with its own transform (MST) file that contains its license key.
* **Different install options for each device group.** For example, one group gets a desktop shortcut and the other doesn't.
* **Different scripts.** One group runs an extra pre-install or post-install script that the other group doesn't need.
* **Different names or assignments.** Each configuration publishes with its own name and its own Intune or ConfigMgr assignments.

If every device needs the same settings, the Base Configuration is all you need.

## Settings that behave differently

Most customizations are set separately for each configuration. The settings below are exceptions. A shared setting has one value for the Base Configuration and every additional configuration of the app.

| Setting                                                                   | What to know                                                                                                                             |
| ------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Detection rules and requirements                                          | Shared by all configurations of the app.                                                                                                 |
| Applicable architectures (operating system and architecture requirements) | Shared by all configurations of the app. Set it on the Base Configuration.                                                               |
| WSUS metadata-only/full-content publishing                                | Shared by all configurations of the app. Set it on the Base Configuration.                                                               |
| Accepting the recommended and required scripts provided in the catalog    | Shared by all configurations of the app.                                                                                                 |
| Installer, version, and language                                          | Shared by all configurations of the app. They always come from the catalog.                                                              |
| Exclude from auto-enrollment                                              | Only the Base Configuration can be auto-enrolled, so this setting applies only to it. Additional configurations are never auto-enrolled. |
| Vendor and All Vendors customizations                                     | Apply to every configuration of the app, not only the Base Configuration.                                                                |

When you edit an additional configuration, Publisher shows a note that metadata-only publishing applies to all configurations of the app. To change it, select **Base Configuration**.

![General tab for Camtasia - Finance, with a note that metadata only is set on Base Configuration](https://3773699522-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MX7dvS0r_4fc0AikgJS%2Fuploads%2F5MFu1ExRp2lLOPLKgsVV%2Fmulti-config-general-tab-12027.png?alt=media)

## Find your configurations

Tree view and grid view show the same configurations in different ways.

### Tree view

When an app has at least one additional configuration, expand the app to see its configurations:

* **Base Configuration** is always listed first. It holds the customizations you set on the app itself.
* Each additional configuration is listed below it by name.

Each configuration has its own checkbox, so you choose which ones Publisher publishes. If only some configurations are selected, the app's checkbox shows a partial selection.

![Camtasia expanded in tree view, showing its Base Configuration and Camtasia - Finance](https://3773699522-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MX7dvS0r_4fc0AikgJS%2Fuploads%2Fs0Q7zZUP8qAEghISsyqi%2Fmulti-config-tree-12027.png?alt=media)

### Grid view

An app with additional configurations shows a **Show configurations** button (the options icon) on its card. Select it to see the app's configurations.

![Camtasia app cards in grid view, with the Show configurations button on the MSI card](https://3773699522-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MX7dvS0r_4fc0AikgJS%2Fuploads%2F76mF2lYn9XVEFLzjinSq%2Fmulti-config-grid-12027.png?alt=media)

## Right-click options

What you see when you right-click depends on the row.

**App row.** Before an app has any additional configurations, you get the usual right-click options plus **New Configuration...**. After you add a configuration, the app row keeps the options that apply to the whole app, such as **Show Package Info** and **Switch to Metadata Only**, plus **Manage Configuration...** and **New Configuration...**.

![Right-click menu on the Camtasia app row, with Manage Configuration and New Configuration](https://3773699522-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MX7dvS0r_4fc0AikgJS%2Fuploads%2F3DS5h2McyBHuOfB2ecm9%2Fmulti-config-product-menu-12027.png?alt=media)

**Configuration rows.** Right-click **Base Configuration** or an additional configuration to change that configuration only. Options such as **Manage Logging**, **Modify Command Line**, **Manage MST File**, **Pause Product**, **Publish Now**, and **Republish Product** open or apply to the configuration you right-clicked.

When you choose an option that opens the wizard, Publisher opens it on the matching tab with that configuration already selected.

![Right-click menu on the Camtasia - Finance configuration row](https://3773699522-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MX7dvS0r_4fc0AikgJS%2Fuploads%2FQsqvHWE7vqPfzMtsxDrE%2Fmulti-config-configuration-menu-12027.png?alt=media)

Every configuration row also offers **Duplicate as New Configuration...**. Additional configurations also offer **Delete Configuration**. You can't delete the Base Configuration.

![Right-click menu on the Base Configuration row, without Delete Configuration](https://3773699522-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MX7dvS0r_4fc0AikgJS%2Fuploads%2FkKSFMowgad3oYJwUrkwr%2Fmulti-config-base-menu-12027.png?alt=media)

## Create a configuration

There are two ways to start a new configuration:

* **New Configuration...** starts with the default settings Publisher applies to the app, such as vendor-level customizations. It doesn't copy the customizations you set on the app itself.
* **Duplicate as New Configuration...** starts with a copy of the configuration you right-clicked. Use it when the new configuration only needs a few changes.

### Add a configuration

1. Find the app in tree view.
2. Right-click the app or one of its configurations, then select **New Configuration...**.
3.  Enter a name for the configuration, then select **OK**. This name is also used as the published name.

    ![New Configuration prompt with Camtasia - Marketing entered](https://3773699522-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MX7dvS0r_4fc0AikgJS%2Fuploads%2F7KJPO44GAJWOwBM5t0op%2Fmulti-config-new-configuration-12027.png?alt=media)
4. The Configuration Wizard opens on **General** with the new configuration selected. Use the tabs on the left to change its settings.
5. Select **OK** to accept the configuration.
6. Select **Apply** in the main Publisher window to save your changes.

### Duplicate a configuration

1. Right-click the configuration you want to copy. You can also copy **Base Configuration**.
2. Select **Duplicate as New Configuration...**.
3. Enter a name for the new configuration, then select **OK**.
4. Right-click the new configuration and choose the options you want to change.
5. Select **Apply** in the main Publisher window.

### Configuration names

* Each configuration name must be unique for the app.
* Names can be up to 64 characters.
* If you don't set a published name for the configuration, Publisher uses the configuration name.

The configuration name identifies the configuration in Publisher. To control the name that appears in WSUS, ConfigMgr, or Intune, set the naming convention for the configuration.

## Edit a configuration

1. Right-click the configuration in tree view.
2. Select the option you want to change, for example **Manage Logging**. The Configuration Wizard opens on that tab with the configuration selected.
3. Change the settings. To edit another configuration without closing the wizard, choose it from the list at the top.
4. Select **OK**.
5. Select **Apply** in the main Publisher window.

![Configuration Wizard opened on the Manage Logging tab with Camtasia - Finance selected](https://3773699522-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MX7dvS0r_4fc0AikgJS%2Fuploads%2Fuc084pZe3nyI4eZLfYWW%2Fmulti-config-wizard-from-row-12027.png?alt=media)

The tabs you see depend on which publishing targets you've enabled. For details about each setting, see the [list of customizations](https://docs.patchmypc.com/patch-my-pc-publisher/customizations/list-customizations).

### See all configurations

To see every configuration of an app in one place, right-click the app and select **Manage Configuration...**. The wizard opens on the **Configurations** tab. Select a configuration to edit it with the tabs on the left, or use **Add Configuration**, **Duplicate Configuration**, and **Delete Configuration**.

![Configurations tab listing the Base Configuration and Camtasia - Finance](https://3773699522-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MX7dvS0r_4fc0AikgJS%2Fuploads%2Fus9PSp99nYO6E7rTZpEz%2Fmulti-config-configurations-tab-12027.png?alt=media)

A configuration you add in the wizard shows the status **Staged (not yet saved)** until you select **OK**. To discard it, select it, then select **Remove Draft**. **Cancel** discards all new drafts from the current wizard.

## Delete a configuration

Deleting a configuration can't be undone. You can't delete the Base Configuration.

1. Right-click the configuration, then select **Delete Configuration**.
2. Review the published WSUS updates, ConfigMgr applications, and Intune apps that Publisher tracks for this configuration.
3. Select the items you also want to delete, then confirm.

If nothing has been published for the configuration yet, Publisher removes only the configuration.

## Example: Camtasia with a different license for each department

TechSmith Camtasia uses an MST transform file to apply a multi-user license key and deployment settings to its MSI installer. You create the MST file with the TechSmith Deployment Tool. For details, see [Deploying TechSmith Products](https://support.techsmith.com/hc/en-us/articles/43771074923021-Deploying-TechSmith-Products).

In this example, Finance and Marketing each have their own Camtasia license key.

1. Use the TechSmith Deployment Tool to create two MST files, one with each department's license key.
2. Right-click the Camtasia MSI app in tree view, then select **New Configuration...**.
3. Name the configuration **Camtasia - Finance**, then select **OK**.
4. In the wizard, add the Finance MST file, then set the assignments for the Finance devices.
5. Select **OK**, then select **Apply** in the main Publisher window.
6. Right-click **Camtasia - Finance**, then select **Duplicate as New Configuration...**.
7. Name the new configuration **Camtasia - Marketing**, then select **OK**.
8. Right-click **Camtasia - Marketing**, then select **Manage MST File**. Replace the MST file with the Marketing MST file.
9. Change the assignments to the Marketing devices.
10. Select **OK**, then select **Apply** in the main Publisher window.

Ensure both configurations are selected for publishing, then select **Apply** if you changed either checkbox. Publisher can now publish Camtasia twice, once with each department's license.

{% hint style="warning" %}
All configurations of an app use the same detection rules. When WSUS, Configuration Manager, or Intune checks a device, it can tell that the app is installed, but not which configuration was installed. Assign each configuration to a different group of devices. Don't install two configurations of the same app on one device unless you've tested that the app supports it.
{% endhint %}

## Related articles

* [Overview of customizations](https://docs.patchmypc.com/patch-my-pc-publisher/customizations/overview)
* [List of customizations](https://docs.patchmypc.com/patch-my-pc-publisher/customizations/list-customizations)
