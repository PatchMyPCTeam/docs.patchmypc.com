# 'Code editor couldn't  be loaded' error in the Patch My PC Cloud Script Editor

_Applies to: Patch My PC Cloud_

### SYMPTOMS

Why trying to use a feature that uses the Patch My PC (PMPC) Cloud Script Editor, I see the **'Code editor couldn't be loaded'** message.

<figure><img src="../../../.gitbook/assets/image (2440).png" alt=""><figcaption></figcaption></figure>









\*\*\*

### CAUSE

The most probable cause of this is either someone has deleted the [Patch My PC Cloud Enterprise App](https://docs.patchmypc.com/patch-my-pc-cloud/troubleshooting/what-happens-if-the-patch-my-pc-cloud-enterprise-app-is-deleted) or a Global Admin has revoked the [Permissions required for Intune Apps](https://docs.patchmypc.com/patch-my-pc-cloud/intune-apps-public-preview/reference/permissions-required-for-intune-apps) from within the Intune admin center.

### RESOLUTION

To resolve this issue, follow the [Reconnecting an Intune tenant](https://docs.patchmypc.com/patch-my-pc-cloud/administration/managing-your-environments/managing-intune-tenants#reconnecting-an-intune-tenant) process, which will prompt you to reconfirm you want to grant the [Permissions required for Intune Apps](https://docs.patchmypc.com/patch-my-pc-cloud/intune-apps-public-preview/reference/permissions-required-for-intune-apps).
