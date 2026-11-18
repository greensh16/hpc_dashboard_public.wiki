# Gadi Status and Budgets

> **Release preview:** This page describes the dashboard's upcoming v0.9.0 build. The public download is still v0.7.1 until the new release is published.

**Gadi status** uses an SSH profile to inspect PBS jobs, queue load, and NCI project accounting. It works without logger-rs files. Add a Gadi **SFTP** profile in **Settings → Connections** first; a local-mount profile cannot run these SSH commands.

## Jobs and queue load

Open **Gadi status → Jobs** for your PBS jobs or **Queue load** for online CPU and GPU node activity. Use **Refresh status** to request current information. These views query Gadi; the **Jobs** list of telemetry logs and **Charts** remain separate.

## Project accounting

Open **Gadi status → Projects**. Enter a project code or choose one found in your jobs, then select **Load project**. The app runs `nci_account -P PROJECT -v` through the selected SSH profile. Where NCI provides the fields, the headline shows this quarter's grant, used, reserved, and available service units. Expand the report for per-user and storage detail. A recognised per-user compute table is shown separately; the app warns if its totals do not reconcile with the headline.

The full report stays in app memory. Only the project code is remembered locally.

## Budget planner

Open **Gadi status → Budget planner**, select a Gadi SSH profile, enter a project code, and load its current allocation. The planner uses NCI's **Avail** value, which already accounts for reserved jobs, and converts SU, KSU, and MSU to one unit before calculations.

Add workloads using an estimated service-unit cost per run and either a one-off run count or runs per week. Include only work that is **not already reserved**. The forecast estimates SU left at the end of the current calendar quarter and reports any planned shortfall. Assign work to Gadi usernames and set optional per-user soft targets in KSU. These targets are planning notes; they do not enforce NCI account limits.

The cost helper estimates SU per run from queue, requested CPUs and memory, and expected actual hours using the dashboard's Gadi charging model. Historical pace is a separate alternative estimate, not an extra charge added to your plan. Actual cost depends on queue rates, memory, GPUs, and runtime, so check NCI's live report before committing to a large plan.

Plans are stored on this device by profile, project, and quarter. The full NCI report remains in memory. If the app finds an older undated plan, review it before copying it into a quarter.

## iPad Home Screen widget (development preview)

The iPad development build includes a Gadi Status widget for a quick view of jobs. It refreshes manually rather than running an always-on background connection. The iPad build is not in the public download yet.
