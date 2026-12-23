# User Roles Reference for Patch My PC Cloud

_Applies to: Patch My PC Cloud_

User roles in the Patch My PC (PMPC) Cloud Portal control which administrative tasks a user can perform.

* [Available Roles](user-roles-reference.md#available-roles)
* [Permissions Reference](user-roles-reference.md#permissions-reference)

## Available Roles

Users can be assigned the following User Roles in the PMPC Cloud Portal:

<table><thead><tr><th width="183.22222900390625" valign="top">Role</th><th valign="top">Description</th></tr></thead><tbody><tr><td valign="top">Read-Only Admin</td><td valign="top">Can access all areas of the Cloud Portal, but cannot make any changes. This role is intended for audit purposes.</td></tr><tr><td valign="top">Read-Only Report Admin</td><td valign="top"><p>Only has <strong>Read-Only</strong> access to the <strong>Advanced/Patch Insights</strong> and <strong>Settings</strong> nodes.</p><p>They have Read-Only access to:</p><ul><li>All reports in the PMPC Cloud (both PMPC Client and Intune Reports).</li><li>The <strong>Company</strong> and <strong>Users</strong> sections of the <strong>Settings</strong> node.</li></ul><div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Note</strong></p><p>This role cannot create, edit or delete existing reports or clients.</p></div></td></tr><tr><td valign="top">Custom App Admin</td><td valign="top"><p>Can perform the following Custom App-related actions in PMPC Cloud:</p><ul><li>Create</li><li>Modify</li><li>Delete custom applications in Patch My PC Cloud.</li></ul><p>They cannot:</p><ul><li>Create or edit On-Premises Publisher and Intune connections.</li><li>Access the <strong>Settings</strong> node.</li><li>Manage Branding.</li><li>Manage User access requests.</li></ul></td></tr><tr><td valign="top">Intune App Admin</td><td valign="top"><p>Can perform the following actions in PMPC Cloud:</p><ul><li>Create, modify, and delete deployments.</li><li>Manage licensing, branding, notifications, and the Sync schedule.</li><li>Disconnect an Intune connection.</li></ul><p>This role only has <strong>Read-Only</strong> access to the <strong>Advanced/Patch Insights</strong> and <strong>Settings</strong> nodes.</p><p>They cannot:</p><ul><li>Create, edit, or delete On-Premise Publisher and Custom Apps.</li><li>Access the <strong>Settings</strong> node.</li><li>Manage User access requests.</li></ul></td></tr><tr><td valign="top">License Admin</td><td valign="top"><p>Can perform the following actions in PMPC Cloud:</p><ul><li>Manage Subscriptions, License Validation, and Environment-related tasks.</li></ul><div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Note</strong></p><p>This role is not enabled by default. It is enabled only after a Full Admin in the same Cloud Company successfully completes the License Validation process for a license used by that Cloud Company.</p></div></td></tr><tr><td valign="top">Full Admin</td><td valign="top">Can manage all aspects of PMPC Cloud, except for user management.</td></tr><tr><td valign="top">Full Admin with Access Management</td><td valign="top">Can manage all aspects of PMPC Cloud, including user management.</td></tr></tbody></table>

## Permissions Reference

Use the following tables to help you decide which role you should assign a user in Patch My PC Cloud either directly through the Cloud Portal or by making them a member of the relevant Entra ID Security Group assigned a role.

{% hint style="info" %}
**Note**

See the [Managed Service Provider Permissions Reference](user-roles-reference.md#managed-service-provider-permissions-reference) section for details of available permissions if your Cloud Company is using a Managed Service Provider (MSP) license.
{% endhint %}

| [Advanced Insights](user-roles-reference.md#advanced-insights) | [App Catalog](user-roles-reference.md#app-catalog) | [Discovery](user-roles-reference.md#discovery) | [Deployments](user-roles-reference.md#deployments) |
| -------------------------------------------------------------- | -------------------------------------------------- | ---------------------------------------------- | -------------------------------------------------- |
| [Domains](user-roles-reference.md#domains)                     | [Events](user-roles-reference.md#events)           | [Migration](user-roles-reference.md#migration) | [Settings](user-roles-reference.md#settings)       |

### Advanced Insights

<table><thead><tr><th>Read-Only Admin</th><th>Read-Only Report Admin</th><th>Custom App Admin</th><th>Intune App Admin</th><th width="116.888916015625">License Admin</th><th>Full Admin</th><th>Full Admin with Access Management</th></tr></thead><tbody><tr><td>Read</td><td>Read</td><td>No Access</td><td>Read</td><td>No Access</td><td>Read and Write</td><td>Read and Write</td></tr></tbody></table>

### App Catalog

<table><thead><tr><th width="134.66668701171875">Functionality</th><th width="96.88885498046875">Read-Only Admin</th><th width="135.777587890625">Read-Only Report Admin</th><th width="142.444580078125">Custom App Admin</th><th width="104.666748046875">Intune App Admin</th><th width="109.111083984375">License Admin</th><th width="100.22216796875">Full Admin</th><th width="129.1112060546875">Full Admin with Access Management</th></tr></thead><tbody><tr><td>Patch My PC Apps</td><td>Read</td><td>No Access</td><td>Read</td><td>Read</td><td>No Access</td><td>Read</td><td>Read</td></tr><tr><td>Custom Apps</td><td>Read</td><td>No Access</td><td>Read and Write</td><td>Read</td><td>No Access</td><td>Read and Write</td><td>Read and Write</td></tr><tr><td>Binary Free Apps</td><td>Read</td><td>No Access</td><td>Read</td><td>Read and Write</td><td>No Access</td><td>Read and Write</td><td>Read and Write</td></tr><tr><td>External</td><td>Read</td><td>No Access</td><td>No Access</td><td>Read and Write</td><td>No Access</td><td>Read and Write</td><td>Read and Write</td></tr></tbody></table>

### Deployments

<table><thead><tr><th>Read-Only Admin</th><th>Read-Only Report Admin</th><th>Custom App Admin</th><th>Intune App Admin</th><th width="116.888916015625">License Admin</th><th>Full Admin</th><th>Full Admin with Access Management</th></tr></thead><tbody><tr><td>Read</td><td>No Access</td><td>No Access</td><td>Read and Write</td><td>No Access</td><td>Read and Write</td><td>Read and Write</td></tr></tbody></table>

### Discovery

<table><thead><tr><th>Read-Only Admin</th><th>Read-Only Report Admin</th><th>Custom App Admin</th><th>Intune App Admin</th><th width="114.6666259765625">License Admin</th><th width="98">Full Admin</th><th>Full Admin with Access Management</th></tr></thead><tbody><tr><td>Read</td><td>No Access</td><td>No Access</td><td>Read and Write</td><td>No Access</td><td>Read and Write</td><td>Read and Write</td></tr></tbody></table>

### Domains

<table><thead><tr><th>Read-Only Admin</th><th>Read-Only Report Admin</th><th>Custom App Admin</th><th>Intune App Admin</th><th width="111.3333740234375">License Admin</th><th>Full Admin</th><th>Full Admin with Access Management</th></tr></thead><tbody><tr><td>No Access</td><td>No Access</td><td>No Access</td><td>No Access</td><td>No Access</td><td>No Access</td><td>Read and Write</td></tr></tbody></table>

### Events

<table><thead><tr><th>Read-Only Admin</th><th>Read-Only Report Admin</th><th>Custom App Admin</th><th>Intune App Admin</th><th width="116.888916015625">License Admin</th><th>Full Admin</th><th>Full Admin with Access Management</th></tr></thead><tbody><tr><td>Read</td><td>No Access</td><td>No Access</td><td>Read</td><td>No Access</td><td>Read</td><td>Read</td></tr></tbody></table>

### Migration

<table><thead><tr><th>Read-Only Admin</th><th>Read-Only Report Admin</th><th>Custom App Admin</th><th>Intune App Admin</th><th width="115.7777099609375">License Admin</th><th>Full Admin</th><th>Full Admin with Access Management</th></tr></thead><tbody><tr><td>Read</td><td>No Access</td><td>No Access</td><td>No Access</td><td>No Access</td><td>Read and Write</td><td>Read and Write</td></tr></tbody></table>

### Settings

<table><thead><tr><th width="134.6666259765625">Functionality</th><th>Read-Only Admin</th><th>Read-Only Report Admin</th><th>Custom App Admin</th><th>Intune App Admin</th><th width="116.888916015625">License Admin</th><th>Full Admin</th><th>Full Admin with Access Management</th></tr></thead><tbody><tr><td>Company</td><td>Read</td><td>Read</td><td>Read</td><td>Read</td><td>No Access</td><td>Read and Write</td><td>Read and Write</td></tr><tr><td>Users</td><td>Read</td><td>No Access</td><td>No Access</td><td>No Access</td><td>No Access</td><td>No Access</td><td>Read and Write</td></tr><tr><td>Environments &#x26; Licenses</td><td>Read</td><td>Read</td><td>Read</td><td>Read and Write</td><td>No Access</td><td>Read and Write</td><td>Read and Write</td></tr><tr><td>Connections</td><td>Read</td><td>Read</td><td>Read</td><td>Read and Write*</td><td>No Access</td><td>Read and Write*</td><td>Read and Write*</td></tr><tr><td>Branding</td><td>Read</td><td>No Access</td><td>No Access</td><td>Read and Write</td><td>No Access</td><td>Read and Write</td><td>Read and Write</td></tr><tr><td>Notifications</td><td>Read</td><td>No Access</td><td>No Access</td><td>Read and Write</td><td>No Access</td><td>Read and Write</td><td>Read and Write</td></tr><tr><td>Sync Schedule</td><td>Read</td><td>No Access</td><td>No Access</td><td>Read and Write</td><td>No Access</td><td>Read and Write</td><td>Read and Write</td></tr><tr><td>Naming Conventions</td><td>Read</td><td>No Access</td><td>No Access</td><td>Read and Write</td><td>No Access</td><td>Read and Write</td><td>Read and Write</td></tr><tr><td>Templates</td><td>Read</td><td>No Access</td><td>No Access</td><td>Read and Write</td><td>No Access</td><td>Read and Write</td><td>Read and Write</td></tr><tr><td>Subscription</td><td>Read</td><td>Read</td><td>Read</td><td>Read and Write</td><td>Read and Write</td><td>Read and Write</td><td>Read and Write</td></tr></tbody></table>

{% hint style="danger" %}
**Important**

**\*** Disconnecting Intune or Publisher from your PMPC Cloud Company can have a severe impact. Please ensure you read [Disconnect a Connection in Patch My PC Cloud](../connections/disconnect-connection.md) before removing a connection from your Cloud Company.
{% endhint %}

## Managed Service Provider Permissions Reference

If your Cloud Company is using a Managed Service Provider (MSP) license, use the following tables to help you decide which role you should assign a user in Patch My PC Cloud, either directly through the Cloud Portal or by making them a member of the relevant Entra ID Security Group assigned a role.

{% hint style="info" %}
**Note**

See the [Permissions Reference](user-roles-reference.md#permissions-reference) section for details of available permissions if your Cloud Company is using a non-MSP license.
{% endhint %}

| [App Sets](user-roles-reference.md#app-sets) | [MSP Customers](user-roles-reference.md#msp-customers) | [Subscription (MSP Parent)](user-roles-reference.md#subscription-msp-parent) | [Subscription (MSP Child)](user-roles-reference.md#subscription-msp-child) |
| -------------------------------------------- | ------------------------------------------------------ | ---------------------------------------------------------------------------- | -------------------------------------------------------------------------- |

### App Sets

<table><thead><tr><th width="93.5555419921875">Read-Only Admin</th><th width="118">Read-Only Report Admin</th><th width="98">Custom App Admin</th><th width="98">Intune App Admin</th><th width="108">License Admin</th><th width="98">Full Admin</th><th width="141.1112060546875">Full Admin with Access Management</th></tr></thead><tbody><tr><td>Read</td><td>No Access</td><td>No Access</td><td>Read and Write</td><td>No Access</td><td>Read and Write</td><td>Read and Write</td></tr></tbody></table>

### MSP Customers

<table><thead><tr><th width="93.5555419921875">Read-Only Admin</th><th width="118">Read-Only Report Admin</th><th width="98">Custom App Admin</th><th width="98">Intune App Admin</th><th width="108">License Admin</th><th width="98">Full Admin</th><th width="141.1112060546875">Full Admin with Access Management</th></tr></thead><tbody><tr><td>Read</td><td>No Access</td><td>Read</td><td>Read</td><td>No Access</td><td>Read and Write</td><td>Read and Write</td></tr></tbody></table>

### Subscription (MSP Parent)

<table><thead><tr><th width="93.5555419921875">Read-Only Admin</th><th width="118">Read-Only Report Admin</th><th width="98">Custom App Admin</th><th width="98">Intune App Admin</th><th width="108">License Admin</th><th width="109.111083984375">Full Admin</th><th width="141.1112060546875">Full Admin with Access Management</th></tr></thead><tbody><tr><td>Read</td><td>No Access</td><td>Read</td><td>Read and Write</td><td>No Access</td><td>Read and Write</td><td>Read and Write</td></tr></tbody></table>

### Subscription (MSP Child)

<table><thead><tr><th width="93.5555419921875">Read-Only Admin</th><th width="118">Read-Only Report Admin</th><th width="98">Custom App Admin</th><th width="98">Intune App Admin</th><th width="108">License Admin</th><th width="109.111083984375">Full Admin</th><th width="141.1112060546875">Full Admin with Access Management</th></tr></thead><tbody><tr><td>No Access</td><td>No Access</td><td>No Access</td><td>No Access</td><td>No Access</td><td>No Access</td><td>No Access</td></tr></tbody></table>

