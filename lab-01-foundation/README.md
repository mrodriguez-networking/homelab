# Lab 1: Foundation

**Status:** In progress. Milestone 1 of 5 complete.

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
- **RTO vs RPO:** time to recover vs data you can afford to lose. A nightly 2 AM backup means up to ~21 hours of data loss.
- **Crash-consistent vs application-consistent backups:** the QEMU Guest Agent freezes the filesystems so snapshots come out clean.
- **Restore "Unique" option:** generates a new MAC address so a test copy doesn't clash with the original.

## Next
Milestone 2: VLAN-aware bridge (802.1Q) on `vmbr0`.