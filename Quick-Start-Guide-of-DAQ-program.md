
To start and stop data acquisition (DAQ) using utility scripts by Shih-Hao. THe scripts are intended to facilitate the operation.

The following run the script under */home/ubuntu/shwang/script*

#
## Start DAQ 
```
./initDAQ.sh bf
```
where *bf* denotes beamforming, running the default version (rudp64_wrbd_3 at LTN)

## Stop DAQ
```
./stopDAQ.sh
```



## Loading 1st Beamforming Matrix (E-W) on FPGA
>[!NOTE]
>
> *bursttd\** should be stopped before reloading 1st BFM
```
(rfsoc) [ubuntu@burstt5 python_zcu216 (master)]$  python reload_burstt5-wsh.py  bf64_300m  --freq0 300. --bfmid LTN-bf16-300MHz-20250508-b0_minus_flip   --no-reload
```
## Loading 2nd Beamforming Matrix (N-S) on server

For LTN station with 2m spacing, 
```
./set2ndBFM.sh -s 2.0 -d 1 1.511 -d 2 1.074 -d 3 1.183  --flim 300. 700. --theta '-1.6 -1.68 9.57  30.95'
```
where the delay of FPGA is given by  `-d {FPGA ID,[0,3]}  {delay in ns}`, setting 300-700 MHz frequency range,  and user-defined angles `--theta '-1.6 -1.68 9.57  30.95'` in degrees rather than default evenly-spaced ones. 

In this example, the N-S beams point toward the Sun, Crab, 3C48, PSR B0329+54 at their transit, respectively

>[!TIP]
>
>The angles can be checked with 
> `(kylin) $ obs_planner.py  sun b0329+54 crab 3c48 -d 250601 --site longtien`
