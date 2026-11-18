# Run Explorer

> **Release preview:** This page describes the dashboard's upcoming v0.9.0 build. The public download is still v0.7.1 until the new release is published.

Open **Jobs → Run explorer** and choose an HPC profile. The explorer reads each job's small merged summary, so you can survey finished runs without downloading their full telemetry logs. Select **Refresh runs** to rescan.

## Find a useful run

Search by job ID, name, project or queue. Filter by project, queue, outcome, and summary coverage; sort by activity, duration, CPU efficiency, peak memory, CPU count, project, or queue. **Resource ranges** adds minimum and maximum filters for duration, efficiency, peak memory per node, and CPU count.

A missing or unreadable summary is shown explicitly. A partial summary means at least one allocated node is missing or stopped reporting early. Check coverage before using a run as evidence.

## Pin a baseline

Pin a successful completed run, then select **Compare** beside a candidate. The baseline is remembered locally for that profile across restarts. The explorer shows a duration difference only when both summaries are complete and job name, project, queue, CPU count, and node count match. Matching metadata cannot prove the inputs were identical; use **Compare** and review the work each run performed before drawing a conclusion.

For the side-by-side metrics and overlaid time series, see [Comparing Jobs](Comparing-Jobs).

## Trace the code used

For interactive or managed Jupyter jobs launched with an optional GitHub source, the explorer shows the saved repository and commit. Select the commit to open it on GitHub. When a pinned baseline and candidate refer to different commits in the same repository, **Compare code** opens GitHub's commit comparison. The commit must be pushed to GitHub for its link to work. Older jobs and jobs without linked source remain unlinked.

## Open a remote folder in VS Code

On desktop, **VS Code** offers to open a run's remote folder through the Remote-SSH extension. The suggested path is the logger directory; change it to the source folder if needed. The first handoff adds a named entry to your local `~/.ssh/config` with the selected profile's host, user, port, and key path. VS Code makes its own SSH connection and may ask for the key passphrase again. Use an allocated compute job for heavy work rather than running it on a login node.
