[ver3.4.0]

# Abstract

Post 1st-beamformed baseband data are currently stored to enable optimization of the beam direction toward target sources. However, daily BURSTT trigger data of approximately 0.5 TB impose a heavy load on the storage systems at the Fushan main station and outrigger stations, including Nantou. To alleviate this issue, we developed a data-reduction pipeline, dedispersion pack (ddpack), which reduces file size by eliminating redundant time segments estimated from the incoherent dedispersion delay. The method was implemented and validated using Fushan-triggered data recorded between 2025 October 16 and 18. The architecture and workflow of the ddpack process are presented, demonstrating an effective approach for optimizing data storage in high-rate beamformed systems.

# Strategy & Analysis & Result
![86E3CA77-1FA9-43A2-9E98-3D7E89DFCE32_1_105_c](https://github.com/user-attachments/assets/70b18e12-0b53-4663-8acf-36f72635baf2)
![AE16FC66-9718-4276-98F4-469CC8D7D0D1_1_105_c](https://github.com/user-attachments/assets/52d154c8-4f86-43d7-89ed-3d99016d12f9)

# Usage: ddpack
## 1. SSH login to burstt11/12/13/14/16
At this moment(2026/05/21), ddpack is available on burstt11/12/13/14/16. 
In this work, we use burstt14 because this server has enough free HDD storage space.

```bash
[terminal] ssh <user_name>@burstt14
```

If you don’t have any access to BURSTT servers, please request to create your BURSTT account.
Contact: Sam (hctseng@tiara.sinica.edu.tw)

## 2. Move to a work directory

```bash
[<user_name>@burstt14 ~]$ cd /data/<user_name>/analysis/ddpacktrigger/bin
```

If there’s no directory of /data/<user_name>/analysis/ddpacktrigger, you can copy it from burstt13.

```bash
[<user_name>@burstt14 ~]$ rsync -avh <user_name>@burstt13:/data/hmasaoka/packages/ddpacktrigger /data/<user_name>/analysis
```

* bin; Basic scripts
* beamform; Chih-Yi's Fast Python code for reading data and 2nd beamforming

## 3. Activate bursttda for analysis environment

```bash
[<user_name>@burstt14 bin]$ source ./start_bashrc.example
```

```bash
[<user_name>@burstt14 bin]$ bda
```

```bash
(bursttda) [<user_name>@burstt14 bin]$ 
```

## 4. Download a trigger information CSV file from BURSTT Web monitor

1. Select “Pulsar” and “Trigger sent”
2. Export Table to CSV

![B4A7FA80-BFFB-4307-BBA3-2E41AAFC92F1_1_105_c](https://github.com/user-attachments/assets/1e1c3fb4-056a-4609-b442-bf05d95c7bda)

## 5. Send the trigger information CSV file to burstt14

```bash
[terminal] rsync -avh <CSVfile_path> <user_name>@burstt14:/data/<user_name>/analysis/ddpacktrigger/bin
```

## 6. Link the triggered baseband data
The event processing workflow is composed of two complementary scripts: `link_event_files_ver2.2.py` and `auto_pipeline_ver3.0.py`, which together enable efficient and automated handling of triggered events. Together, these scripts provide a structured and flexible framework for end-to-end processing of triggered events, from raw data organization to final data products, while maintaining reproducibility and operational safety.

The `link_event_files_ver2.4.py` script serves as a preprocessing step that locates and organizes raw data files associated with each event. Using EventID timestamps from an input CSV file, it searches across mounted storage disks and creates symbolic links, grouping relevant files into event-specific directories. The script supports flexible data selection through time-range filtering (`--tstart`, `--tend`), optional source selection (`--src`), and a configurable tolerance for timestamp mismatches (`--shift-max`). It also provides debugging (`--debug`) and simulation (`--dry-run`) modes to ensure safe and transparent operation.

```bash
(bursttda) [<user_name>@burstt14 bin]$ python link_event_filesFUSHAN_ver2.4.py triggers_pulsar_events_20260417094500.csv --tstart '2026-03-01T00:00:00' --tend '2026-04-01T00:00:00' --src 'crab' [--dry-run]
```

## 7. Reduce the data size with ddpack
Building on this organized data structure, the auto_ddpack_ver3.0.py script executes the full event processing pipeline in sequence, including linking, triggering, and beamforming stages. It uses the same CSV-based event selection and time-range filtering, while additionally allowing users to specify the observing station (--station) to automatically configure station-dependent parameters. Output destinations for intermediate and final products are controlled via --odir_ddpack and --odir_npz. For flexible workflow management, users can skip specific steps such as ddpack processing (--skip-ddpack) or preview the execution using --dry-run.

```bash
(bursttda) [<user_name>@burstt14 bin]$ python auto_ddpack_ver3.3.py triggers_pulsar_events_20260417094500_linked_files.csv --tstart '2026-03-01T00:00:00' --tend '2026-04-01T00:00:00' --station "Fushan" --odir_ddpack "/burstt14/disk12/dddata" --odir_npz "/burstt14/disk12/auto_bf" [--skip-ddpack] [--dry-run]
```

### Check the results

```bash
(bursttda) [<user_name>@burstt14 bin]$ ls
```

`20260303_111553.75Z 20260303_112709.59Z ... 20260318_111820.904Z`

**[Pipeline Completed] All steps finished successfully!!**

# Usage: Pulse Offline Analysis (bf256)
First, follow the manual above from [1]SSH-login to [6]Link the triggered baseband data.

The `auto_beamform_FUSHAN_fix_ver4.0.py` script performs offline pulse analysis on triggered baseband data, with a focus on incoherent dedispersion and secondary beamforming toward a target source. It takes a CSV file containing event information and optionally restricts processing to a specified time range (`--tstart`, `--tend`, in UTC), enabling selective reanalysis of detected events.

This script operates on pre-identified baseband segments and applies a second-stage beamforming process to refine the signal extraction. The beamforming is implemented using an optimized pipeline that combines Chih-Yi’s fast assembly code with Kyle’s second beamforming optimization, improving both computational efficiency and signal quality.

Users can specify the output directory for processed data products (in `.npz` format) via the `--odir` option. Additionally, the `--dcal` flag enables the use of precomputed calibration solutions (`solution_2ndCal.npz`), allowing for more accurate beamforming by correcting instrumental phase and amplitude variations.

Overall, this script serves as a high-precision post-processing step that enhances detected pulses through dedispersion and refined beamforming, forming a critical component of the offline analysis pipeline.

```bash
(bursttda) [<user_name>@burstt14 bin]$ nohup python auto_beamform_FUSHAN_fix_ver4.4.py triggers_pulsar_events_20260417094500_linked_files.csv --tstart '2026-03-01T00:00:00' --tend '2026-04-01T00:00:00' &
```

# Usage: Pulse Offline Analysis (bf16)

## Overview
`auto_beamform_bf16_fix_ver5.1.0.py` is an offline analysis tool designed for triggered baseband data. It performs:
- Incoherent dedispersion
to enhance and reconstruct transient signals (e.g., pulsars, FRBs) with higher precision.
The script reads a CSV file containing event information and optionally filters events by time range. It is a key component of the BURSTT offline analysis pipeline.

## Prerequisites
Before running this script, complete the following steps:
- SSH login
- Data access setup
- Trigger data retrieval
- Linking triggered baseband files

See the manual steps:
[1] SSH-login → [6] Link the triggered baseband data

## Input
**Required**
- csvfile
- CSV file containing event information (e.g., time, DM, beam ID)

**Optional**
- Time selection (UTC): --tstart, --tend

## Basic Usage
```bash
(bursttda) [<user_name>@burstt14 bin]$ python auto_beamform_bf16_fix_ver5.1.0.py triggers.csv --station "OGA16"
```

## Examples
Restrict to a time range
```bash
(bursttda) [<user_name>@burstt14 bin]$ python auto_beamform_bf16_fix_ver5.1.0.py triggers.csv --tstart 2025-10-01T00:00:00 --tend 2025-10-01T01:00:00 --station "OGA16"
```

Specify beam and output directory
```bash
(bursttda) [<user_name>@burstt14 bin]$ python auto_beamform_bf16_fix_ver5.1.0.py triggers.csv --beam 3 --odir results
```

Practical command line
```bash
(bursttda) [<user_name>@burstt14 bin]$ nohup python auto_beamform_bf16_fix_ver5.1.0.py ../triggers_pulsar_events_20251229130000.csv --tstart "2025-11-28T17:00:00" --tend "2025-11-28T18:00:00" --freq_ref 400. --beam 12 --nblock 40 --station "OGA16"& 
```

## Command Line Interface
```bash
parser = argparse.ArgumentParser(
    prog="auto_beamform_bf16_fix_ver5.1.0.py",
    usage=(
        "%(prog)s <csvfile> "
        "[--tstart YYYY-MM-DDTHH:MM:SS] "
        "[--tend YYYY-MM-DDTHH:MM:SS] "
        "[--odir DIR] [--beam N] [--nblock N] "
        "[--station {OGA16,KNM16,PYN16}]"
    ),
    description=(
        "Second-stage beamforming & incoherent dedispersion tool\n"
        "for triggered baseband data (bf16 mode)."
    ),
    formatter_class=argparse.RawTextHelpFormatter
)
```

## Calibration (Optional)
If a calibration file is available:
```bash
solution_2ndCal.npz
```
the script can apply phase/amplitude corrections during 2nd beamforming, improving signal quality.

## Notes
- --beam should be determined using the BURSTT beam simulator.
- Increasing --secWin ensures the full pulse is captured.
- --nSum controls time resolution vs. S/N trade-off.

## Pipeline Context
This script is used after:
```bash
Trigger detection → Baseband extraction → This script
```
It represents the final high-precision reconstruction step for transient signals.
