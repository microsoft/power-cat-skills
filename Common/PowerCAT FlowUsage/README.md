# Flow Request Usage

**See which Power Automate flows run more actions than their license allows, across every environment.**

![Flow Request Usage: totals at the top, and flows ranked by how far they went over their daily limit](Docs/images/overview.png)

Flow Request Usage is a Power Apps canvas app for Power Platform administrators. Choose a date range, select **Load**, and get every cloud flow in your tenant ranked by how far it went over its daily request limit. It also lists the flows that ran without the license they need.

## Why use it

- **Catch flows over their limit.** Each flow's busiest day compared with its daily limit, with how far over it went and on how many days.
- **Spot license gaps.** Premium flows whose users have no premium license, and flows with no license at all.
- **One list for the tenant.** Filter by environment, search by name or ID, or show only flagged flows.
- **Names, not IDs.** Flow, owner and environment names.
- **Any screen.** Desktop, tablet and phone layouts.
- **Read-only and private.** Each admin signs in with their own account, and nothing is stored.
- **No Managed Environments needed.**

## What's in this package

| File | What it is |
|---|---|
| `FlowRequestUsage_1_0_0_2_managed.zip` | Managed solution, for test and production environments |
| `FlowRequestUsage_1_0_0_2.zip` | Unmanaged solution, if you'll change the app |
| [`Docs/Flow-Request-Usage-Guide.pdf`](Docs/Flow-Request-Usage-Guide.pdf) | Administrator guide |
| [`Docs/Flow-Request-Usage-Guide.md`](Docs/Flow-Request-Usage-Guide.md) | Administrator guide in Markdown |

## Quick start

1. **Check the requirements below.**
2. **Import** the managed solution: in Power Apps, select **Solutions** > **Import solution**.
3. **Share** the Flow Request Usage app with the admins who'll use it.
4. **Open the app**, allow its connections, choose dates and select **Load**.

For detailed steps, see [Install the solution](Docs/Flow-Request-Usage-Guide.md#install-the-solution) in the guide.

## Requirements

- **Users:** Power Platform administrator or Global administrator role, assigned directly to each user, not through a group.
- **Licenses:** any license that includes Power Apps, such as Microsoft 365 E3 or E5. No premium license is needed.
- **Environment:** Dataverse, with data policies that allow Power Platform for Admins V2, Office 365 Users and Power Automate Management together.

## Good to know

- Loading can take several minutes in large tenants.
- The **No license** total can be higher than the **License needed** number in the admin center. See [Known limitations](Docs/Flow-Request-Usage-Guide.md#known-limitations).

## What's new in 1.0.0.2

- Fixes the repeated **Something went wrong: The first argument to the GroupBy function cannot be blank** messages that appeared when the app opened or a load failed.
- If the same error happens again within a few seconds, the app shows it only once.

To update, import the new version of the same solution type. See [Update or remove the app](Docs/Flow-Request-Usage-Guide.md#update-or-remove-the-app).

## About

Version 1.0.0.2 · Solution **Flow Request Usage** · Publisher **Power CAT** (prefix `pcat`)

Flow Request Usage is provided as is, without warranty. Test it in a non-production environment before you roll it out.
