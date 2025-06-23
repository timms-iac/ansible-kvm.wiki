# KVM/LibVirt Wiki
Collection of notes and links when working on this Ansible role.

## KVM/LibVirt Networking
OPNsense should be used as firewall. There are many problems reported with the network performance of OPNsense/FreeBSD in KVM virtualized environments and Inter-VLAN routing performance. I tried to find the best performance for my setup. My benchmark is iperf3 with default options and an MTU of 1500. Certainly, jumbo frames could bring the PPS down, which need to be processed, but I consider it only for special purposes as the Ceph networks.
A Linux Inter-VLAN Router/Firewall is an option behind OPNsense if the performance is too bad.

CARP is mandatory for me because I want to run the firewall in HA.

### OpenVSwitch

https://docs.openvswitch.org/en/latest/howto/kvm/

### OpenVSwitch with DPDK
Followed this [HowTo](https://documentation.ubuntu.com/server/how-to/networking/dpdk-with-open-vswitch/index.html). Seems a little outdated and incomplete:
`ovs-vsctl set Open_vSwitch . "other_config:dpdk-extra=--pci-whitelist=0000:04:00.0"`
has to be
`ovs-vsctl set Open_vSwitch . "other_config:dpdk-extra=-a=0000:04:00.0"`. [Hugepages](https://help.ubuntu.com/community/KVM%20-%20Using%20Hugepages) is required and the device has to be detached from the Intel driver and attached to the vfio-pci driver first.
Anyway, it failed for "Intel Corporation Ethernet Controller I226-V (rev 04)" but worked for a VF of "Intel Corporation 82599ES 10-Gigabit SFI/SFP+ Network Connection (rev 01)".
I got [kernel_lockdown.7 error messages](https://access.redhat.com/solutions/6969947), so I had to disable Secure Boot in the BIOS.

* https://docs.openvswitch.org/en/latest/howto/dpdk/
* https://www.intel.com/content/www/us/en/developer/articles/technical/using-open-vswitch-with-dpdk-for-inter-vm-nfv-applications.html
* https://github.com/openvswitch/ovs/blob/main/Documentation/intro/install/dpdk.rst

### SR-IOV with VF passthrough
#### CARP does not work
Problem is probably the anti-spoof protection of VF. CARP sets a special MAC address in addition to the virtual IP. Tried to [disable it](https://enterprise-support.nvidia.com/s/article/howto-configure-mac-anti-spoofing-for-vms-over-sr-iov) and even set trust on my VF, but did not help.

### SR-IOV with PCI passthrough
