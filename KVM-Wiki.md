# KVM/LibVirt Wiki
Collection of notes and links when working on this Ansible role.

Tests were done with kernel `Linux mnbox01 6.11.0-26-generic #26~24.04.1-Ubuntu SMP PREEMPT_DYNAMIC Thu Apr 17 19:20:47 UTC 2 x86_64 x86_64 x86_64 GNU/Linux`.

## KVM/LibVirt Networking
OPNsense should be used as firewall. There are many problems reported with the network performance of OPNsense/FreeBSD in KVM virtualized environments and Inter-VLAN routing performance. I tried to find the best performance for my setup. My benchmark is iperf3 with default options and an MTU of 1500. Certainly, jumbo frames could bring the PPS down, which need to be processed, but I consider it only for special purposes as the Ceph networks.
A Linux Inter-VLAN Router/Firewall is an option behind OPNsense if the performance is too bad.

CARP is mandatory for me, because I want to run the firewall in HA.

#### Baseline:
| iperf3 hypervisor1 - hypervisor2 | (-P1) | -P4 | -P16 |
| --- | --- | --- | --- |
82599ES PF+OVS VLAN | 9.4Gb/s | 9.4Gb/s | 9.4Gb/s |
82599ES VF+SR-IOV VLAN | 9.4Gb/s | 9.4Gb/s | 9.4Gb/s |

#### Link:
* https://wiki.ubuntu.com/vlan `sudo ip link add link eth1 name eth1.10 type vlan id 10`

### OpenVSwitch
The setup is in the Ansible role.

#### Performance:
| iperf3 I226-V | queues | (-P1) | -P4 | -P16 |
| --- | --- | --- | --- | --- |
Linux VM - OPNsense VM   | 128 | 3.6Gb/s | 5.6Gb/s | 6.9Gb/s |
Linux VM - OPNsense VM   | 4   | 3.4Gb/s | 6.7Gb/s | **7.0Gb/s** |
hypervisor - Linux VM    | 4   | 31.8Gb/s | 31.1Gb/s | 28.8Gb/s |
hypervisor - OPNsense VM | 4   | 3.2Gb/s | 7.6Gb/s | **8.7Gb/s** |
Linux VM - OPNsense VM   | 1   | 3.2Gb/s | 2.8Gb/s | 2.2Gb/s |
hypervisor - Linux VM    | 1   | 33.3Gb/s | **34.6Gb/s** | 32.2Gb/s |
hypervisor - OPNsense VM | 1   | 3.4Gb/s | 3.1Gb/s | 3.0Gb/s |

| iperf3 82599ES VF | queues | (-P1) | -P4 | -P16 |
| --- | --- | --- | --- | --- |
Linux VM - OPNsense VM   | 4 | 3.8Gb/s | 6.7Gb/s | 7.0Gb/s |
hypervisor - Linux VM    | 4 | 33.1Gb/s | 31.6Gb/s | 28.9Gb/s |
hypervisor - OPNsense VM | 4 | 3.3Gb/s | 7.7Gb/s | 8.9Gb/s |

Didn't get hypervisor1 - hypervisor2 traffic working with OpenVSwitch on VF. Functionality is lost as soon as `ovs-vsctl add-port` of the device to an OpenVSwitch bridge. Probably anti-spoof protection. `spoofchk off` and `trust on` did not help. CARP works (iperf3 on the CARP IP, no failover).

Didn't get hypervisor1 - hypervisor2 traffic working with OpenVSwitch on PF, if VFs are present.

