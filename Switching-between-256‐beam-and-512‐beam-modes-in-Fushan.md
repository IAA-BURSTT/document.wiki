## To 512-beam mode

### Stopping 256-beam mode
1. [**burstt18**] stop bonsai (pkill python2), stop rxudp (sudo killall rxudp)
2. [**burstt16**] stop bursttd256 (cd /home/ubuntu/rudp256_300m; ./multi_dump.py -1 --fushan)
3. [**burstt16, 15, 12, 11**] stop txudp (sudo killall txudp)
4. [**burstt16, 15, 12, 11**] disable the intensity-related cron jobs for user **ubuntu** (crontab -e; comment out the following two lines)
> 30 23 * * * ssh localhost ". /burstt11/disk1/at_script/at_rebin_inten.sh"\
> 00 15 * * * . /burstt11/disk1/at_script/at_CygA.sh
5. [**burstt16, 15, 12, 11**] remove scheduled at jobs for user **ubuntu** (atq | awk '{print $1}' | xargs -r atrm)
6. [**burstt16, 15, 12, 11**] stopping intensity streaming jobs (kill `pgrep -f intensity2disk256`)
7. [**burstt16, 15, 12, 11**] check and kill any processes still accessing the hugepages ring buffer (sudo lsof /dev/hugepages)
8. [**burstt16, 15, 12, 11**] remove the ring buffer files (sudo rm -f /dev/hugepages/ring?)


### Preparation for 512-beam
1. [**burstt16, 15, 12 ,11**] reconfigure 100G IP (sudo /opt/burstt/bin/set_nic_ip_512rev.sh)
2. [**burstt16, 15, 12 ,11**] create new ring buffers (cd /home/ubuntu/burstt512; sudo ./ring_buffer.sh --rings 4 create 200; sudo ./mirror_buffer.sh --rings 4 create 100)
> * Sometimes the ring buffer creation may take a long time (>10min). When this happens, the server may need to be rebooted.
> * Each server needs 4x(200GB+100GB) = 1.2TB hugepages. This is why the 256-beam ring buffers should be removed in the section above.


### loading 512-beam bitcode
1. [**burstt15 (rfsoc)**] enable the rfsoc python environment in a terminal, if it is not yet done (rfsoc)
2. [**burstt15 (rfsoc)**] cd /data/rfsoc/python_zcu216; source ./command_bf512.sh
3. [**burstt15 (rfsoc)**] start another terminal and enable the rfsoc env for interactive python (rfsoc)
> * python -i config_arp/zcu_newcontrol.py
> * f256 = connect(pre['fushan'])
> * status(f256)
> * resetepoch(f256)
> * status(f256)
4. [**burstt15 (rfsoc)**] optional: go to the first rfsoc terminal and check the spectra
> * ./zcu216_accum_spec_16inp.py fus --ylim 35 90 -q -d
> * ./zcu216_quant_spec_32beams.py fus -q -d


### starting the burstt512 receiving programs, preprocessing, and intensity transfer
#### (older version v.2026-Aug-13: burstt512 as explicit processes. newer versions will start burstt512 as a systemd service.)
1. [**burstt16, 15, 12, 11**] replace the server <ID> in the commands below
> * screen -S burstt512
> * cd /home/ubuntu/burstt512; sudo ./submit.sh.burstt16
> * Ctrl-a d  (detach the screen)
> * screen -S txudp512
> * cd /home/ubuntu/xudp.512
> * sudo ./tx_run_burstt16.sh
> * Ctrl-a d  (detach the screen)
> * cd /home/ubuntu/burstt512; ./start_trigger.py

** Important **
> * Verify that the correct packets are being routed to the correct network interfaces. If the process is waiting for a packet that never comes, it would be locked in the 'D' state and can not be killed. It would also prevent attempts to restart the process. The only solution seems to be rebooting the receiving server.

2. [**burstt12**] special treatment of trigger for burstt12 only
> * (as user ubuntu) cd /home/ubuntu/burstt512; ./stop_trigger.py
> * (start a new terminal) ssh <your_id>@burstt12
> * cd /home/ubuntu/burstt512; ./start_trigger.py


### receiving intensity and starting bonsai search
1. [**burstt18**] Reconfigure 100G network. Only needs to be done once after reboot. (cd /home/ubuntu/xudp.512; sudo ./net_setup.sh)
2. [**burstt18**] Create ring buffer. Also only needs to be done once after reboot. (sudo ./ring_buffer.sh create 250)
3. [**burstt18**] Receiving intensity
> * screen -S rxudp512
> * cd /home/ubuntu/xudp.512
> * sudo ./rx_run.sh
> * Ctrl-a d (detach the screen)


### testing triggers and saving intensities
1. [**burstt16**] save a baseband snapshot
> * cd /home/ubuntu/burstt512; ./multi_dump.py 5 -w 5 --fushan\
> actually runs /home/ubuntu/rudp256_300m/sendsocket\
> will save baseband data in /burstt1?/disk*/baseband/\
> example: /burstt11/disk11/baseband/baseband1_order13_20261020_151300Z

2. [**burstt16, 15, 12, 11**] save some intensity snapshots
> * cd /burstt11/disk1/at_script
> * example script: at_inten512_test.sh (copy and modify this script for a test)
> * source at_inten512_test.sh (on each server)\
> will save 16k channel intensity snapshots in /burstt1?/disk*/intensity/
