# HPC Dashboard

A desktop app for reading what an HPC job actually used, following a live run, and planning the next one. The dashboard runs on your computer and reads [logger-rs](https://github.com/greensh16/logger-rs) telemetry over SFTP or a local mount.

> **Current release:** [HPC Dashboard v0.9.0](https://github.com/greensh16/hpc_dashboard_public/releases/tag/v0.9.0) is available for macOS, Windows and Linux. The iPad build remains a development preview.

## Two pieces

| Tool | Role |
|---|---|
| **[logger-rs](https://github.com/greensh16/logger-rs)** | Runs alongside your HPC job, records resource use, and writes plain files to shared storage. |
| **HPC Dashboard** | Reads those files on your device and turns them into charts, whole-run summaries, comparison views, and resource advice. |

Version 0.9.0 also includes optional SSH shells, interactive PBS/Slurm job requests, managed Jupyter sessions, Gadi project accounting, and a budget planner. These actions are initiated by you through your saved SSH profile. No persistent dashboard service or database is installed on the cluster.

## Start here

| Page | What it covers |
|---|---|
| **[Installing](Installing)** | Downloads, first run, and release availability |
| **[Collecting Telemetry](Collecting-Telemetry)** | Add logger-rs to a job script |
| **[Connecting to an HPC](Connecting-to-an-HPC)** | SSH keys and connection profiles |

## Understand a run

| Page | What it covers |
|---|---|
| **[Reading a Job](Reading-a-Job)** | Charts, summaries, and their limits |
| **[Advice and Recommendations](Advice-and-Recommendations)** | How to interpret resource guidance |
| **[Comparing Jobs](Comparing-Jobs)** | Side-by-side summaries and trends |
| **[Run Explorer](Run-Explorer)** | Filter finished runs, pin a baseline, and trace a GitHub commit |

## Work with the cluster

| Page | What it covers |
|---|---|
| **[Gadi Status and Budgets](Gadi-Status-and-Budgets)** | PBS jobs, project accounting, and quarter planning |
| **[Interactive Jobs and Jupyter](Interactive-Jobs-and-Jupyter)** | SSH shells, compute allocations, and notebooks |

For connection failures, missing charts, and common questions, see [Troubleshooting](Troubleshooting) and [FAQ](FAQ).

## Quick start for telemetry

1. [Install the current app](Installing).
2. [Add telemetry](Collecting-Telemetry) to a job script and submit it.
3. [Add a profile](Connecting-to-an-HPC) pointing at the resulting logs.
4. In **Jobs**, choose **View charts** (or **Download for charts** for a large log), then inspect **Charts → CPU**.

Without logger-rs files, the dashboard has no job telemetry to chart. Gadi status and Interactive can still query the cluster through SSH.