| iperf3 82599ES PF | queues | (-P1) | -P4 | -P16 |
| --- | --- | --- | --- | --- |
Linux VM - OPNsense VM*   | 4 | 2.7Gb/s | 5.3Gb/s | 5.6Gb/s |
hypervisor1 - Linux VM    | 4 | 33.1Gb/s | 31.0Gb/s | 28.6Gb/s |
hypervisor1 - OPNsense VM* | 4 | 3.3Gb/s | 6.9Gb/s | 7.7Gb/s |
hypervisor2 - Linux VM    | 4 | 9.4Gb/s | 9.4Gb/s | 9.4Gb/s |
hypervisor2 - OPNsense VM* | 4 | 2.5Gb/s | 5.1Gb/s | 6.7Gb/s |
Linux VM - OPNsense VM**   | 4 | 2.4Gb/s | 5.4Gb/s | 5.6Gb/s |
hypervisor1 - OPNsense VM** | 4 | 3.3Gb/s | 5.0Gb/s | 7.7Gb/s |
hypervisor2 - OPNsense VM** | 4 | 4.0Gb/s | 4.4Gb/s | 6.6Gb/s |
Linux VM - OPNsense VM   | 4 | 2.9Gb/s | 5.3Gb/s | 5.6Gb/s |
hypervisor1 - OPNsense VM | 4 | 3.3Gb/s | 6.9Gb/s | 7.8Gb/s |
hypervisor2 - OPNsense VM | 4 | 3.3Gb/s | 5.3Gb/s | 6.5Gb/s |

The first set (*) of runs with OPNsense were done with hardware offloading disabled. The second set (**) has hardware offloading enabled, no reboot. The third set is after a reboot.

#### Libvirt settings:
```
virsh net-define trans_libvirt_net.xml
virsh net-start trans
virsh net-autostart trans

cat trans_libvirt_net.xml
<?xml version="1.0" encoding="utf-8"?>
<network>
  <name>trans</name>
  <forward mode="bridge"></forward>
  <bridge name="trans"></bridge>
  <virtualport type="openvswitch"></virtualport>
  <portgroup name="devtransfer">
    <vlan>
      <tag id="3755"></tag>
    </vlan>
  </portgroup>
  <portgroup name="prodtransfer">
    <vlan>
      <tag id="3255"></tag>
    </vlan>
  </portgroup>
</network>
```

```
...
    </interface>
    <interface type='network'>
      <mac address='52:54:ac:19:ff:01'/>
      <source network='trans' portgroup='prodtransfer'/>
      <model type='virtio'/>
      <driver name='vhost' queues='128'/>
      <address type='pci' domain='0x0000' bus='0x05' slot='0x00' function='0x0'/>
    </interface>
...
```


#### Links:
* https://docs.openvswitch.org/en/latest/howto/kvm/
* https://blog.scottlowe.org/2012/10/19/vlans-with-open-vswitch-fake-bridges/

