Data acquisition (DAQ) program running on beamforming servers

# Header: burstt.h defines the data structure 
* shared memory
* ring buffer
* TCP socket


# sendsocket.c :  parse input arguments and generate a TCP socket


TCP socket to shared memory daemon
sock2shmd.c : listener, defind the reaction

Implementation: 
* assign member variables of incoming socket struct to those of shared memory struct.
* the reaction of command in the share memory is implemented in wrbd*.c , with corresponding DAQ status change.


## List of socket commands

The trigger-sending command from pulse-searching server is
```
$ /home/ubuntu/rudp256/sendsocket -host [destination IP] -cmd 6 -dm [DM in pc/cc] -te [Unix time of event]
```
where the event time is the pulse arrival time at the lowest frequency (300 MHz) reported by bonsai.

Current available command are: 
* -1 : stop DAQ. terminate sock2shmd and bursttd
* 0 : pause DAQ. 
* 1 : resume DAQ if it was stopped (status = 0). If the DAQ is already running (status = 1), it will do nothing, so this can be used for trigger test.
* 2 : save baseband data over the entire ring buffer (SH: it's currently buggy, because data saving takes longer than the ring buffer depth, and the buffer seems not frozen properly.)
  * rudp16: defined in rudpd.c 
* 3 : set beam ID in beamforming mode;  '-beamid [beam ID]'
* 4 : save partial baseband data, with the blocks assigned by '-from [block ID 1] -to [block ID 2]'  , where block ID can be negative, with the same convention as Python array index.
* 5 : 
  * rudp64_wrbd_3: 
  * rudp16: undefined
* 6 : save partial baseband data along dispersed curve with given DM and arrival time;  This the main command for sending triggers.
  * rudp16: implemented in sock2shmd.c
  * rudp64_wrbd_3: implemented in wrbd.c

## List of DAQ status

The status is aligned with incoming command

* -1 : terminated
* 0 : pause
* 1 : running
* 2 : saving baseband data over the entire ring buffer
* 3 : undefined
* 4 : writing data to disks. Depending on versions, the ring buffers may get frozen during this.
* 5 : undefined
* 6 : save partial baseband data along estimated disperse pulse

# Ring buffer

/dev/hugepages/
* fpga? for rudp16
* ring? for others

note:  hugepage status


# Data naming rule

For triggered baseband data  '.trig' is appended. The timestamp is the trigger time reported by bonsai for matching events across stations.

* rudp16: defined in rudpd.c   fpga?.YYYYMMDD_hhmmssZ.bin   with timestamp in UTC
* others: wrbd.c    ring?.YYYYMMDD_hhmmssZ.bin


