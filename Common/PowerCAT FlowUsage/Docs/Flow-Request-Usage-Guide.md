# Flow Request Usage: administrator guide

Version 1.0.0.2

Flow Request Usage shows which Power Automate cloud flows run more actions than their license allows, and which flows run without the license they need. It covers every environment you administer, for any dates you choose.

![Flow Request Usage with the totals and the list of flows, most over their daily limit first](images/overview.png)

*Flow, owner and environment names are blurred in all screenshots.*

## Contents

1. [What the app does](#what-the-app-does)
2. [Requirements](#requirements)
3. [Install the solution](#install-the-solution)
4. [Share the app](#share-the-app)
5. [Use the app](#use-the-app)
6. [How flows are flagged](#how-flows-are-flagged)
7. [Data, privacy and security](#data-privacy-and-security)
8. [Troubleshooting](#troubleshooting)
9. [Known limitations](#known-limitations)
10. [Update or remove the app](#update-or-remove-the-app)
11. [Version history](#version-history)

## What the app does

Each action a cloud flow runs counts as a Power Platform request, and every license includes a daily number of requests. Flows that keep going over their limit can be slowed down or turned off. The Power Platform admin center shows usage per user, but it doesn't list the flows that are over their limit. Flow Request Usage does:

- **Flows over their limit, ranked.** Each flow's busiest day compared with the daily limit of the license it ran under, with how far over it went and on how many days.
- **Flows missing a license.** Flows that ran under a license with no request allowance, such as a premium flow whose user has no premium license.
- **One list for the tenant.** Every environment you administer, with a filter for one environment.
- **Names, not IDs.** Flow, owner and environment names.
- **Search, filter and pages.** Search as you type, show only flagged flows, and page through large results 50 at a time.
- **Any screen.** Desktop, tablet and phone layouts.
- **Read-only.** The app only reads usage and names. It doesn't change flows or store data.

The daily limits come from the same admin API as the usage, so the app works with whatever licenses your tenant has.

## Requirements

| | Requirement |
|---|---|
| **Users** | Power Platform administrator or Global administrator role, assigned directly to the user. Microsoft doesn't support these roles through group membership. |
| **Licenses** | Any license that includes Power Apps, such as Microsoft 365 E3 or E5. All three connectors are Standard, so users don't need a premium license. |
| **Environment** | An environment with Dataverse to import the solution into. Managed Environments aren't required. |
| **Connectors** | Power Platform for Admins V2, Office 365 Users and Power Automate Management. The environment's data policies must allow all three together. If the environment is in an environment group, its connector rules must allow them too. |

Admins who don't manage every environment get partial names: environment names only for environments they can see, and flow names only for environments they administer.

## Install the solution

The package has two versions of the solution **Flow Request Usage** 1.0.0.2, with the same app:

| File | Type | Use for |
|---|---|---|
| `FlowRequestUsage_1_0_0_2_managed.zip` | Managed | Test and production environments |
| `FlowRequestUsage_1_0_0_2.zip` | Unmanaged | Environments where you'll change the app |

Use the managed solution unless you plan to change the app. An environment that already has the solution as one type can't import the other.

**In Power Apps**

1. Go to [Power Apps](https://make.powerapps.com) and select the target environment.
2. Select **Solutions** > **Import solution**.
3. Select **Browse**, choose the zip file, then select **Next**.
4. Select **Import**, and wait for the import to finish.

**With the Power Platform CLI**

```
pac auth create --environment <environment ID or URL>
pac solution import --path FlowRequestUsage_1_0_0_2_managed.zip
```

The solution has no connection references or environment variables, so you don't need a deployment settings file. Connections are created by each user on first launch.

## Share the app

1. In Power Apps, select **Apps**, then select **Flow Request Usage**.
2. Select **Share**, add the admins who'll use the app or a security group that contains them, then select **Share**.

Sharing gives access to the app, not to tenant data. Each user still needs their own admin role.

## Use the app

### First launch

Open the app from the link you shared, or from **Apps** in Power Apps. The first time, Power Apps asks you to allow the app to use its three connectors. Select **Allow**. The connections use your own account and aren't shared with anyone.

### Load requests

![The date range, Load and the totals](images/load-bar.png)

1. Choose a **Start date** and an **End date**. By default, the app covers 7 days ago to today. Both dates are included, and days run from midnight to midnight UTC. Today's numbers are still incomplete.
2. Select **Load**.

While the app loads, a dialog shows each step: requests and daily limits, then environment, flow and owner names.

![The loading dialog, showing the current step and progress](images/loading.png)

Loading takes from a few seconds to several minutes, depending on how many flows and environments the dates cover. Most of the time goes to looking up flow names. In testing, a week with 222 flows took about three minutes.

To refresh, select **Load** again. Changing the dates doesn't reload the data.

### Read the totals

| Total | Counts |
|---|---|
| **Over limit** | Flows that went over their daily limit on at least one day |
| **No license** | Flows that ran without the license they need |
| **Flows** | Flows with requests in the selected dates |
| **Requests** | All requests those flows made |

**Over limit** and **No license** are highlighted when they're above zero. The totals follow the **Environment** filter, but not search, **Flagged only** or paging.

### Read the flow list

![The first rows of the list: two flows over their limit, then flows that need a premium license](images/flow-rows.png)

| Column | Shows |
|---|---|
| **Flow** | Flow name, with its environment below |
| **Owner** | The user the flow's requests count against. For automated and scheduled flows, that's the owner. For instant flows, it's the person who ran the flow. |
| **License** | The license the requests ran under: **Base**, **Premium**, **No premium** (a premium flow whose user has no premium license) or **None**. Below it is the product it ran under: Power Automate, Power Apps or Dynamics 365. |
| **Peak/day** | The most requests the flow made in one day |
| **Daily limit** | The daily request limit of that license. **0** means the license allows no requests, and **-** means the limit isn't available. |
| **Days over** | Days on which the flow went over its limit |
| **Status** | **Over limit** with how many times the limit the busiest day reached, **Needs premium** or **Needs license**. See [How flows are flagged](#how-flows-are-flagged). |

The list shows flows over their limit first, furthest over first. Next come flows that need a license, busiest first, then the rest. Flagged flows have a colored marker on the left.

A flow appears once for each user its requests count against. For example, an instant flow that three people ran appears three times.

### Find flows

- **Environment** shows one environment. It lists only environments in the loaded data.
- **Search** finds flows by flow, owner or environment name, or by flow ID. The list updates when you pause typing.
- **Flagged only** shows only flows that are over their limit or need a license.

While the list updates, it shows **Searching...** or **Filtering...**.

![The list while a search is being applied](images/searching.png)

The list shows 50 flows per page. Use **Previous page** and **Next page** below the list. The text next to them shows the range, such as **1-50 of 222 flows**.

### Phones and tablets

The layout adapts to the screen width. Narrower screens hide the **Days over**, **Owner** and **License** columns and show the owner under the flow name. Phones show each flow as a card with its status, peak and limit.

<img src="images/phone.png" alt="The phone layout, with each flow shown as a card" width="290">

## How flows are flagged

For each flow and day, the app compares the requests with the daily limit of the license those requests ran under. Both numbers come from the Power Platform admin API.

| Status | Meaning |
|---|---|
| **Over limit 3.6x** | On at least one day, the flow alone made more requests than its daily limit. The number is the busiest day's requests divided by the limit. |
| **Needs premium** | The flow ran as a premium flow, but the user it counts against has no premium license, so the limit is 0. |
| **Needs license** | The flow ran for a user with no license that allows requests, so the limit is 0. |
| *(blank)* | The flow stayed within its limit on every day. |

A flow that's over its limit is shown as **Over limit**, even if it also needs a license.

The app flags single flows. A user's limit applies to all of their flows together, so a user can go over their limit while each flow stays within it. The app doesn't flag that case.

## Data, privacy and security

- **Your own sign-in.** All three connectors use the signed-in admin's account, so the app sees only what that user's role allows.
- **Read-only.** The app reads usage, limits and names. It makes no changes.
- **Nothing stored.** Results stay in the app while it's open and are discarded when it closes. The app writes nothing to Dataverse or anywhere else.
- **No shared connections.** Each user creates their own connections on first launch.

| Connector | Used for |
|---|---|
| Power Platform for Admins V2 | Requests per flow and day, daily limits, environment names |
| Power Automate Management | Flow names, through the admin list of flows in each environment |
| Office 365 Users | Owner display names |

## Troubleshooting

Point to a message in the app to see its technical details.

| Message or symptom | Cause | What to do |
|---|---|---|
| **Blocked by a data policy in this environment.** | A data policy or environment group connector rule blocks one of the three connectors, or puts them in different groups. | Allow all three connectors together in the environment where the app is installed. Changes to connector rules can take up to 24 hours to reach the app. |
| **Access denied. Power Platform admin rights are required.** | The user doesn't have the Power Platform administrator or Global administrator role, or has it only through a group. | Assign the role directly to the user, then reopen the app. |
| **The admin API is busy. Wait a minute, then load again.** | The admin API limited the number of calls. | Wait a minute, then select **Load** again. |
| **Daily limits couldn't be loaded, so no flows are flagged.** | The admin API returned usage but no limits. | Select **Load** again. If it continues, choose fewer days. |
| **Flow names couldn't be loaded.** | Every call to Power Automate Management failed, often because a policy blocks it. | Check that the connector is allowed, then load again. |
| A flow, owner or environment shows an ID, such as **Flow 1a2b3c4d** | The name wasn't found. The flow or user may be deleted, the environment may not be visible to you, or the lookup was limited. | Load again later, or search for the ID. |
| **Showing the first 20,000 rows. Narrow the dates to see the rest.** | The dates cover more usage than one load can show. | Choose fewer days. |
| **Load** isn't available | A date is missing, or the end date is before the start date. | Correct the dates. |
| Many **Something went wrong: The first argument to the GroupBy function cannot be blank.** messages | A problem in version 1.0.0.1. It appears when the app opens, before you select **Load**, and can also appear when a load fails. | Update to version 1.0.0.2. See [Update or remove the app](#update-or-remove-the-app). |
| **Something went wrong:** followed by a message | An unexpected error. | Select **Load** again. If it continues, share the message with whoever supports the app. |

## Known limitations

- **No license can be higher than the admin center.** The app counts every flow that ran under a license with no request allowance in the selected dates. The **Attention needed** list on the Power Automate licensing page in the admin center uses its own rules and period, so its **License needed** number can be lower. Check a flow there before you act on it.
- **Per-user usage only.** The app reads the usage that counts against users. Flows covered by a Process license or owned by a service principal might not appear.
- **Up to 20,000 usage rows per load.** For large tenants, load fewer days at a time.
- **Loading time.** Large tenants can take several minutes, mostly to look up flow names.
- **Narrow desktop windows.** In a desktop browser, a narrow window shrinks the desktop layout rather than switching to the phone layout.

## Update or remove the app

**Update:** import the new version of the same solution type. For a managed solution, select **Upgrade** when asked. Users might need to allow the connections again the first time they open the updated app.

**Remove:** in **Solutions**, select **Flow Request Usage**, then **Delete**. Deleting the managed solution removes the app. Each user can remove their own connections under **Connections** in Power Apps.

## Version history

| Version | Date | Changes |
|---|---|---|
| 1.0.0.2 | December 2026 | Fixes the repeated **The first argument to the GroupBy function cannot be blank** messages that appeared when the app opened or a load failed. If the same error happens again within a few seconds, the app shows it only once. |
| 1.0.0.1 | November 2026 | First release |

## Learn more

- [Requests limits and allocations](https://learn.microsoft.com/power-platform/admin/api-request-limits-allocations)
- [Power Automate licensing FAQ](https://learn.microsoft.com/power-platform/admin/power-automate-licensing/faqs)
- [View license consumption for Power Automate (preview)](https://learn.microsoft.com/power-platform/admin/view-license-consumption-power-automate)
- [Use service admin roles to manage your tenant](https://learn.microsoft.com/power-platform/admin/use-service-admin-role-manage-tenant)
- [Data policies](https://learn.microsoft.com/power-platform/admin/wp-data-loss-prevention)
- [Import solutions](https://learn.microsoft.com/power-apps/maker/data-platform/import-update-export-solutions)
- [Share a canvas app](https://learn.microsoft.com/power-apps/maker/canvas-apps/share-app)

---

Flow Request Usage is provided as is, without warranty. Test it in a non-production environment before you roll it out.