### OpenVSwitch with DPDK
Did some manual tests. Mostly followed this [HowTo](https://documentation.ubuntu.com/server/how-to/networking/dpdk-with-open-vswitch/index.html). 

* Seems a little outdated and incomplete: `ovs-vsctl set Open_vSwitch . "other_config:dpdk-extra=--pci-whitelist=0000:04:00.0"` has to be `ovs-vsctl set Open_vSwitch . "other_config:dpdk-extra=-a=0000:04:00.0"`. 
* [Hugepages](https://help.ubuntu.com/community/KVM%20-%20Using%20Hugepages) is required.
* The device has to be detached from the Intel driver and attached to the vfio-pci driver first.
Anyway, it failed for "Intel Corporation Ethernet Controller I226-V (rev 04)" but worked for a VF of "Intel Corporation 82599ES 10-Gigabit SFI/SFP+ Network Connection (rev 01)". Found "pci=realloc=on", so my hypervisor grub cmd line was `GRUB_CMDLINE_LINUX_DEFAULT="quiet splash intel_iommu=on iommu=pt pci=realloc=on quiet nosplash"`. Did not help for me.
* I got [kernel_lockdown.7 error messages](https://access.redhat.com/solutions/6969947), so I had to disable Secure Boot in the BIOS.
* The directory "/var/run/vhostuserclient/" has to created and chown to libvirt `drwxr-xr-x  2 libvirt-qemu kvm      80 Jun 22 18:38 vhostuserclient` (found hints to run qemu/libvirt as root, but I don't like this for security reasons).

**Performance with DPDK was bad** (Linux VM to OPNsense VM: 5.3Gb/s (-P2 and -P16 worse results), hypervisor to Linux VM: 4.0Gb/s, hypervisor to OPNsense VM: 3.16Gb/s). Maybe my CPU-pinning and hugepage configuration (2M instead 1G) was not correct. Not sure if all the NUMA settings matter since I run on a Core i3 (single CPU without NUMA).
**CARP works.**

#### Libvirt settings:

```
...
  <memory unit='KiB'>6144000</memory>
  <currentMemory unit='KiB'>6144000</currentMemory>
  <memoryBacking>
    <hugepages>
      <page size='2048' unit='KiB'/>
    </hugepages>
    <locked/>
    <source type='file'/>
    <access mode='shared'/>
    <allocation mode='immediate' threads='2'/>
    <discard/>
  </memoryBacking>
  <vcpu placement='static'>4</vcpu>
  <resource>
    <partition>/machine</partition>
  </resource>
  <os>
    <type arch='x86_64' machine='pc-q35-8.2'>hvm</type>
  </os>
...
    <interface type='vhostuser'>
      <mac address='52:54:ac:19:ff:01'/>
      <source type='unix' path='/var/run/vhostuserclient/vhost-prod-fw01' mode='server'/>
      <target dev='vhost-prod-fw01'/>
      <model type='virtio'/>
      <driver name='vhost' queues='128'/>
      <alias name='net4'/>
      <address type='pci' domain='0x0000' bus='0x0e' slot='0x00' function='0x0'/>
    </interface>
...
```

#### Links:
* https://docs.openvswitch.org/en/latest/howto/dpdk/
* https://www.intel.com/content/www/us/en/developer/articles/technical/using-open-vswitch-with-dpdk-for-inter-vm-nfv-applications.html
* https://github.com/openvswitch/ovs/blob/main/Documentation/intro/install/dpdk.rst
* https://libvirt.org/formatdomain.html#cpu-tuning
* https://libvirt.org/formatdomain.html#memory-backing

### SR-IOV with VF passthrough

| iperf3 82599ES VF | queues | (-P1) | -P4 | -P16 |
| --- | --- | --- | --- | --- |
hypervisor2 NIC1 - Linux VM@hypervisor2 NIC1 | 4 | 11.6Gb/s | 11.6Gb/s | 11.6Gb/s |
hypervisor2 NIC2 - Linux VM@hypervisor2 NIC1 | 4 | 9.4Gb/s | 9.4Gb/s | 9.4Gb/s |
hypervisor1 NIC2 - Linux VM@hypervisor2 NIC1 | 4 | 9.4Gb/s | 9.4Gb/s | 9.4Gb/s |
Linux VM@hypervisor1 NIC2 - Linux VM@hypervisor2 NIC1 | 4 | 9.4Gb/s | 9.4Gb/s | 9.4Gb/s |
hypervisor2 NIC1 - OPNsense@hypervisor2 NIC1 | 4 | 1.9Gb/s | 4.6Gb/s | 6.5Gb/s |
hypervisor2 NIC2 - OPNsense@hypervisor2 NIC1 | 4 | 3.1Gb/s | 5.6Gb/s | 6.7Gb/s |
hypervisor1 NIC2 - OPNsense@hypervisor2 NIC1 | 4 | 2.6Gb/s | 5.4Gb/s | 8.6Gb/s |
Linux VM@hypervisor2 NIC1 - OPNsense@hypervisor2 NIC1 | 4 | 2.5Gb/s | 4.7Gb/s | 5.1Gb/s |
Linux VM@hypervisor1 NIC2 - OPNsense@hypervisor2 NIC1 | 4 | 2.0Gb/s | 5.9Gb/s | 5.5Gb/s |


#### CARP does not work
Problem is probably the anti-spoof protection of VF. CARP sets a special MAC address in addition to the virtual IP. Tried to [disable it](https://enterprise-support.nvidia.com/s/article/howto-configure-mac-anti-spoofing-for-vms-over-sr-iov) and even set `trust on` my VF, but did not help.

#### Libvirt:

```
<network>
  <name>te1</name>
  <uuid>c5e1e314-1cd1-4af0-90b9-f1b3a8fb0bb1</uuid>
  <forward mode='passthrough'>
    <pf dev='te1'/>
  </forward>
</network>
```

```
    <interface type='network'>
      <mac address='52:54:ac:19:ff:02'/>
      <source network='te1'/>
      <vlan>
        <tag id='3255'/>
      </vlan>
      <model type='virtio'/>
      <driver name='vhost' queues='4'/>
      <address type='pci' domain='0x0000' bus='0x04' slot='0x00' function='0x0'/>
    </interface>
```

### SR-IOV with PCI passthrough

These tests pass one 10Gb-NIC into the OPNsense VM on hypervisor1, so the data has always to run via the 10Gb-Switch. The "distance" to hypervisor2 and the second 10Gb-NIC on hypervisor1 should be the same, however using the second port of the network card is a bit slower with small number of streams.

| iperf3 82599ES  | (-P1) | -P4 | -P16 |
| --- | --- | --- | --- |
hypervisor1 NIC2 - OPNsense VM*@hypervisor1 NIC1 | 2.9Gb/s | 8.9Gb/s | 9.4Gb/s |
hypervisor2 NIC1 - OPNsense VM*@hypervisor1 NIC1 | 4.3Gb/s | 9.4Gb/s | 9.4Gb/s |
hypervisor2 NIC1 - OPNsense VM@hypervisor1 NIC1  | 3.8Gb/s | 4.9Gb/s | 9.0Gb/s |
hypervisor2 NIC1 - OPNsense VM*@hypervisor1 NIC1 (CARP IP) | 4.4Gb/s | 9.4Gb/s | 9.4Gb/s |
hypervisor2 NIC1 - OPNsense VM@hypervisor1 NIC1 (CARP IP) | 3.7Gb/s | 5.2Gb/s | 9.0Gb/s |
Linux VM@hypervisor2 NIC1 - OPNsense VM*@hypervisor1 NIC1 | 4.1Gb/s | 9.1Gb/s | 9.4Gb/s |
Linux VM@hypervisor1 NIC2 - OPNsense VM*@hypervisor1 NIC1 | 2.7Gb/s | 8.2Gb/s | 9.4Gb/s |
Linux VM@hypervisor2 NIC1 - OPNsense VM*@hypervisor1 NIC1 (CARP IP) | 4.3Gb/s | 9.3Gb/s | 9.4Gb/s |
Linux VM@hypervisor1 NIC2 - OPNsense VM*@hypervisor1 NIC1 (CARP IP) | 2.2Gb/s | 8.3Gb/s | 8.8Gb/s |
Linux VM vlanA@hypervisor2 NIC1 - OPNsense VM*@hypervisor1 NIC1 - Linux VM vlanB@hypervisor2 NIC2| 6.2Gb/s - 8.3Gb/s | 9.3Gb/s | 9.4Gb/s |
Linux VM vlanA@hypervisor2 NIC1 - OPNsense VM+Zenarmor@hypervisor1 NIC1 - Linux VM vlanB@hypervisor2 NIC2| 7.7Gb/s | 9.4Gb/s | 9.4Gb/s |
Linux VM vlanA@hypervisor2 NIC1 - OPNsense VM+Zenarmor Protect@hypervisor1 NIC1 - Linux VM vlanB@hypervisor2 NIC2| 3.0Gb/s | 3.0Gb/s | 2.7Gb/s |
Linux VM vlanA@hypervisor2 NIC1 - OPNsense VM+Zenarmor Protect+IDS@hypervisor1 NIC1 - Linux VM vlanB@hypervisor2 NIC2| 2.3Gb/s | 2.8Gb/s | 2.7Gb/s |
Linux VM vlanA@hypervisor2 NIC1 - OPNsense VM+IDS@hypervisor1 NIC1 - Linux VM vlanB@hypervisor2 NIC2| 7.9Gb/s | 9.4Gb/s | 9.4Gb/s |

The first test (*) is with all offloading features enabled, the second is disabled. Hardware offloading is clearly better and with four parallel streams line-rate between the hypervisors can be achieved. CARP works.
The Linux VM is running with SR-IOV VF passthrough.

The last set of tests is Inter-VLAN routing. The native OPNsense performance is close to line-rate. The impact of Zenarmor (and turning hardware offloading of, as it is required) is negligible if the two VLANs are in the same zone, but quite significant between zones.
I enabled IDS with all open source rules. It keeps deactivating itself - not sure if the numbers are meaningful. Later, I read that Zenarmor and IDS can not be on the same interface. The line with IDS but without Zenarmor has the Zenarmor engine stopped, not uninstalled.

| iperf3 | (-P1) | -P4 | -P16 |
| --- | --- | --- | --- |
Linux VM@hypervisor1 NIC2 - OPNsense VM+Zenarmor@hypervisor1 NIC1 (82599ES CARP IP) | 3.3Gb/s | 7.1Gb/s | 8.4Gb/s |
Linux VM@hypervisor1 NIC2 - OPNsense VM@hypervisor2 NIC4 (I226-V CARP IP) | 2.3Gb/s | 2.4Gb/s | 2.4Gb/s |
Linux VM@hypervisor1 NIC2 - OPNsense VM*@hypervisor2 NIC4 (I226-V CARP IP) | 2.4Gb/s | 2.4Gb/s | 2.4Gb/s |
Linux VM@hypervisor1 NIC2 - OPNsense VM+Zenarmor@hypervisor1 NIC1 (82599ES CARP IP after failback) | 2.9Gb/s | 7.7Gb/s | 8.1Gb/s |

CARP also works with different network adapters/speeds.

#### LibVirt:

```
virsh nodedev-list | grep pci
lspci
virsh nodedev-dumpxml pci_0000_01_00_0
virsh edit prod-fw01
virsh nodedev-dettach pci_0000_01_00_0
```

```
<domain type='kvm'>
...
  <devices>
...
    <hostdev mode='subsystem' type='pci' managed='yes'>
      <source>
        <address domain='0x0000' bus='0x01' slot='0x00' function='0x0'/>
      </source>
      <address type='pci' domain='0x0000' bus='0x01' slot='0x00' function='0x0'/>
    </hostdev>
...
  </devices>
</domain>
```

#### Links:
* https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/5/html/virtualization/chap-virtualization-pci_passthrough

### Conclusions

There is quite a bit of discussion, if it is a good idea to virtualize firewalls. In an enterprise setup, I tend to agree, that one should invest in dedicated hardware. I like to run everything which is critical for my network in HA, also to learn about HA setups. So IMHO firewalls/routers should run in a HA setup. In a home lab I think it is an overkill to have two devices for an active/passive production firewall, two more devices for a development firewall HA cluster and even more devices for other critical network services. The only economic and ecologic decision, which gives the desired level of HA, is to run the firewall clusters on two devices in a virtualized setup. Certainly, I think it is better to carefully select which other VMs run on these two hypervisors for security reasons (i.e. no VMs with user access or which are accessible from the internet - a VPN server might be the exception).

OPNsense is not easy to run in an virtualized environment, as the FreeBSD virtio drivers do not perform as well as those on Linux. I like OpenVSwitch a lot, because it is very flexible to configure and gives great performance on Linux. However, it is not really an option with OPNsense/FreeBSD if one always aims for near-line-rate performance. I read this before and thought SR-IOV with passing VF to OPNsense would be the best solution, having many VFs per device and distribute them between the VMs. As I do not expect lots of inter-VM traffic on a single firewall hypervisor, I do not consider it a major drawback that all traffic has to run via the switch. On Linux such a setup gives line-rate performance, but according to my tests not on OPNsense/FreeBSD. I failed to disable anti-spoof protection fully on VFs, which is a showstopper for HA setups with CARP. Maybe Nvidia/Mellanox cards are the better choice here.

So the only networking solution I have tested, which gives good performance with OPNsense/FreeBSD is to pass through a full network interface to the BSD VM. VLANs have to be managed inside the firewall, which I consider a bit less secure than passing through virtual network interfaces or VFs which have only access to one VLAN each. No generous trunk configuration on the switch is permitted in such a setup. CARP works fine and it is even possible to have different NICs for the active/passive firewall VMs in a HA setup as far as I tested. I consider it a waste of resources to dedicate a 10Gb-NIC for a passive firewall VM, which is 90+% of the time in CARP-backup mode and transferring almost no traffic. I can live with the drop of network bandwidth to about 2.5Gb/s in relatively rare failure scenarios. It is still much faster than the internet connection and can only be saturated by several VMs on different hypervisors, which are limited to 2.5Gb/s each in my current setup.

My current plan is to use NICs on the two firewall hypervisors as follows:

|     | 10Gb NIC pass-through | 2.5Gb NIC pass-through | 10Gb NIC SR-IOV VFs | 2.5Gb NIC OpenVSwitch |
| --- | --- | --- | --- | --- |
| hypervisor1 | prod-fw01 (OPNsense) | dev-fw01 (OPNsense) | IO-intensive Linux VMs | Mgmt (+ Linux VMs) |
| hypervisor2 | dev-fw02 (OPNsense) | prod-fw02 (OPNsense) | IO-intensive Linux VMs | Mgmt (+ Linux VMs) |

By that both CARP-master firewalls, prod-fw01 and dev-fw02, operate near 10Gb line-rate most of the time. In case of a failure/re-installation/reboot of one of the hypervisors the limited bandwidth of the affected network has to be accepted. This leaves a 10Gb NIC for other (Linux-) VMs on each hypervisor, probably using SR-IOV VFs for best performance. The second 2.5Gb NIC I would dedicate to hypervisor and maybe VM management networks. The firewall management network does not require CARP in my setup (I want to reach each firewall individually. The upstream Fritz!Box on the WAN/DMZ network is the default gateway for firewalls). OpenVSwitch is my choice here, also for consistency with the other hypervisors, which have 2.5Gb NICs (without SR-IOV VF support) only.

My initial idea, when seeing the poor virtio performance of OPNsense, to have a Linux-router layer for inter-VLAN traffic behind the OPNsense firewalls, I can drop with this setup. I think splitting the functionality between OPNsense and Linux would have complicated the routing and firewalling significantly.

I like the idea to have Zenarmor as a NGFW between the WAN/DMZ VLANs and the "internal" VLANs. It is too performance-costly for me, for traffic between internal VLANs, but I am willing to accept the drop in speed for the added security at the interface between internal and external VLANs (mostly the devices on the external VLANs are at 1Gb NICs, few at 2.5Gb NICs anyway). An open point for me is how to deal with Zenarmor's pricing policy that a HA setup requires a business license, I am not going to pay for. One option is to have Zenarmor only on the CARP-master firewalls (those with the 10Gb NIC) and accept the decreased security in rare fail-over scenarios. The second option is to run Zenarmor on all firewalls, but without state-synchronization between the HA peers. This would lead to interrupted TCP connections in a fail-over scenario, which need a little time to be re-established, but this is also acceptable for me. Probably a central elastic search cluster is better than running two or four ES instances, one for each Zenarmor instance, even if the latency is a bit higher.

Another open point is if it makes sense for me to run an IDS/IPS (on the VLANs without Zenarmor, when it can not be combined).

When buying the bare-bones for the firewall hypervisors, it was tempting to fill both M.2 slots with NVMe disks. The idea is to have Ceph OSD VMs running for the Kubernetes clusters, profiting from the 10Gb NIC, while all other nodes have only a (dedicated) 2.5Gb network for Ceph. Certainly, this is again a budget decision for a home lab with mini PCs, not for enterprise networks with real servers. I will see how much the Ceph clusters impact the firewall performance.
