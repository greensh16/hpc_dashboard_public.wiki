# Interactive Jobs and Jupyter

> **Release preview:** This page describes the dashboard's upcoming v0.9.0 build. The public download is still v0.7.1 until the new release is published.

Open **Interactive** to use a remote shell, request an interactive allocation, or launch JupyterLab on a compute node. These actions use the SSH credentials in a saved **SFTP** profile. They can submit and end jobs, so review the displayed resource request and your cluster's limits before confirming it.

## Shell and second shell

In **Shell**, choose a profile and select **Connect**. The session stays connected while you visit another dashboard view; **Disconnect** or closing the desktop app ends it. **Second shell** opens an independent login session so the first can remain inside an interactive allocation. A local-mount profile cannot open a shell; add an SFTP profile for the same HPC.

Use **Find in output** to search scrollback. **Copy selection** and **Copy screen** copy different amounts of text. **Clear view** clears only local scrollback. The **Paste or send text** box lets you inspect text before it reaches the shell; newlines can run multiple commands.

## Request an interactive job

Connect to a login shell, then open **Job request**. Enter a project or account, queue or partition, CPUs, memory, walltime, and optional GPUs. PBS profiles use `qsub -I`; Slurm profiles use `salloc`. The form previews the exact command. Gadi requests need a project code and any extra scratch or gdata storage the job will use; Setonix requests need an account. PBS jobs can request temporary Jobfs space in GB at `$PBS_JOBFS`.

Save a named preset for repeated resource requests. On Gadi, the form shows an estimated maximum service-unit cost and can check the project balance and queue load before submission. After submission, the job card shows its ID, state, node, walltime, and scheduler message when available. You can refresh or end the job there. Keep the original shell connected while using the allocation; type `exit` when finished. A queued request may take time to start.

### Optional GitHub source

Enter the absolute path of an existing GitHub checkout on the HPC and select **Inspect GitHub commit**. The checkout must have no uncommitted or untracked files. The app checks the commit again when submitting, starts from that folder, and records the commit alongside the job's scheduler ID and resource request in your HPC home directory. Push the commit for its GitHub link to open. [Run Explorer](Run-Explorer) can later compare the source commits of two runs.

## Managed Jupyter jobs

Use **Managed Jupyter jobs** for a notebook that should survive closing the dashboard. Choose project or account, queue or partition, resources, and walltime. Add environment setup commands if the cluster needs modules or a conda environment, then select **Launch managed Jupyter**. The scheduler job appears below the form and the notebook opens once it starts. Reopen the app and select **Open notebook** to reconnect. **End compute job** stops the allocation; closing the notebook window alone does not stop charges.

Managed Jupyter supports named presets, Gadi project and queue checks, optional PBS Jobfs, and optional GitHub source linking. A queued card can show scheduler comments; expand startup and job errors if the notebook does not open. If logger-rs recorded the run, **Find full charts** opens its Charts view. Resource trends shown while Interactive is open are scheduler samples and do not replace logger charts.

Connection details are stored in your HPC home directory under `~/.hpc-dashboard-local/jupyter`. Launch settings are stored on this device; notebook tokens are not. On desktop, **Copy URL for VS Code** lets you select an existing Jupyter server in VS Code. The dashboard must remain open to keep its local SSH tunnel alive, and the copied URL includes an access token, so keep it private.

You can also select **Start Jupyter in this job** after a regular interactive allocation reaches a compute-node prompt. The dashboard detects the token URL and opens an SSH tunnel. On iPad, Safari is used when a second app window is unavailable.
