# Lab 1: Foundation

**Status:** In progress. Milestones 1 and 2 of 5 complete.

## Goal
Build the foundation of an enterprise-style lab on Proxmox VE: storage and backups, a VLAN-aware bridge, an OPNsense firewall with segmented VLANs, an SSH jump host, and NetBox for documentation.

## Hardware
- Minisforum MS-01 SE (i5-12600H, 32 GB RAM, 1 TB NVMe, dual 2.5GbE)
- Proxmox VE 9.3.1, host `pve01`

## Milestone 1: Storage and backups ✅

### Storage layout
| Pool | Type | Size | Holds |
|------|------|------|-------|
| `local` | Directory | ~100 GB | ISOs, backups, templates |
| `local-lvm` | LVM-thin | ~876 GB | VM disks, containers |

- **Thin provisioning:** VM disks only use space as data is written. Overprovisioning is allowed, but if the pool fills up, every VM on it freezes. Monitor Data% and Meta% with `lvs`.
- **Why separate VM disks and backups:** block storage for performance, plain files for portability, and one failing doesn't take out the other.
- **Known gap:** both pools sit on the same SSD. That isn't real 3-2-1 backup yet. An off-host backup target is planned.

### What I did
1. Downloaded OPNsense 26.7 and **verified its SHA-256 checksum** against opnsense.org before using it.
2. Uploaded the ISO to `local`.
3. Created a throwaway VM (ID 900), backed it up (snapshot mode, ZSTD), **deleted it, and restored it** from backup. Restore time was about 1 second for an empty disk.
4. Scheduled a daily backup job at 02:00 with **keep-daily = 7** retention.

### Break/fix log
**Symptom:** The Proxmox web UI timed out (ERR_TIMED_OUT), but the server was up.
**Troubleshooting (bottom-up):**
- `ping` succeeded, so Layers 1–3 were fine (TTL=64 means a Linux host)
- `Test-NetConnection -Port 8006` succeeded, but that only proves the TCP handshake
- Next step was a Layer 7 test with `curl`

**Root cause:** A browser VPN was tunneling LAN traffic out to a remote server, where 192.168.1.75 doesn't exist. PowerShell bypassed the VPN, which is why its tests worked.
**Fix:** Disabled the VPN. The long-term fix is to enable LAN bypass / split tunneling.

### Key concepts
- **RTO vs RPO:** time to recover vs data you can afford to lose. A nightly 2 AM backup means up to ~24 hours of data loss.
- **Crash-consistent vs application-consistent backups:** the QEMU Guest Agent freezes the filesystems so snapshots come out clean.
- **Restore "Unique" option:** generates a new MAC address so a test copy doesn't clash with the original.

## Milestone 2: VLAN-aware bridge ✅

### Topology
```
   Laptop
     |
   Home router (192.168.1.1)
     |
   nic0  (uplink)
     |
   vmbr0  (VLAN-aware, host management 192.168.1.75, untagged)
    /   \
 ct-a   ct-b
```

| Container | ID | IP | VLAN tag |
|---|---|---|---|
| `ct-a` | 901 | 10.0.0.1/24 | 10 |
| `ct-b` | 902 | 10.0.0.2/24 | 10, changed to 20 for the test, then back to 10 |

### What I did
1. Enabled **VLAN aware** on `vmbr0` and reviewed the pending change before applying it. It only added two lines, so the management IP and uplink were untouched:
   ```
   bridge-vlan-aware yes
   bridge-vids 2-4094
   ```
2. Applied it live and confirmed the Proxmox web UI was still reachable.
3. Built two Alpine Linux containers on `vmbr0` with no gateway, both in the same subnet.
4. Tested isolation by changing **only** the VLAN tag on `ct-b`.

![Pending change reviewed before applying](screenshots/07-vmbr0-pending-change.png)

### Verification
Ping from `ct-a` to `ct-b` (10.0.0.2):

| Test | ct-a | ct-b | Result |
|---|---|---|---|
| Baseline | VLAN 10 | VLAN 10 | 0% loss, TTL 64, ~0.05 ms |
| Change the tag | VLAN 10 | VLAN 20 | **100% loss** |
| Change it back | VLAN 10 | VLAN 10 | 0% loss |

The IPs and subnet never changed, so the VLAN tag was the only cause.

![Same VLAN: ping works](screenshots/12-ping-same-vlan-success.png)
![Different VLANs: ping fails](screenshots/14-ping-different-vlan-fail.png)

### Key concepts
- **A Linux bridge is a virtual switch.** `nic0` is its uplink, and the IP on `vmbr0` works like an SVI on a Cisco switch.
- **A VLAN tag on a guest NIC acts like an access port.** The guest doesn't know about the tag; the bridge handles it.
- **VLANs separate broadcast domains.** Two hosts in the same subnet still can't reach each other from different VLANs, because ARP broadcasts don't cross between them.
- **Getting between VLANs takes a router.** OPNsense will do that in the next milestone.
- **Out-of-band access:** a bad change to `vmbr0` could cut off the web UI, so the fallback is a monitor and keyboard on the host.

## Next
Milestone 3: OPNsense firewall with routing between VLANs.
