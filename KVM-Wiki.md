# KVM/LibVirt Wiki
Collection of notes and links when working on this Ansible role.

## KVM/LibVirt Networking
OPNsense should be used as firewall. There are many problems reported with the network performance of OPNsense/FreeBSD in KVM virtualized environments and Inter-VLAN routing performance. I tried to find the best performance for my setup. My benchmark is iperf3 with default options and an MTU of 1500. Certainly, jumbo frames could bring the PPS down, which need to be processed, but I consider it only for special purposes as the Ceph networks.
A Linux Inter-VLAN Router/Firewall is an option behind OPNsense if the performance is too bad.

### OpenVSwitch
### OpenVSwitch with DPDK
### SR-IOV with VF passthrough
#### CARP does not work
Problem is probably the anti-spoof protection of VF. CARP sets a special MAC address in addition to the virtual IP. Tried to [disable it](https://enterprise-support.nvidia.com/s/article/howto-configure-mac-anti-spoofing-for-vms-over-sr-iov) and even set trust on my VF, but did not help.
### SR-IOV with PCI passthrough
