__This is not the final report, DONT TRUST__
The progress is temporarely in https://github.com/aiidalab/aiidalab-docker-stack/pull/463

## Influence on web response time

Rendering the web page is managed by the `jupyter-notebook` system process, which runs python code to rendering out widgets.
The benchmark is to answer: if there are other CPU heavy process i.e. DFT calculations running on the container, how much the web response will be slowed down?

First of all, on a 2 CPUs container, if no CPU dense processes are running:

<img width="553" alt="image" src="https://github.com/aiidalab/aiidalab-demo-server/assets/8831685/d3692c29-f9ec-4c6f-9f65-f8e0859537dc">

In the following test, I use a GaAs relax calculation with very dense k-mesh to keep the calculation running to ~10 mins.


### Container with N_cpu = 2

All 2 CPUs are for dense computations with 2, 8, 16 pw.x calculations (>10 mins so I can do the check of web page loading time), BENCHMARK ME on the network response (how much is jupyter-notebook process slow down)

<img width="553" alt="image" src="https://github.com/aiidalab/aiidalab-demo-server/assets/8831685/9373e024-82d3-459c-b148-1691fa69edda">



### N_cpu: 2.0 -> 2.2

Use 8 vCPUs on a 2.2 physical CPUs machine and using 2560MB RAM. 

The extra 200mb was left specifically for other IO and web rendering, check if the problem exist and is the number of QE process still matters.

<img width="553" alt="image" src="https://github.com/aiidalab/aiidalab-demo-server/assets/8831685/5ee9cf4a-1f6c-4d87-a1b6-74a2099efad7">

### N_CPU: 2.5

> [!NOTE]
> This is the test missing and I think this is what we need to set.

Use 2 vCPUs on a 2.5 physical CPUs allocated for the container.

THe extra 500mb was for web and other IO process.

![image](https://github.com/aiidalab/aiidalab-demo-server/assets/8831685/61e3ef50-421e-4044-a975-f31d2380ec8c)



### Draft conclution

Not help too much, since it is impossible to allocate specific CPU slots to hyperqueue through k8s, worker with 8 CPU will use all of the idle CPU resources.

## QE parallelization
 
Using 2.2 (or integer number of CPUs if above test makes no much difference) CPUs, running mpirun -n -> 1, 2, 4, 8 pw.x (controlled by virtual CPUs per worker), compare the total time, see if the parallel efficiency goes linearly (it'll be a surprise if it is, should be much worst, since there are lost in switch between processes.)

I use GaAs relax calculation as example:

Estimated max dynamical RAM per process >     264.56 MB

So the RAM usage of process is never exceed the limit of resource.

### 1 CPU per worker

If I have a 2 CPUs / user container (which we plan to have for our deployment), I can run maximum 2 such jobs in parallel. 

```
+----+---------+--------------+----------------------+---------+----------------+
| ID | State   | Hostname     | Resources            | Manager | Manager Job ID |
+----+---------+--------------+----------------------+---------+----------------+
|  1 | RUNNING | 00ba5d5de406 | cpus 1; mem 0.62 GiB | None    | N/A            |
+----+---------+--------------+----------------------+---------+----------------+
```

Timetrack:

```
1. PWSCF        :     35.51s CPU     39.48s WALL
2. PWSCF        :     35.63s CPU     39.76s WALL
```

Increase RAM to 1280MB while keeping 1CPU, timetrack:

```
1. PWSCF        :     35.78s CPU     40.10s WALL
2. PWSCF        :     35.61s CPU     39.94s WALL
```

### 2 vCPUs worker 

```
+----+---------+--------------+----------------------+---------+----------------+
| ID | State   | Hostname     | Resources            | Manager | Manager Job ID |
+----+---------+--------------+----------------------+---------+----------------+
|  3 | RUNNING | 00ba5d5de406 | cpus 2; mem 1.25 GiB | None    | N/A            |
+----+---------+--------------+----------------------+---------+----------------+
```


hq job run with:
```
#HQ --name="aiida-672" --stdout=_scheduler-stdout.txt --stderr=_scheduler-stderr.txt --time-request=43200s --time-limit=43200s --cpus=2 --resource mem=1280
```

Timetrack:

```
1. PWSCF        :     30.87s CPU     45.10s WALL
2. PWSCF        :     30.34s CPU     44.19s WALL
```

### 4 vCPU worker

```
+----+---------+--------------+----------------------+---------+----------------+
| ID | State   | Hostname     | Resources            | Manager | Manager Job ID |
+----+---------+--------------+----------------------+---------+----------------+
|  4 | RUNNING | 00ba5d5de406 | cpus 4; mem 2.50 GiB | None    | N/A            |
+----+---------+--------------+----------------------+---------+----------------+
```

hq job run with:
```
#HQ --name="aiida-672" --stdout=_scheduler-stdout.txt --stderr=_scheduler-stderr.txt --time-request=43200s --time-limit=43200s --cpus=4 --resource mem=2560
```

Timetrack:

```
1. PWSCF        :     16.55s CPU     40.99s WALL
2. PWSCF        :     16.12s CPU     40.19s WALL
```

### 8 vCPU worker 

```
+----+---------+--------------+----------------------+---------+----------------+
| ID | State   | Hostname     | Resources            | Manager | Manager Job ID |
+----+---------+--------------+----------------------+---------+----------------+
|  5 | RUNNING | 00ba5d5de406 | cpus 8; mem 5.00 GiB | None    | N/A            |
+----+---------+--------------+----------------------+---------+----------------+
```

Timetrack:

```
1. PWSCF        :     11.71s CPU     49.48s WALL
2. PWSCF        :     11.92s CPU     50.79s WALL
```

If only 1 pw.x process running, it will use 100% usage of the CPU and then it fallback to 1 vCPU case. In my test, the time it takes is same as 1 vCPU case. 

## Problems (MUST BE FIXED BEFORE IN PRODUCTION)

- [ ] The hq service terminated and restarted. (Otherwise AiiDA process stuck without clear notification) (`runOnce`?)
- [ ] Not using `--mem` for `mpirun`, since it is only valid for `srun`.
- [ ] Should also care about the memory allocated to container (RAM matters!!!). Is 512M per CPU make sense?? 