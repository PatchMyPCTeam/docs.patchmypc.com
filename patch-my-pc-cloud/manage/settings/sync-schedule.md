# Manage the Sync Schedule in Patch My PC Cloud

_Applies to: Patch My PC Cloud_

By default, every day our sync job runs at 2 AM Coordinated Universal Time (UTC) to check if your deployments within Patch My PC (PMPC) Cloud are up-to-date.

The _Sync Schedule_ allows you to set a different time and frequency for the sync job to run.

## To set a different time or frequency

{% stepper %}
{% step %}
### Sign in to the Cloud Portal


{% endstep %}

{% step %}
### **Navigate to 'Settings | Sync Schedule'.**


{% endstep %}

{% step %}
### **Make the required changes, then click 'Save'.**

On the **Sync Schedule** page, make the required changes, then click **Save**.

<figure><img src="../../../.gitbook/assets/image (2377).png" alt="Making the required changes, then clicking &#x27;Save&#x27;." width="563"><figcaption></figcaption></figure>

The **Success – Sync schedule updated** notification is displayed.

<figure><img src="../../../.gitbook/assets/image (2392).png" alt="&#x27;Success – Sync schedule updated&#x27; notification" width="563"><figcaption></figcaption></figure>
{% endstep %}
{% endstepper %}

## Other Frequencies

You can also choose to run the Sync Schedule:

* [Weekly](sync-schedule.md#to-run-the-sync-schedule-on-a-weekly-basis)
* [Monthly](sync-schedule.md#to-run-the-sync-schedule-on-a-monthly-basis)

{% hint style="danger" %}
**Important**

If you are using [Update Rings](../../deployments/update-rings/), we recommend running the Sync Schedule daily to avoid potential issues with the timing of updates and the overall performance of this feature.

This is why the warning message about this is displayed whenever you select either the **Weekly** or **Monthly** options.
{% endhint %}

### To run the Sync Schedule on a Weekly basis

If you choose the **Weekly** option, you can also choose which days it runs on, in addition to the sync time.

<figure><img src="../../../.gitbook/assets/image (2394).png" alt="&#x27;Weekly&#x27; option" width="563"><figcaption></figcaption></figure>

### To run the Sync Schedule on a Monthly basis

If you choose the **Monthly** option, as well as the time the sync runs, you can also choose to run it on a specific day of the month or a recurring pattern.

<figure><img src="../../../.gitbook/assets/image (2400).png" alt="Choosing the &#x27;Monthly&#x27; option" width="563"><figcaption></figcaption></figure>
