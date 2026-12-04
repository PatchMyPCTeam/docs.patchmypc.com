---
description: >-
  Investigate Intune device and policy compliance in the Compliance V2 private
  preview.
---

# Compliance V2

{% hint style="info" %}
**Private preview**

This documentation is for a pre-release feature still under development and, therefore, incomplete. As a result, both functionality and documentation are subject to change.

Once this feature is released, it will be announced, and this banner will be removed.
{% endhint %}

Compliance V2 provides additional insight into Microsoft Intune compliance for Windows and macOS devices. It combines device, compliance policy, and individual setting data to help identify issues and investigate affected devices.

In the Patch My PC Cloud portal, go to **Advanced Insights** → **Intune**, then select **Compliance V2**.

{% hint style="info" %}
Most Compliance V2 information uses exported Microsoft Intune reporting data. Some policy and device views use live Intune data. Values can differ when each source is collected at different times.
{% endhint %}

<figure><img src="../../../../.gitbook/assets/image (2276).png" alt=""><figcaption></figcaption></figure>

### Dashboard

The dashboard includes:

* **Compliance Rate**
* **Policy Compliance**
* **Top Setting & Related Policy**
* **In Grace Period**
* **Compliance Trend**
* **Failing-policy Breadth**
* **Policy Leaderboard**

#### Compliance Rate

Shows the percentage of Intune-evaluated Windows and macOS devices reporting as compliant. ConfigMgr-managed devices are excluded because Intune does not evaluate their compliance.

#### Policy Compliance

Shows the number of compliance policies without devices currently reporting as noncompliant. Select the statistic to view policies and their reported device states.

A policy without noncompliant devices can still contain errors or conflicts.

#### Top Setting & Related Policy

Shows the compliance setting with the largest number of noncompliant devices and the policy that contains it. Select the statistic to open the policy and investigate the setting and affected devices.

#### In Grace Period

Shows the number of devices currently reporting an **In grace period** compliance state. Select the statistic to view affected devices and their **In Grace Period Until** information.

#### Compliance Trend

Shows historical device compliance counts for up to 30 days. The chart separates **Compliant**, **In grace period**, and **Non-compliant** devices.

Use the chart to identify changes over time. It is not a live device count.

Groups noncompliant and in-grace devices by operating system, join type, ownership, or management authority. Select a grouping, then select a chart segment to view matching devices.

<figure><img src="../../../../.gitbook/assets/image (2280).png" alt=""><figcaption></figcaption></figure>





#### Failing-policy Breadth

Groups affected devices by the number of compliance policies they are failing: **1, 2, 3–4 or 5+.** This helps distinguish isolated policy failures from broader compliance issues.

#### Compliance health distribution

**Policy health** groups policies by their proportion of compliant and noncompliant devices.

**Setting health** groups individual settings by whether they contain noncompliance, errors, both, or neither.

The dashboard also compares compliance state with the device's most recent Intune check-in. A device is **Stale** when its last check-in exceeds the effective tenant compliance-status validity period.

{% hint style="info" %}
**Stale** means the device exceeded its compliance reporting validity period. It does not, by itself, mean that the device is abandoned or no longer in use.
{% endhint %}

#### Policy Leaderboard

The **Policy Leaderboard** helps identify compliance policies that may require investigation. For each policy, the table can include:

* **Compliance %**
* **Device State Breakdown**
* **Failing Settings**
* **Top Failing Setting**
* **Stale Failing**
* **Single Blocker**

Select a policy to open its details.

<figure><img src="../../../../.gitbook/assets/image (2308).png" alt=""><figcaption></figcaption></figure>

### Compliance policy details

Selecting a compliance policy opens a detailed view with **Overview**, **Settings**, **Devices**, **Root Causes**, and **Assignments** tabs.

#### Overview

Summarizes the policy compliance rate, devices failing at least one setting, and devices failing exactly one setting. It also shows stale failing devices, the top failing setting, status breakdown, and active versus stale noncompliance.

<figure><img src="../../../../.gitbook/assets/image (2318).png" alt=""><figcaption></figcaption></figure>

#### Settings

Shows reported outcomes for individual policy requirements. Select a setting to see affected devices.

Where available, select **Show all states** to include recorded states beyond noncompliant results.

<figure><img src="../../../../.gitbook/assets/image (2324).png" alt=""><figcaption></figcaption></figure>

#### Devices

Shows devices with recorded results for the selected policy. Select **Show all** to include devices with other recorded policy results.

Select a device, then select **Compliance**, to investigate its overall compliance state.

<figure><img src="../../../../.gitbook/assets/image (2326).png" alt=""><figcaption></figcaption></figure>

#### Root Causes

Groups reported errors and settings that fail together. Use this view to identify repeated error codes and combinations of settings that may share a cause.

<figure><img src="../../../../.gitbook/assets/image (2328).png" alt=""><figcaption></figcaption></figure>

#### Assignments

Shows current Intune assignments, assignment filters, and configured actions for noncompliance.

<figure><img src="../../../../.gitbook/assets/image (2329).png" alt=""><figcaption></figcaption></figure>

### Device compliance details

From a device list or policy view, select a device, then select **Compliance**.

The device compliance view brings together the device's overall state, compliance summary, Entra ID state, failing setting results, and assigned compliance policies.

<figure><img src="../../../../.gitbook/assets/image (2331).png" alt=""><figcaption></figcaption></figure>

### Report and Live data

Some Compliance V2 views compare **Report** and **Live** information:

* **Report** uses cached Intune reporting data.
* **Live** retrieves current information from Intune.

The sources can be collected at different times. Their values may not match.

For example, a device's report **Last Contact**, live **Last Sync**, and individual policy-evaluation timestamps can differ because they come from different Intune data sources. Consider this when investigating a recent compliance change or an apparently stale device.
