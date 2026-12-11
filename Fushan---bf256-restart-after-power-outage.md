This page describes how the Fushan (FUS) array is brought back in **bf256 mode** (300 MHz build) after a power outage or full shutdown, as actually run in December 2026. It replaces the 2024 procedure in [[Fushan - start procedure after shutdown]], which still uses the old server names (burstt1-4, burstt2 for DHCP, burstt6 for bonsai). For bf512 mode, see [[Switching between 256‐beam and 512‐beam modes in Fushan]].

Last checked against the servers: 2026-12-11.

***
## Who does what

| Server | Role in bf256 mode |
|---|---|
| burstt15 | DHCP server for the FPGAs (dnsmasq, 192.168.40.x); FPGA control (`/data/rfsoc/python_zcu216`); receiver for packet orders 2-3 |
| burstt16 | receiver for orders 0-1; issues baseband dumps (`multi_dump.py`) for all four receivers |
| burstt12 | receiver for orders 4-5 |
| burstt11 | receiver for orders 6-7 |
| burstt18 | receives the beamformed intensity from the four receivers and runs the real-time bonsai search |
| burstt14 | testbed; not part of this procedure |

The 16 FUS FPGAs and their rows are listed in `fpga_alias.py` (in `/data/rfsoc/python_zcu216`); the receivers order them by `local_ip` 10.17.16.8 to 10.17.16.23.

Data path: FPGAs (1st beamform) → 100G → `bursttd256_amx_channel` on 11/12/15/16 (ring buffers `/dev/hugepages/ring0,1`, 2nd beamform) → `txudp` → burstt18 `rxudp` (`/dev/hugepages/intensity0,1`) → bonsai.

***
## What happens automatically at boot

`/etc/rc.local` on each server already does the per-host setup, so nothing needs to be typed for it:

* `tune_performance.sh`: 1500 x 1 GB hugepages, performance governor, NUMA/THP settings, `/dev/hugepages/baseband`, static ARP entries for burstt18
* `set_100G_irq_affinity.sh`, `mqueue`, and `sock2shmd` (on 15 and 16)
* `mount_burstt_disks.sh` (local data disks by partition label) and the NFS mount of `/burstt_data2`
* on burstt15: `systemctl restart dnsmasq` (dnsmasq does not come up correctly on its own at boot); `/mnt/trig*` tmpfs
* on burstt18: `/mnt/trig*` tmpfs and `/dev/hugepages/intensity`

The cross-mounts of the other receivers' disks (`/burstt1?/disk*` over 10.100.100.x) are not in rc.local. If they are missing after a reboot, mount them by hand.

Everything from here on is manual. Do the steps in order, because each one depends on the previous one.

***
## 1. Check the FPGAs are on the network (burstt15)

```
sudo systemctl status dnsmasq          # restart it if it is not active
cat /var/lib/dnsmasq/dnsmasq.leases    # all 16 FUS boards should have a lease
ping 192.168.40.xxx                    # any board listed in fpga_alias.py
```

## 2. Load the FPGAs (burstt15)

```
rfsoc
cd /data/rfsoc/python_zcu216
source command_bf256_new.sh
```

`command_bf256_new.sh` sets the current calibration (`BOARD`, `BFM`, `BFM2`, `FLAG`, `BEAM0`) and has three blocks. Uncomment only one:

* **[1] cold start, all rows**: use this after a power outage (it reloads the bitcode and sets the clock)
* **[2] reload selected rows**: rerun for rows that failed MTS or show the wrong header (step 5)
* **[3] regular adjustment**: `--no-reload`; updates the 1st-beamform weights only

A cold start of all rows takes about 10 minutes. On 2026-12-06 the 16 rows were loaded between 21:38 and 21:46.

Then reset the packet counters on all boards, either in the interactive session:

```
rfsoc
cd /data/rfsoc/python_zcu216
python -i config_arp/zcu_newcontrol.py
>>> f256 = connect(pre['fushan'])
>>> resetepoch(f256)
>>> status(f256)
```

or non-interactively with the utility script (see [[Utility Scripts for Operation]]):

```
python resetFPGACounters.py 4 -s FUS
```

Check: every board reports clock 400000000 and the same PPS count (`checkClockFreq.py`).

## 3. Start the receivers (burstt16, 15, 12, 11)

Before starting a receiver, make sure packets are actually arriving on its NICs (for example `checkFPGAPacket.sh`). A receiver waiting for packets that never come can hang in the D state, and then only a reboot clears it.

