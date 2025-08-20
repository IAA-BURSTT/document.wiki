
Please jump to **Quick Start Guide** session for commands scheduling the observation.
The details are explained in other sections.

# Quick Start Guide
The following scripts are executed in *bursttda* environment (wich *PATH* including */data/kylin/bin/*).

## Case: PSR B0329+54 at FUS and LTN stations

>[!NOTE]
> You can find the following commands at /home/ubuntu/shwang/script/note/note-*.txt and simply copy them and modify the parameters accordingly.
 
(SH) The following show how to record single-beam baseband data at both stations for VLBI calibration. The observation is between 2025-06-02 10:40-10:50 LT

### 1. Plan observation
1. Check the rough time range for the observation, e.g., around the transit time, using Kyle's script (at /data/kylin/bin/ , or under 'bursttda' environment)
```
$ obs_planner.py  sun b0329+54 crab 3c48 3c147 casA cyga -d 250602 --site fushan6
$ obs_planner.py  sun b0329+54 crab 3c48 3c147 casA cyga -d 250602 --site longtien
$ obs_planner.py  sun b0329+54 crab 3c48 3c147 casA cyga -d 250602 --site lyudao
```

2. Run detailed simulation using the time range and the beamforming setting of each station. 

In this example, all simulations are generated on LTN burstt5 server. The working directory is at /home/ubuntu/shwang/script unless specified

FUS station with regular 2D beam spacing
```
python ./sim/check_times_bf256_target.py 16 16 -7.5 -7.5 PSR_B0329+54 20250602 --start 093000 --end 120000 --site FUS
```

LTN station with MED antennas and customized N-S beams:
```
python check_times_bf256_target.py 16 4 -6.8 -1.5 PSR_B0329+54 20250602 --start 093000 --end 120000 --site LTN --angle '-1.5 -1.68 9.57  30.95' --hwhm 100 
```
where *-6.8* is empirical value of 1st (E-W) beam ID offset that best matches with FUS station's default -7.5 ID offset. Please compare the simulated results to find the best match between stations.

>[!NOTE]
>To adjust E-W beam ID offset of the station, please refer to [Quick Start Guide of DAQ program](https://github.com/IAA-BURSTT/document/wiki/Quick-Start-Guide-of-DAQ-program)

The script will generate 
* *times_PSR_B0329+54_<Date>_<Station>_<Beam setting>.txt* listing when to switching E-W beam ID; will be used in next step.
* *times_PSR_B0329+54_<Date>_<Station>_<Beam setting>.png* showing expected beam intensity of the source. 
* (new ver: and *npz for cross check with observation if --npz option is added). 

Please find the suitable time range for recording the data.

>[!NOTE]
> Please check if the beam ID and time in times_PSR_B0329+54_<Date>_<Station>_<Beam setting>.txt are reasonable, e.g., the beam ID should decrease sequentially with time. Remove the lines that are not.


### 2. Scheduling observation

*~/shwang/script/*

#### 1. Upload the *times_\*.txt* file to the servers of each station:

For example, FUS station: on any of server burstt11-14, download the config files from burstt5:
```
 ./sshCommand.sh "rsync -avh ubuntu@10.23.120.104:./shwang/plan/times_PSR_B0329+54_20250602_Fushan_16x16_b0_*  ./shwang/plan"
```
where *sshCommand.sh* run its appended command on burstt11-14 via ssh remotely. The command must be quoted.

>[!NOTE]
> The relative path passed to SSH should be relative to /home/ubuntu . 

#### 2. Select the disks with sufficient free space and without data streaming. 
* Single-beam baseband data rate:  1 beams * 1024 ch * (4+4 bit) in 2.56e-6 s = **400 MB/s** --> 1.3 TB / hour

* HDD writing speed: ~100 MB/s

Therefore, The recording needs to be divided into at least **4 HDDs (2 HDDs per ring buffer)** to catch up the data recording.

#### 3. Dry-run the scheduling script with *--debug* option for inspection

>[!IMPORTANT]
> Please use *--debug* for testing without submitting the jobs. You can remove the option after making sure the printout is correct.

e.g. the text file is in *~/shwang/plan/*

For example, FUS station: on any of server burstt11-14 
```
./sshCommand.sh  "python ./shwang/script/scheduleObs.py  beam --stn FUS  -c  ./shwang/plan/times_PSR_B0329+54_20250602_Fushan_16x16_b0_-7.5.txt  --start 20250602_104000 --end 20250602_105000  -n 3 --loop_file ./shwang/online/loop_obs.txt --disk_ids 7 8 9 10 11 12 --debug"
```
where *sshCommand.sh* run its appended command on burstt11-14 via ssh remotely.

LTN station
```
python scheduleObs.py  beam --stn LTN -c  ../plan/times_PSR_B0329+54_20250602_Longtien_16x4_b0_-6.7.txt  --start 20250602_104000 --end 20250602_105000 --disk_ids 1 2 5 6  -n 2  --loop_file ../online/loop_obs.txt --debug
```

Please check the observation log in *~/burstt-log/obs_log/*:

* start time, end time, duration
* output folders


#### 4. After confirmation, run the scheduling script
FUS station: on any of server burstt11-14 
```
./sshCommand.sh  "python ./shwang/script/scheduleObs.py  beam --stn FUS  -c  ./shwang/plan/times_PSR_B0329+54_20250602_Fushan_16x16_b0_-7.5.txt  --start 20250602_104000 --end 20250602_105000  -n 3 --loop_file ./shwang/online/loop_obs.txt --disk_ids 7 8 9 10 11 12"
```

LTN station:
```
python scheduleObs.py  beam --stn LTN -c  ../plan/times_PSR_B0329+54_20250602_Longtien_16x4_b0_-6.7.txt  --start 20250602_104000 --end 20250602_105000 --disk_ids 1 2 5 6  -n 2  --loop_file ../online/loop_obs.txt
```


>[!NOTE] 
> The script does not handle conflict in schedule if there are observations on multiple sources. Please check beam-switching commands do not interfere each other


The beam-switching command and baseband data recording aree scheduled as *at* jobs.

#### 5. Check the schedule: on each server one can check the *at* jobs containing *beam* string by
``` lsat beam```

>[!TIP]
>It is recommended to have at least one beam-switching command scheduled prior to the data recording command, because the current beam ID may not be the desired one. The data files are also named after the beam ID when they are created.

Example output:
``` 
[ubuntu@burstt12 script (master)]$ lsat beam
At Job: [662] Mon Jun 2 09:30:00 2025 a ubuntu
sleep 30;/home/ubuntu/rudp256/sendsocket -beamid 219 
At Job: [663] Mon Jun 2 09:38:00 2025 a ubuntu
sleep 30;/home/ubuntu/rudp256/sendsocket -beamid 218 
At Job: [664] Mon Jun 2 09:58:00 2025 a ubuntu
sleep 0;/home/ubuntu/rudp256/sendsocket -beamid 217 
At Job: [665] Mon Jun 2 10:17:00 2025 a ubuntu
sleep 0;/home/ubuntu/rudp256/sendsocket -beamid 216 
At Job: [666] Mon Jun 2 10:35:00 2025 a ubuntu
sleep 30;/home/ubuntu/rudp256/sendsocket -beamid 215 
At Job: [671] Mon Jun 2 10:40:00 2025 a ubuntu
sleep 0; /opt/python/miniconda3/envs/bursttda/bin/python /home/ubuntu/shwang/script/streamData.py FUS beam 600 -n 3 --shift 0  --log /home/ubuntu/burstt-log/obs_log/obs-FUS-beam-burstt12-20250602_104000.log --loop_file ./shwang/online/loop_obs.txt --out_dirs /burstt12/disk7/beam /burstt12/disk8/beam /burstt12/disk9/beam /burstt12/disk10/beam /burstt12/disk11/beam /burstt12/disk12/beam >> /home/ubuntu/burstt-log/obs_log/obs-FUS-beam-burstt12-20250602_104000.log 2>&1 
At Job: [667] Mon Jun 2 10:54:00 2025 a ubuntu
sleep 0;/home/ubuntu/rudp256/sendsocket -beamid 214 
At Job: [668] Mon Jun 2 11:12:00 2025 a ubuntu
sleep 30;/home/ubuntu/rudp256/sendsocket -beamid 213 
At Job: [669] Mon Jun 2 11:31:00 2025 a ubuntu
sleep 0;/home/ubuntu/rudp256/sendsocket -beamid 212 
At Job: [670] Mon Jun 2 11:50:00 2025 a ubuntu
sleep 0;/home/ubuntu/rudp256/sendsocket -beamid 211 
```

 6. Check if the beam ID-switching command is working
>[!NOTE]
> Sometimes, the *sock2shmd* has no response to *sendsocket* command. In this case, please restart *sock2shmd* and related programs. see  [Quick Start Guide of DAQ program](https://github.com/IAA-BURSTT/document/wiki/Quick-Start-Guide-of-DAQ-program)

### 3. Inspect and Transfer data for VLBI
* Does recording start as expected? If Not, terminate it by deleting the loop file.
* Is data size correct?

>[!NOTE]
> Avoid transferring via Wireguard VPN which server has limited bandwidth. Transfer data using public IP.

* create folder on remote server (burstt0)
* rsync data with bandwidth limit *--bwlimit=*
* record the observation on Google spreadsheet

# Overview 
The script has several features:
* It can parse the output text file of check_times_bf256_target.py   ( -c  option)
* Beam switching is scheduled with 1-second resolution (with "at" and "sleep" commands), better than 1-minute one previously ("at" only)
* Modularized to ensure consistency and easier to maintain
* BURSTT parameters are wrapped into classes in single file  (BURSTTConstant.py)
* use a single module to read base ring buffer for both burstt256 & 64 versions  (BaseRingBuffer.py)
* data can be streamed with "beam" and "intensity" option, with either finite or infinite duration.  (streamData.py)
* Both ring buffers are run simultaneously by using multiprocessing and barrier (it was done by manually submitting "at" jobs)
* Processes can be interrupted by deleting a loop-control file (--loop_file  option), without the need to manually search and kill PIDs.
* Automatic log generation: a text file is saved to ~/burstt-log/obs-log/  by default
* Printing out commands before submitting these jobes (--debug option) 



# Observation plan 
*check_times/check_times_bf256_target.py* will generate 3-column text

```
 ./check_times_bf256_target.py <NBeam_EW> <NBeam_NS> <beam ID offset in EW> <beam ID offset in NS> <targeted source> <date in YYYYMMDD> --site <station name or code> --angle <user-defined beam angles in N-S>
 ./check_times_bf256_target.py 16 4 -7.5 -1.5 Sun 20250218 --site LTN --angle '-35.67 -1.68 9.45 30.95'
```
```
#
#start_time end_time beam_id
20250220_103909 20250220_105115 47
20250220_105101 20250220_110310 46
20250220_110303 20250220_111411 45
20250220_111404 20250220_112512 44
20250220_112505 20250220_113613 43
20250220_113606 20250220_114814 42
20250220_114808 20250220_115815 41
20250220_115808 20250220_120910 40
20250220_120909 20250220_122012 39
20250220_122000 20250220_123113 38
20250220_123101 20250220_124214 37
20250220_124202 20250220_125315 36
20250220_125303 20250220_130510 35
20250220_130505 20250220_131611 34
20250220_131606 20250220_132712 33
20250220_132707 20250220_133913 32
```

#  Automatic schedule of intensity or single-beam recording
script at /home/ubuntu/shwang/script/


* The 3-column text file generated by *check_times/check_times_bf256_target.py*  can be used as input (*-c* option)
* Automatic log generation (*--log* option)
* Cchedule with 1-second precision (using "sleep" command as "at" command only has 1-min precision)
* Time is in local time of the server at the moment. Will have UTC option later.

```
scheduleObs.py beam  --stn  LTN  --start 20250221_144300 --end  20250221_144400 -c /data/wsh/plan/test-times_Sun_20250220_Longtien_16x4.txt -n 2 --shift 0 --debug
```

>[!TIP]
> Please use *--debug* for testing without submitting the jobs. You can remove the option after making sure the printout is correct.


```
$ python ./scheduleObs.py  -h
usage: scheduleObs.py [-h] --stn STN --start START --end END [-c CONFIG] [--log LOG] [-o OUT_DIRS [OUT_DIRS ...]]
                      [-n NDISK] [--shift SHIFT] [--only_config] [-v] [--debug] [--loop_file LOOP_FILE]
                      {intensity,beam}

Schedule observation to save single-beam baseband data into disks and switch beams based on a given list.

positional arguments:
  {intensity,beam}      Type of data to save: 'intensity' or 'beam'.

options:
  -h, --help            show this help message and exit
  --stn STN             3-letter station code (FUS, LTN, GRN ...)
  --start START         Start time in YYYYMMDD_hhmmss format.
  --end END             End time in YYYYMMDD_hhmmss format.
  -c CONFIG, --config CONFIG
                        Path to a 3-column configuration file containing beam start time, end time, and beam ID.
  --log LOG             file for saving the log of the observation
  -o OUT_DIRS [OUT_DIRS ...], --out_dirs OUT_DIRS [OUT_DIRS ...]
                        user-defined output directories. Example: -o "dir1 dir2"
  -n NDISK, --ndisk NDISK
                        Number of disks to share writing (default: 2).
  --shift SHIFT         Shift the disk ID by M (default: 0).
  --only_config         Do not schedule data streaming. Schedule beam-switching only.
  -v, --verbose         Enable verbose output.
  --debug               Enable debug mode. Print the jobs without submitting
  --loop_file LOOP_FILE
                        Specify a control file that terminates the loop when the file is removed.
```