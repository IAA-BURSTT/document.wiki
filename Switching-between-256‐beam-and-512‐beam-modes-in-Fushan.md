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


### Preparation for 512-beam
1. [**burstt16, 15, 12 ,11**] reconfigure 100G IP (sudo /opt/burstt/bin/set_nic_ip_512rev.sh)
2. [**burstt16, 15, 12 ,11**] create new ring buffers (cd /home/ubuntu/burstt512; sudo ./ring_buffer.sh --rings 4 create 200; sudo ./mirror_buffer.sh --rings 4 create 100)
> * Sometimes the ring buffer creation may take a long time (>10min). When this happens, the server may need to be rebooted.
> * Each server needs 4x(200GB+100GB) = 1.2TB hugepages. This is why the 256-beam ring buffers should be removed in the section above.


### starting the burstt512 receiving programs, preprocessing, and intensity transfer

**Caution**: must create the ring buffers in the previous section first!

** Important **
> * Verify that the correct packets are being routed to the correct network interfaces (e.g. wireshark). If the DPDK process is waiting for a packet that never comes, it would be locked in the 'D' state and can not be killed. It would also prevent attempts to restart the process. The only solution seems to be rebooting the receiving server.

#### (new version v.2026-Sep-3, updated v.2026-Nov-9
0. [**burstt16, 15, 12, 11**] installation (only needs once)
> * cd /home/ubuntu/burstt512
> * sudo ./install_fushan.sh

1. [**burstt16, 15, 12, 11**] starting the burstt512 receiving program and trigger-handling
> * sudo systemctl start burstt512
> * sudo systemctl start burstt_trigger.target

2. [**burstt16, 15, 12, 11**] monitoring the packet rate and packet headers
> * (start a new terminal) cd /home/ubuntu/burstt512
> * python ./disp_rbinfo.py
>> data rate per ring = 12.2GB/s/FPGA * N_FPGA / N_orders
>> N_orders = 16; if N_FPGA = 14, then data rate = 10.675GB/s

If the data rate is not as expected. Check the packet header information to determine which FPGA needs a reload:
> * (start a new terminal) bda
> * disp_header.py --meta 128 --bf512 --ip -n 16 /dev/hugepages/ring0
> example:
>>file: /dev/hugepages/ring3\
>>#(pack_count, clk_count, reset_epoch, pps_count, order, local_ip, dest_ip)\
>>(45875216, 5872027760, 1794198484, 14, 15, '10.17.16.8', '10.17.16.47')\
>>(45875216, 5872027760, 1794198484, 14, 15, '10.17.16.9', '10.17.16.47')\
>>(45875216, 5872027760, 1794198484, 14, 15, '10.17.16.10', '10.17.16.47')\
>>(45875216, 5872027760, 1794198484, 14, 15, '10.17.16.11', '10.17.16.47')\
>>(45875216, 5872027760, 1794198484, 14, 15, '10.17.16.12', '10.17.16.47')\
>>(45875216, 5872027760, 1794198484, 14, 15, '10.17.16.13', '10.17.16.47')\
>>(45875216, 5872027760, 1794198484, 14, 15, '10.17.16.14', '10.17.16.47')\
>>(45875216, 5872027760, 1794198484, 14, 15, '10.17.16.15', '10.17.16.47')\
>>(45875216, 5872027760, 1794198484, 14, 15, '10.17.16.16', '10.17.16.47')\
>>(45875216, 5872027760, 1794198484, 14, 15, '10.17.16.17', '10.17.16.47')\
>>(49728716816, 6365275752560, 1794182215, 15913, 15, '10.17.16.18', '10.17.16.47')\
>>(45875216, 5872027760, 1794198484, 14, 15, '10.17.16.19', '10.17.16.47')\
>>(183500816, 23488104560, 1794198414, 58, 15, '10.17.16.20', '10.17.16.47')\
>>(45875216, 5872027760, 1794198484, 14, 15, '10.17.16.21', '10.17.16.47')\
>>None\
>>None

In the above case, FPGAs with local_ip=10.17.16.18 (row11) and 10.17.16.20 (row13) were incorrect. So these two FPGAs need to be reloaded, and all the packet counters reset (resetepoch). Please refer to the above section about bitcode reloading.

After reloading and resetting the counters, the receiving program needs to be restarted for the data rate and ring buffer information to display correctly.
> * sudo systemctl restart burstt512