On each server, as ubuntu:

```
cd ~/rudp256_300m
sudo ./<submit script>
```

| Server | Submit script | Orders |
|---|---|---|
| burstt16 | `submit256_16_rev.sh` | 0-1 |
| burstt15 | `submit256_15_rev.sh` | 2-3 |
| burstt12 | `submit256_12_rev.sh` | 4-5 |
| burstt11 | `submit256_11_rev.sh` | 6-7 |

The `*_skip16.sh` variants are for running without burstt16.

The submit script restarts `sock2shmd` and `wrbd.dm_curve`, starts two `bursttd256_amx_channel` (`-pn 819200 -block 50 -sum 400 -ngroup 12`), and **re-applies the last 2nd-beamform matrix** from `last.write_2nd_matrix_256_amx_channel_log.py.cmd`. A new Sun calibration is therefore not needed after a restart. It is only needed when the delays change; see [[Beamform and calibration procedures]].

Monitor with `./readshm`. The ring buffers take about 30 s to fill.

## 4. Stream intensity to burstt18 (burstt16, 15, 12, 11)

```
cd ~/xudp
sudo ./tx_run18_NN_rev.sh        # NN = 16, 15, 12 or 11, matching the host
```

Two `txudp` processes per server (`-wsize 31 -threshold 4`), sending to burstt18 at 10.100.100.4/6 (from 15, 16) or 10.100.100.5/7 (from 11, 12).

## 5. Check the packet headers (any receiver)

```
bda
disp_header.py --meta 128 --ip -n 16 /dev/hugepages/ring0
```

Every FPGA line should show the same `pack_count` and `reset_epoch`. Rows that are masked out of the 2nd beamform show `None`. A row whose counters differ needs a reload (block [2] in step 2) and another `resetepoch`. After that, restart the receivers (step 3) so that the rates and ring-buffer information display correctly.

Optional: `/data/kylin/bin/weight_check.py` reports how well the loaded 1st- and 2nd-stage beamforming weights are balanced against the current input levels (efficiency per FPGA and for the row combination; it exits 1 if any efficiency is below 0.9).

## 6. Receive intensity and start bonsai (burstt18)

```
screen -S rxudp
cd ~/xudp_main
sudo ./rx_run.sh                 # 4 x rxudp, started 20 s apart
Ctrl-a d
python show_speed2.py            # streaming status, Ctrl-C to quit
```

```
cd /data/run_bonsai/bf256
./start_bonsai_realtime.sh       # checks the RRI tunnel, archives old logs, starts ~43 bonsai processes (3 beams each)
```

`start_bonsai_realtime.sh` runs under `bash -i` because it needs the `bonsai2` environment alias. The search script and parameters come from `burstt_bonsai_param.ini`.

## 7. After the restart

* Scheduled jobs resume by themselves. The ubuntu crontab on each server (a copy is in `/data/burstt-log/crontab_ubuntu.txt`) runs `at_rebin_inten.sh` at 23:30, which queues the next day's hourly `intensity2disk256.py` jobs with `at`, and `at_CygA.sh` at 10:00, which queues the calibrator repointing for the day. The `at` queue survives a reboot.
* **Check the 2nd-beamform command.** `last.write_2nd_matrix_256_amx_channel_log.py.cmd` records the most recent call, including the temporary Cyg A / Cas A repointing from `at_CygA.sh`. If the outage happened during one of those 3-hour windows, the submit script restores the repointed matrix. Compare the file with the default command in `at_CygA.sh` and, if needed, rerun the default `write_2nd_matrix_256_amx_channel_log.py --auto ...` on each receiver.
* Check that the disks cross-mount and that `/burstt_data2` is mounted on every server.
* Note in the DAQ log which rows were reloaded.

***
## Timeline of the last outage (2026-12-06)

| Time (local) | Event |
|---|---|
| 11:30 | power back; burstt11, 12, 15 and 18 boot (burstt16 stayed up) |
| 20:29 | operator starts on burstt15 |
| 20:39-21:15 | 16-bit test bitcode loaded and checked |
| 21:38-21:46 | bf256 bitcode loaded on all rows |
| 21:49 | counters reset |
| 21:50 | receivers started |
| 22:46 | intensity streaming started |
| 00:43 (+1 d) | burstt18 receiving; bonsai started |

About 4 hours of hands-on work. Most of it is the sequence above, which is being turned into scripts.
