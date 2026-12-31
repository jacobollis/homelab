# Architecture

## Host

| Component | Detail |
|---|---|
| Hypervisor | Proxmox VE 9.3, single node, GRUB on UEFI, not managed by proxmox-boot-tool. My notes said legacy GRUB until an upgrade ran `grub-install` for the EFI target. |
| CPU | AMD Ryzen 9 9950X (16 cores, 32 threads) |
| Memory | 192 GB DDR5 |
| Board | ASUS ProArt X870E-Creator |
| Host console | CPU integrated graphics, so both discrete GPUs are free for passthrough |
| Uplink | Aquantia AQC113 10G, negotiating 2.5G with the switch. The bridge on it is VLAN-aware, so guests can be tagged onto any VLAN the switch port trunks. The onboard Intel I226-V is dead from a known firmware issue on this board family. |
| Power | CyberPower UPS on USB, read by NUT. The host shuts down cleanly at 20 minutes of runtime or 30 percent charge. See [Power](#power). |
| Web UI certificate | Let's Encrypt, issued and renewed by Proxmox's built-in ACME client through a DNS challenge, with a DNS token scoped to one zone. See [case study 10](case-studies.md#10-two-certificate-probes-that-could-not-fail-loudly). |
| Config tracking | etckeeper versioned `/etc` on the old monitoring container until it was destroyed in December. It is not installed on the host. An earlier version of this repo said otherwise, which was wrong. |

The host is rebuilt from scratch when needed. The last rebuild was in July 2026, after two NVMe controller hangs.

The host is powered off overnight to save electricity. That decision has consequences for scheduled jobs and for the dead-man's switch. Both are covered in [monitoring and backups](monitoring-and-backups.md).

## Power

- The host, the switch and the gateway sit on the battery outlets of one CyberPower UPS. The NAS has its own UPS, managed by DSM, which also feeds the Mac mini and the two speakers.
- NUT runs on the host in standalone mode, listening on localhost only. `upsmon` is the primary and triggers the host shutdown.
- The UPS's own low-battery thresholds were 5 minutes and 10 percent. That is too little time to stop two GPU VMs cleanly and wait on network storage. The driver now ignores the UPS's low-battery signal and raises its own at 20 minutes or 30 percent.
- At the end of a shutdown the UPS cuts its outlets and restores them when mains returns.
- Unplug test: the UPS went on battery, NUT logged it, runtime read about 60 minutes at 11 percent load, and the on-battery alert reached Telegram on a three-minute pull.
- Known limit: the ISP router is not on the UPS, so in a house-wide outage the internet goes too and no alert can leave until power returns.
- The firmware is set to power on when mains returns, read on its own settings screen, so the host should boot by itself when the UPS restores its outlets. Not yet tested: the full shutdown path end to end, which would prove that too.
- A short press of the case's power button does nothing since 29 December. A press that day, most likely a knock, shut the host down cleanly. The host's journal named the button. Holding it still cuts the power, because that is the board's own function.
- The Mac mini shuts itself down since 31 December. It asks the NAS once a minute how its UPS is, and stops below 30 percent or 10 minutes on battery, read twice in a row. No answer means it does nothing. Tried with made-up answers and one real one. A real shutdown, and the start when the power returns, are not proved.

## GPU passthrough

Two GPUs are passed through with VFIO. The host never loads a driver for either.

| GPU | Slot | Assigned to | Notes |
|---|---|---|---|
| RTX 5070 Ti | PCIEX16_1, vertical mount on a 600 mm riser rated PCIe 4.0 | llm01 only | Slot capped at Gen4 in BIOS since October 2026, closed after nine clean cold boots. The firmware's primary display is the integrated GPU, so neither card is initialised by firmware for the host. See [case study 1](case-studies.md#1-a-gpu-that-fell-off-the-bus-gen5-over-a-gen4-cable). |
| RTX 5080 | PCIEX16_2, direct | work02, the work desktop, since December 2026 | Shared by the old desktop, the editing VM and test VMs until they were destroyed ([case study 45](case-studies.md#45-tearing-down-four-gpu-vms)) |

Both x16 slots run x8/x8 with both populated.

### Sharing one GPU between several VMs

Since December one VM, work02, holds the RTX 5080. The hookscript below stays, with that VM in its list, for any second GPU VM. A Linux guest gets the NVIDIA driver before the card ([case study 47](case-studies.md#47-a-gpu-that-fell-off-the-bus-after-one-shutdown)).

Every VM that shares the RTX 5080 has it in its config. A Proxmox hookscript, `gpu-mutex.sh`, runs before any of them starts. It holds a list of VMIDs that share the card and refuses to start a VM if another VM on that list is running. It keys on VMID membership and `qm status` only. It hardcodes no PCI address, so a card can be moved between VMs by changing `hostpci` assignments without editing the script.

It only blocks starts. It performs no GPU reset, unbind or preparation.

A clone copies the hookscript line, and the script lets any VMID outside its list start freely. So a new VMID goes on the list before the clone's first start, and the refusal is proved with the clone running.

In July 2026 I reversed the two GPUs' roles by changing `hostpci` assignments only. The cards did not move physically. The script's header comment was not updated at the time and described the old mapping for two months. The lesson is in [lessons](lessons.md).

### Settings every GPU VM on this host needs

- **CPU pinning.** A GPU VM pinned to `affinity: 0-7,16-23` with 16 cores drives a physical display. Without it, a VM can pass through the card, load the driver, set a mode and train the HDMI link, and still show nothing usable. See [case study 2](case-studies.md#2-a-gpu-vm-that-did-everything-right-and-showed-nothing).
- **`options vfio_pci disable_idle_d3=1`** host-wide. Without it, a passed-through device that drops to D3cold cannot be woken when its VM restarts, and QEMU crashes on reattach.
- **Full `qm stop` and `qm start` to apply hardware config changes.** A guest reboot keeps the old QEMU process and its old config.

### USB passthrough

work02 gets the board's ASM4242 USB4 controller as a whole PCI device, gated by the same mutex as the GPU. VMs before it also took a USB Bluetooth adapter and a game controller's receiver by vendor and product ID. work02 takes neither. The UPS and the onboard Bluetooth module stay on the host.

The receiver was passed from a rear port on the chipset's USB controller. An earlier wired controller froze for about two seconds at a time through a USB switch on the passed-through USB4 controller. Moving it to a host port fixed that, but the move took both the switch and the USB4 controller out of the path, so which was at fault is not known. That controller is now retired.

In December I found the desktop VM's line for the receiver written by host port, not by ID. A port line hands the VM whatever sits in that socket when it starts. This socket was on the CPU's USB controller, the one I keep for an external drive enclosure, so plugging my USB boot drive in there would have put it into the desktop VM. I changed the line to name the receiver's ID, moved the receiver to the chipset's controller, and removed the retired controller's lines from every VM. `readlink -f /sys/bus/usb/devices/<bus-port>` names the PCI controller behind any socket.

Whole-controller passthrough hides every port on that controller from the host, whatever the connector shape. A device plugged into one of those ports powers up and never enumerates on the host. I map each physical port to its controller before plugging in anything that matters.

## Storage

Drives are always resolved by serial number. Device names such as `nvme0n1` change between boots on this host, and treating them as stable is how destructive commands hit the wrong drive.

| Drive | Pool | Holds |
|---|---|---|
| 4 TB NVMe | `pve` volume group, `local-lvm` | Host OS, llm01 and its model disk, win11-ap01 |
| 4 TB NVMe | `gaming-nvme` thin pool (name kept from its first use) | chat01 alone (the desktop and test VMs until 22 December, two more containers until the 31st) |
| 1 TB NVMe | `edit-nvme` thin pool | work02 and its model disk (the editing VM until December) |

- Thin-pool autoextend is set globally at 80 percent threshold, 20 percent growth.
- Neither 4 TB pool can autoextend. `gaming-nvme` fills its volume group, and `pve` has about 16 GB left. Since 23 December alerts watch the data and metadata use of every pool.
- LVM warns that `local-lvm` is overcommitted, because it counts each of llm01's snapshots at its disk's full size. On paper that is over 6 TiB. On 31 December the pool held 6.8% data.
- One M.2 slot is empty on purpose. Populating it takes PCIe lanes from the 5070 Ti slot.
- Monitoring runs on the NAS since December, off the host entirely ([monitoring](monitoring-and-backups.md#monitoring-design)).

### Rebalanced in December

`local-lvm` held the desktop and both test VMs and was overcommitted on paper, with no room left in its volume group. `gaming-nvme`, the same drive model, sat at 1%. Before moving anything I read the pool layout. LVM had given the larger pool 2 MiB chunks and a small metadata volume, which read 11% full at 1% data. That was fixed overhead, not a pool near its limit, and `thin_metadata_size` agreed. I set a gate to stop moving at 50% metadata.

Each VM moved stopped, with its EFI disk and TPM state, and kept every disk option. Afterwards `local-lvm` read about 6% and `gaming-nvme` about 32% data and 19% metadata. Both Windows VMs booted with their virtual TPM intact, and the desktop's first backup from the new pool was 44.9 GiB, as expected. The lab device and llm01 stayed where they were. The same pass cut the desktop and llm01 from 64 to 32 GB of RAM. Only one of the four VMs that share the RTX 5080 runs at a time, so cutting several of them lowers peak use by one VM's cut, not the sum. llm01 went back to 64 GB on 30 December, for a model that sits partly in RAM ([case study 61](case-studies.md#61-a-new-engine-behind-the-old-port)).

A separate NVMe drive in a USB enclosure is a Ventoy boot drive with checksum-verified Windows 11, Ubuntu, SystemRescue and Proxmox installers.

## Guests

### Virtual machines

| Name | OS | GPU | Role |
|---|---|---|---|
| llm01 | Ubuntu 24.04 | RTX 5070 Ti | The local AI for my apps and the chat front end. Since 30 December it runs Strata with Mistral 5 Nano at a 64K context, split between the card and RAM, with 64 GB of RAM and a disk of its own for the model. Ollama with `gpt-oss:20b` is stopped and takes over by itself if Strata fails ([case study 61](case-studies.md#61-a-new-engine-behind-the-old-port)). Also hosts Stable Diffusion WebUI Forge, which is stopped unless needed because it competes for VRAM. |
| win11-ap01 | Windows 11 Pro 26H2 | none | Intune lab device on its own Lab VLAN and firewall zone. Registered with Autopilot, Entra joined, enrolled, compliant, BitLocker on, Defender onboarded. Disposable by design. |
| win11-ap02 | none installed | none | An empty shell for MD-102 labs. |
| work02 | Kubuntu 26.04 | RTX 5080 | A simple work desktop on the TV, on the Untrusted VLAN, made awkward to game on: a small system disk, no controller, no admin rights for the daily account, and a gateway block on game and social sites. Not on the tailnet, no backup ([case study 47](case-studies.md#47-a-gpu-that-fell-off-the-bus-after-one-shutdown)). Since 27 December it also runs Strata, a local AI app that keeps part of a model on the card and the rest in RAM. For that it has 80 GB of RAM and a second disk for model files ([case study 59](case-studies.md#59-a-local-model-that-built-the-specs-mistake)). |

### Containers (LXC)

| Name | Role |
|---|---|
| chat01 | Open WebUI, a browser and phone chat front end for llm01's models. Its own container, so model work on llm01 never takes the interface down. Not on the tailnet: remote devices reach it through the NAS subnet route. llm01's firewall allows it by source address only. In the nightly backup pool and probed by monitoring. Open WebUI is pinned to a release tag and updated as a deliberate change, after a container backup and a cold copy of its database. A text-to-speech sidecar in the same compose stack reads answers aloud in Norwegian for listening practice. It publishes no port, so only Open WebUI can reach it, and it runs on CPU, leaving llm01's VRAM alone. |

### Updates

A script on the host updates chat01 and llm01. The work desktop and the Intune lab devices are left out. A systemd timer runs it on Saturday mornings, and it waits until the host has been up 10 minutes, so a run missed overnight does not start on top of the morning's catch-up backups. Every run mails its outcome, aborts included. After an OK run it keeps the newest two of its own pre-update snapshots on each VM and deletes the rest. See [case study 37](case-studies.md#37-an-update-script-that-killed-its-own-upgrade) and [case study 41](case-studies.md#41-weekly-guest-updates-with-a-report-that-cannot-be-skipped).

The host itself I upgrade by hand. On 31 December a read-only script found it on a newer kernel than my notes held. The package log showed an upgrade I had run on 23 December and not written down, the second time that month.

### Retired

Each retirement was a decision, not an accident. The reasons are in [decisions](decisions.md).

- Three gaming VMs. A game library later came back on the work desktop only, on its own unbacked disk ([decisions](decisions.md#a-game-library-on-the-desktop-on-a-disk-with-no-backup)).
- work01, the daily desktop on CachyOS, edit01, the DaVinci Resolve VM on Rocky Linux 8.10, and two Windows test VMs, all of which shared the RTX 5080. Destroyed in December 2026, the desktop and the editing VM with protected final archives ([case study 45](case-studies.md#45-tearing-down-four-gpu-vms)).
- An n8n automation container, a Terraform container and a container-image update watcher.
- mon01, the old monitoring container, destroyed in December after monitoring moved to the NAS and a soak passed ([case study 42](case-studies.md#42-retiring-the-old-monitoring-container)).
- tasks01, a Vikunja task manager I never came to use because it was off when the host was, and khoj01, Khoj's search and chat over my notes. Small apps on the NAS do both jobs. Destroyed on 31 December, after an archive of each was read to its end ([case study 63](case-studies.md#63-a-forced-sync-that-emptied-the-index)).
- A Hetzner VPS that hosted a self-hosted chat service.
- The self-hosted UniFi Network controller container. The UniFi gateway now runs the controller. The container was kept stopped for 30 days as the rollback and destroyed in November, with two final archives kept protected.
- A RHEL 10 VM used for the Intune Linux lab. The lab finished, so the VM was deleted after its Intune and Entra records were removed.

Final backup archives of destroyed guests are kept and protected from pruning.

## NAS

Synology DS1525+.

- Backup target for Proxmox, and source for the nightly offsite copy.
- Runs the monitoring stack in Container Manager since December 2026 ([monitoring](monitoring-and-backups.md#monitoring-design)).
- DSM's firewall read enabled and held no rules, so it filtered nothing. Its first rules, in December, admit Alertmanager's port from the Proxmox host alone. The gateway's zones remain the main network control in front of the NAS.
- Reverse proxy for the home services on private names, with a wildcard certificate, and host of the landing page and the status feed ([networking](networking.md#private-names-for-home-services)).
- Since late December, host of fourteen small web apps of my own, each in containers of its own behind the same proxy: personal records, planning, notes, a media archive, a public transport planner and a power page for the Proxmox host. Claude wrote the code. They run as an unprivileged user with a read-only root and every capability dropped, and listen on loopback only.
- One sign-in opens them all, through Entra ID ([case study 54](case-studies.md#54-one-sign-in-for-seven-apps-through-entra-id)). DSM's own admin page takes a Microsoft sign-in too since 30 December, by SAML, beside its password and TOTP ([case study 60](case-studies.md#60-a-saml-sign-in-that-failed-on-a-missing-signature)).
- One script installs, tests and rolls back every app ([case study 58](case-studies.md#58-fifteen-installers-replaced-by-one-script)).
- Their data is in the offsite backup's scope. The apps with a database have it copied into the backed-up share first, and the others keep their files there. A restore was proved for the first five apps on 26 December ([case study 53](case-studies.md#53-a-restore-test-that-failed-on-a-good-backup)). On 29 December the same test covered eight, and all passed but one. That one failed through a fault in the test, since corrected and not yet run again.
- Resolves through the gateway since December. Before that it used the ISP router, which my records missed for at least two months ([case study 43](case-studies.md#43-a-nas-that-resolved-through-the-isp-router-for-two-months)).
- Tailscale subnet router for the home LAN. It is not an exit node.
- On its own UPS over USB, with DSM's UPS support enabled. The status feed reads that UPS through DSM since 31 December ([monitoring](monitoring-and-backups.md#ups)).
- Keeps the Proxmox host's kernel warnings, sent over the LAN as they happen ([case study 65](case-studies.md#65-a-kernel-log-that-netconsole-could-not-carry)).
- NFS exports are scoped to the single client address that uses each one.
- Hub for Obsidian vault sync through Syncthing, which listens on the NAS's tailnet address only. A boot task restores Tailscale's kernel interface, waits for its address and restarts Syncthing, after a package update left Tailscale in userspace mode and sync stopped for nine days ([case study 32](case-studies.md#32-a-nas-update-that-silently-stopped-vault-sync-for-nine-days)).
- RAID 6 over five drives, Btrfs volume. Data scrubbing had never run when I first checked, so a drive rebuild would have been the first full read of some data in a year. The first full scrub, started by hand, completed in about six and a half hours with the pool healthy. It now runs monthly.
- The volume is encrypted with DSM's key vault set to Local, so the NAS unlocks itself at boot. That protects drives that leave the box, not a stolen running unit. The recovery key is kept outside the NAS.
- Remote shell on a non-default SSH port only. SFTP and rsync are off: an open port 22 that looked like SFTP turned out to be rsync's SSH transport, and nothing used it. No DDNS entry and no port forwards.
- Let's Encrypt certificate issued and deployed by acme.sh with a DNS challenge. The deploy step creates a throwaway admin account for each run and deletes it afterwards, so no admin password is stored in the deploy config.
