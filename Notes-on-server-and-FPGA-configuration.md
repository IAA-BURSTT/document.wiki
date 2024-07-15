This page will introduce the concept of the ZCU216 RFSOC board (hereafter FPGA board) and Server configurations. The first step in the configuration is deciding the server (100G NIC) IP addresses (dest_IP). This depends on whether you want to perform bf64 or bf256 operations. The bf16 mode can piggyback on either of them. After the server dest_IP is set, we need to update the ARP table, which will be written to the FPGA ether core. Then an FPGA config file is required per FPGA board per operation mode. An overview is summarized in the figure below:

![image](https://github.com/user-attachments/assets/61a54c9f-3dff-4c1e-b729-f77261c3745b)


***


## Preparation (DHCP/dnsmasq Server)
The FPGA board is controlled through the ethernet port. A DHCP server will provide the control_IP addresses to all FPGAs connected to the same network switch. Upon receiving the new FPGA board, a custom-defined MAC address is written onto the board. A lookup table (/etc/dnsmasq.conf) is used to cement the control_IP of each board. All servers connected to this switch can talk to and control the FPGA boards. However, only one server should act as the DHCP server. The dnsmasq service should be enabled and started on this server. If more than one server on this switch runs the dnsmasq service, the FPGA control may become unstable.

To enable the service (only need to do once):
>sudo systemctl enable dnsmasq

To check the status:
>sudo systemctl status dnsmasq

To start/restart the service:
>sudo systemctl restart dnsmasq


In Fushan, 'burstt9' is acting as the DHCP server, while 'burstt1', 'burstt2', 'burstt3', and 'burstt4' are also connected to the control switch.

In Nantou, 'burstt5' is the only server and therefore serves the DHCP.


***

## Server NIC IP address (dest_ip)
One needs to decide the IP addresses based on the intended operation mode. Please refer to the summary diagram above. 

For the current BURSTT servers (burstt1 -- burstt9), the two sets of dual-port 100G NICs conventionally have the names: ens2f0np0, ens2f1np1, ens4f0np0 and ens4f1np1 (ens2 and ens4 reflect the PCIe interface used). f0np0 and f1np1 are the two ports of one NIC. Note that ens2 is associated with CPU0 and NuMA node0, while ens4 is associated with CPU1 and NUMA node1. Each NUMA node can be thought of as a mini-server that processes the data received by one NIC (both f0np0 and f1np1 ports). Therefore each node processes half the spectrum from all 4 FPGAs in bf64 mode, or 1/8 of the spectrum from all 16 FPGAs in the bf256 mode.

To set the 100G NIC IP addresses, there are several ways:
1. use '/opt/burstt/bin/set_nic_ip.sh'
edit the IP in the file and run the script (both needs sudo). 
2. use 'nmtui'
Choose 'Edit a connection' and modify each interface. Besides the <IPv4> IP setting, also check the <Ethernet> section to make sure MTU is 9216. Remember to check 'never as default route'. Save the settings (hit <OK>) and navigate back to the starting menu. Then choose 'Activate a connection' and deactivate / activate each interface (ens2 and ens4 interfaces). 

<img width="664" alt="image" src="https://github.com/user-attachments/assets/fe081567-70f5-41a2-82a9-7b558aa6e090">


***

## Configuring the FPGAs through Python (rfsoc)
