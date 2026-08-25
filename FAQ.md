# FAQ

## Does anything run on the HPC on my behalf?

No. The dashboard **only reads files**. It never submits, cancels or modifies a
job, and there is no service or daemon to install on the cluster.

The one thing that runs on the HPC is
[logger-rs](https://github.com/greensh16/logger-rs), and it runs because *you*
put it in your own job script, inside your own job's allocation. It writes files
and nothing else.

## What does it send anywhere?

An SSH connection to the cluster you configured, using your own key, to read
your own files. That is it.

There is no telemetry-about-the-telemetry, no analytics, no account. Profiles
live in a file on your machine and are not synced.

## Does it cost anything to run?

The dashboard, no.

`logger-rs` runs inside your job's existing allocation, so it consumes no extra
service units. It samples every 0.5 seconds by default and polls GPUs every 5
seconds; the cost is a fraction of one core's time, against an allocation you
have already paid for.

## Will it slow my job down?

Not measurably. It reads counters the kernel already maintains. The only
noticeable cost is `nvidia-smi`, which is why GPU polling is deliberately
coarser than the main sampling interval.

## Why do I need to change my job script at all?

Because nothing else can see what your job did.

The scheduler records what you *booked* and how long it ran. What was actually
used — cores, memory, I/O — exists only while the job is running, inside its
cgroup, and is gone the moment it exits. Something has to be there to look.

## Why mark a region instead of the whole script?

So data staging does not pollute the numbers. A twenty-minute copy from
`/g/data` uses almost no CPU. Measured, it reads as your job running at near-zero
efficiency and drags every figure down — which then makes the Advice tab
recommend fewer cores than your science actually needs.

## Can it break my job?

It is designed so it cannot. A missing binary, an unwritable directory, a logger
that dies at startup — each is reported and then ignored, and `telemetry_start`
always returns success.

The one exception is `source logger-rs.sh` itself failing under `set -e` if the
module is not loaded. See
[the logger-rs troubleshooting page](https://github.com/greensh16/logger-rs/wiki/Troubleshooting)
for the belt-and-braces form.

## Why is my CPU efficiency so low?

Three common reasons, in rough order of likelihood:

1. **Data staging got measured.** Move it outside `telemetry_start` /
   `telemetry_stop`.
2. **You booked more cores than the work spreads across.** The
   [Cores tab](Reading-a-Job#start-with-cores) tells you which — a cliff means
   over-booking, a flat line means it spread but never saturated.
3. **On Gadi, `NCPUS` is per chunk**, not for the whole allocation. A job that
   booked more than it can use will report low efficiency honestly.

## Why does it not just tell me the optimal settings?

It tells you what it can defend. It can see that 18 of 48 cores were busy. It
cannot see whether that is because the code does not scale, the problem was too
small, or a rank died early — and those have different fixes.

Presenting a confident number over that ambiguity would be worse than useless,
because you would act on it.

## Is my data private?

The files stay on the HPC. The dashboard reads them over your SSH connection and
caches an index locally, on your machine, for the Search tab. History is pruned
after 30 days.

## Why is it not signed / why does my OS warn me?

Apple and Microsoft code signing require paid developer accounts. Signing is
planned; until then see [Installing](Installing).

Note this is separate from **update** signing, which *is* in place — updates are
verified against a key compiled into the app, so a tampered download is rejected
regardless of where it came from.

## Does it work with Slurm?

Yes. `logger-rs` handles PBS and Slurm, and profiles can be set to either. The
charging model in the Advice tab is NCI's, so cost advice is most accurate on
Gadi; the utilisation figures are scheduler-independent.

## Can I get the raw data out?

Yes — the job view exports both JSON and CSV, in raw units, for your own
analysis. The underlying NDJSON is also just files on the HPC that you can read
directly.

## Something is wrong that is not listed here

Check [Troubleshooting](Troubleshooting) first, then
[open an issue](https://github.com/greensh16/hpc_dashboard_public/issues).