**Check** the data rate and packet header information. **Repeat** the reload/reset process till all packet orders show the correct data rate (if the data rate is correct, there should be no error in the packet header).

3. [** burstt16 **] [optional] test saving a baseband snapshot
> * cd /home/ubuntu/burstt512/
> * ./multi_dump.py 5 -w 5 --fushan
> example:
>>[ubuntu@burstt16 burstt512 (master)]$ ./multi_dump.py 5 -w 5 --fushan\
>>starting script: Mon Nov  9 14:41:09 2026\
>>output_0000: Mon Nov  9 14:41:09 2026\
>>script finished: Mon Nov  9 14:41:14 2026

> Look for saved baseband files:
>>(bursttda) [ubuntu@burstt16 2nd_cal_261021]$ ll /burstt1{1,2,5,6}/disk*/baseband/*_20261109_0641*\
>>-rw-r--r-- 1 root root 6396313664 Nov  9 14:41 /burstt11/disk11/baseband/baseband3_order15_20261109_064109Z\
>>-rw-r--r-- 1 root root 6396313664 Nov  9 14:41 /burstt11/disk2/baseband/baseband0_order12_20261109_064109Z\
>>-rw-r--r-- 1 root root 6396313664 Nov  9 14:41 /burstt11/disk5/baseband/baseband1_order13_20261109_064109Z\
>>-rw-r--r-- 1 root root 6396313664 Nov  9 14:41 /burstt11/disk9/baseband/baseband2_order14_20261109_064109Z\
>>-rw-r--r-- 1 root root 6396313664 Nov  9 14:41 /burstt12/disk5/baseband/baseband0_order08_20261109_064109Z\
>>-rw-r--r-- 1 root root 6396313664 Nov  9 14:41 /burstt12/disk7/baseband/baseband1_order09_20261109_064109Z\
>>-rw-r--r-- 1 root root 6396313664 Nov  9 14:41 /burstt12/disk8/baseband/baseband3_order11_20261109_064109Z\
>>-rw-r--r-- 1 root root 6396313664 Nov  9 14:41 /burstt12/disk9/baseband/baseband2_order10_20261109_064109Z\
>>-rw-r--r-- 1 root root 6396313664 Nov  9 14:41 /burstt15/disk1/baseband/baseband2_order06_20261109_064109Z\
>>-rw-r--r-- 1 root root 6396313664 Nov  9 14:41 /burstt15/disk2/baseband/baseband3_order07_20261109_064109Z\
>>-rw-r--r-- 1 root root 6396313664 Nov  9 14:41 /burstt15/disk3/baseband/baseband1_order05_20261109_064109Z\
>>-rw-r--r-- 1 root root 6396313664 Nov  9 14:41 /burstt15/disk5/baseband/baseband0_order04_20261109_064109Z\
>>-rw-r--r-- 1 root root 6396313664 Nov  9 14:41 /burstt16/disk1/baseband/baseband0_order00_20261109_064109Z\
>>-rw-r--r-- 1 root root 6396313664 Nov  9 14:41 /burstt16/disk5/baseband/baseband3_order03_20261109_064109Z\
>>-rw-r--r-- 1 root root 6396313664 Nov  9 14:41 /burstt16/disk6/baseband/baseband1_order01_20261109_064109Z\
>>-rw-r--r-- 1 root root 6396313664 Nov  9 14:41 /burstt16/disk8/baseband/baseband2_order02_20261109_064109Z

4. [**burstt16, 15, 12, 11**] starting the intensity streaming
> * screen -S txudp512
> * cd /home/ubuntu/xudp.512
> * sudo ./tx_run_burstt16.sh
> * Ctrl-a d  (detach the screen)

At this point, we can directly skip to the section about receiving intensity on burstt18.

5. [**burstt16, 15, 12, 11**] [optional] monitor the receiving program
> * journalctl -t burstt512 -f
> (Ctrl-C to quit any time)

6. [**burstt16, 15, 12, 11**] [optional] monitor the trigger handling
> * journalctl -t burstt-trigger -f
> (Ctrl-C to quit any time)




##### (older version v.2026-Aug-13: burstt512 as explicit processes. newer versions will start burstt512 as a systemd service.)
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
> * python show_speed2.py (to see the intensity streaming status, Ctrl-C to quit)
4. [**burstt18**] Start bonsai
> * cd /data/run_bonsai/bf512
> * ./start_bonsai_512beams.sh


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
