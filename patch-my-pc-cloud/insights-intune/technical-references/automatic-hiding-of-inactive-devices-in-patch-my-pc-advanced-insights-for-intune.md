# Automatic hiding of Inactive Devices in Patch My PC Advanced Insights for Intune

_Applies to: Advanced Insights for Intune_

Patch My PC (PMPC) Cloud automatically hides _inactive devices_ from Advanced Insights for Intune device lists and reports. A device is considered inactive when it has not checked in with PMPC Cloud Services for more than 30 days.

## How automatic cleanup works

The **Device Sweep** background task automatically cleans up by periodically identifying inactive devices and hiding them from the Cloud Portal and reports. This also includes hiding any associated device information from the corresponding views.

{% hint style="danger" %}
**Important**

The **Device Sweep** task does not delete devices or their data. It merely hides them.
{% endhint %}

{% hint style="info" %}
**Note**

Because **Device Sweep** runs automatically in the background, it has no user interface.
{% endhint %}

## What happens when a device checks in again?

When a hidden device checks in with PMPC Cloud services again, it (and its associated device information) immediately becomes active, and it reappears in the Cloud Portal and reports.

## Why might device counts change?

As inactive devices are hidden, the number of devices shown in the Cloud Portal and reports will decrease.&#x20;

When a hidden device checks in again, it will return to those views and be included in the displayed device counts.

## Manual device deletion

Previously, you may have manually deleted devices that had not checked in to keep them out of reports. Device Sweep removes the need to do this as it automatically hides inactive devices.

You can still manually review and delete devices when needed, as this remains a separate action and is not performed by Device Sweep.
