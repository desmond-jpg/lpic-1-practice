# lpic1-hands-on-lab-101-103

LPIC-1 Exam 101-500 Practice Lab: System Architecture, Package Management, and GNU/Unix Commands.

## Project Scenario Overview

This project simulates a real-world Linux Systems Administrator deployment task. You will spin up an isolated environment, verify kernel architectures, configure shared software library paths, manage asynchronous background processes, construct advanced data parsing pipelines, and resolve configuration manifests using the `vi` engine.

---

## Technical Prerequisites & Setup

To ensure access to the simulated kernel ring buffer (`dmesg`) and external package repositories, the container must run with administrative privileges and public DNS routing rules enabled.

```bash
# Spin up an interactive, privileged Ubuntu environment with public DNS mapping
docker run -it --privileged --dns 8.8.8.8 ubuntu:latest /bin/bash
```

---

## Lab Execution Guide

### Phase 1: Architecture & System Inspection (Topic 101)

Verify hardware baselines and kernel messaging maps using core system architecture hooks.

```bash
# 1. Print local directory execution point
pwd

# 2. Inspect active execution search path environment layouts
echo $PATH

# 3. Query pseudo-filesystem matrices for CPU capability footprints
cat /proc/cpuinfo
cat /proc/version
# 4. Extract kernel ring buffer logs
dmesg
```

Sample output

![cpuinfo](image.png/Screenshot%20from%202026-06-24%2013-52-03.png)

![cpuinfo](image.png/Screenshot%20from%202026-06-24%2013-52-50.png)

### Phase 2: Repository Operations & Library Links (Topic 102)

Sync distribution configurations, install binary trees, and query shared tracking points.

```bash
# 1. Rebuild application index vectors
apt-get update

# 2. Deploy manifest editor engines, file utilities, and process trackers
apt-get install -y vim alien psmisc wget

# 3. Locate source package definitions for binary files
dpkg -S /usr/bin/vim.basic

# 4. Map dynamic library footprints of compiled utilities
ldd /usr/bin/wget

# 5. Inject a custom path into the dynamic loader list and rebuild the cache
echo "/usr/local/customlib" >> /etc/ld.so.conf
ldconfig
```

![vim](image.png/Screenshot%20from%202026-06-24%2014-15-56.png)

![vim](image.png/Screenshot%20from%202026-06-24%2014-41-44.png)

![vim](image.png/Screenshot%20from%202026-06-24%2014-43-17.png)

![wget](image.png/Screenshot%20from%202026-06-24%2014-51-37.png)

### Phase 3: Job Schedules & Process Priority (Topic 103)

Spin up background logging tasks, audit process tracking loops, and modify process scheduler priorities.

```bash
# 1. Initialize a looping background process logging to storage
while true; do echo "$(date) - [ERROR] - Disk space critical on partition UUID-a01b2c3d" >> /var/log/app_monitor.log; sleep 1; done &

# 2. View shell background job tracking table listings
jobs

# 3. Render parent-child execution branches across the system
pstree -p

# 4. Change process scheduling weight (replace <PID> with target loop ID)
ps aux | grep sleep
renice -n 15 -p <PID>
```

![logs](image.png/Screenshot%20from%202026-06-24%2015-06-05.png)

![process](image.png/Screenshot%20from%202026-06-24%2015-10-27.png)

### Phase 4: Stream Pipelines & Text Processing (Topic 103)

Isolate data rows, monitor streaming inputs, and execute search substitutions.

```bash
# 1. Read trailing lines and pipe updates dynamically (Ctrl+C sends SIGINT to close)
tail -n 10 -f /var/log/app_monitor.log

# 2. Isolate errors case-insensitively across data outputs
grep -i "error" /var/log/app_monitor.log

# 3. Enumerate structural row balances inside log targets
wc -l /var/log/app_monitor.log

# 4. Execute complex pipeline filtration (Cut, Tee, and Sed string masking)
cat /var/log/app_monitor.log | cut -d '-' -f 2 | tee /var/log/audit.log | sed 's/critical/WARNING/g'

# 5. Issue a SIGKILL termination sequence to halt background workers
kill -9 <PID>
```

![monitor](image.png/Screenshot%20from%202026-06-24%2015-11-46.png)

![error](image.png/Screenshot%20from%202026-06-24%2015-12-56.png)

![error](image.png/Screenshot%20from%202026-06-24%2015-24-51.png)

### Phase 5: Configuration Manifest Engineering via `vi` (Topic 103)

Produce an administrative system map using standard `vi` modal operations.

```bash
# 1. Initialize file creation within the system profile path
vi /etc/maintenance_manifest.txt
```

**Inside the editor interface, issue the following exact macro sequences:**

* Press **`i`** to trigger `-- INSERT --` mode and add the following lines:

  ```text
  UUID=a01b2c3d-e4f5-6789-1011-121314151617
  Server Status: Active
  Maintenance Level: High
  ```

* Press **`ESC`** to return to Command Mode.
* Press **`j`** to drop to the bottom row, then press **`o`** to start a new line below and insert:

  ```text
  Review Cycle: Weekly
  ```

* Press **`ESC`**, type **`:set nu`**, and hit **`Enter`** to display active workspace line numbers.
* Navigate with **`h, j, k, l`** over the letter `H` in `High` and press **`x`** to wipe out that character.
* Press **`ESC`**, type **`/Server`**, and hit **`Enter`** to verify pattern searching mechanics.
* Write records and quit the editor frame by typing **`:wq`** followed by **`Enter`**.

---

## Lab Cleanup Environment Sequences

To ensure host cleanups after tracking targets are completed, wipe workspace footprints explicitly:

```bash
# 1. Exit active container instances
exit

# 2. Purge container cache run states safely
docker container prune -f

# 3. Flush downstream platform base images
docker rmi ubuntu:latest
```
