# Monitoring and backups

## Monitoring design

Since December 2026 the monitoring stack runs on the NAS, off the host it watches ([case study 36](case-studies.md#36-moving-monitoring-off-the-host-it-watches)). The NAS runs around the clock on its own UPS. Until then it lived in mon01, a container on its own drive inside the host. That survived a failed host drive but went dark whenever the host was off, which is most nights. The soak passed on 17 December, and mon01 was destroyed with a protected final archive ([case study 42](case-studies.md#42-retiring-the-old-monitoring-container)).

| Component | Role |
|---|---|
| Prometheus | Scrapes the host, the Proxmox API, the NAS and its web apps, llm01, the GPU exporter, the UPS exporter, the gateway reader and the exit nodes. Listens on the NAS's loopback only |
| Alertmanager | Routes alerts to a Telegram bot. The NAS firewall admits its port from the Proxmox host alone |
| blackbox_exporter | HTTP, TLS and ICMP probes |
| Proxmox exporter | Guest and storage state from the Proxmox API |
| Grafana | Five dashboards behind the NAS's reverse proxy on a private name: the overview, the network, the exit nodes, outside services and a page for the phone. Microsoft sign-in since 29 December, and a read-only viewer account |
| Gateway reader | A small read-only exporter for the UniFi gateway (below) |
| Healthchecks.io | An external dead-man's switch on the alert path |
| Status feed | A read-only summary for phone widgets (below) |

The containers run in Synology's Container Manager, pinned to the versions mon01 ran. Data lives in named volumes, because the share's access control refused writes by the containers' user. Rule edits reload with SIGHUP. The two main config files are bind-mounted as single files, so after editing either I restart that container and read the file inside it: an in-place edit replaces the file, and the container keeps the old one.

85 rules over 42 targets, covering the alert path itself, availability, storage, SMART, thermal, power, both GPUs, the local model, application probes, NAS backup space, backup coverage and age, certificates, NVMe bus drops, NVMe kernel errors, the gateway, silences, the mail domain's MX record, the status feed, the offsite backup, stale readings, due dates, vault sync, the switch ports, the exit nodes, the host's kernel log, and the web apps on the NAS and their nightly database copies.

How each alert is proved has changed. The earlier alerts were proved end to end: invert or redirect the condition, watch it fire and resolve on Telegram, then set it back in the same sitting and grep the rule file. Since December every new or changed rule is unit-tested with promtool against data that should and should not fire it, and the old rule is run through the same test first. Most rules added since 23 December are proved in unit tests only. Of those, the MX record and status feed alerts were drilled through to Telegram, and all three due-date alerts and one for the media archive have reached it on real events. The rest have not been seen on the phone. Proving that an alert fires does not prove it fires on the right event ([case study 35](case-studies.md#35-two-alert-rules-that-fired-on-the-wrong-event)). A rule can also read a metric that does not exist and never fire at all ([case study 51](case-studies.md#51-seven-drive-alerts-that-could-never-fire)).

### Drive-fault detection

The host had two NVMe controller hangs in mid 2026. Three detectors now cover that failure, each independent of the others:

- `NvmeControllerFault` for a controller fault on a drive that is still present.
- `NvmeDriveVanished` for a drive that has dropped off the bus. Until December it fired when a drive appeared and never when one vanished ([case study 35](case-studies.md#35-two-alert-rules-that-fired-on-the-wrong-event)). It now also requires the host's exporter to be up, so a dead exporter does not read as every drive vanishing.
- `HostNodeExporterDown` for a host that has stopped reporting at all, which is what a hang on the OS drive looks like from outside.

The packaged SMART collector timer only starts when SATA disks exist. On an NVMe-only host it never fired. A systemd drop-in adds an NVMe path condition to the timer.

### GPU-absent alert

In October 2026 the RTX 5070 Ti fell off the bus at boot. llm01 kept running and every probe stayed green, because the Ollama probe checks an HTTP endpoint and the exporter rule checks that the exporter answers.

`Llm01GpuAbsent` now fires when the GPU exporter is up but reports no card, or when `nvidia-smi` itself fails:

```promql
(absent(nvidia_smi_gpu_info{job="llm01-gpu"}) and on() up{job="llm01-gpu"} == 1)
  or nvidia_smi_command_exit_code{job="llm01-gpu"} != 0
```

Proved by pointing `absent()` at a series name that does not exist. Firing and resolved both reached Telegram.

The RTX 5080 has a watch of its own since 31 December. Its VM is untrusted and cannot reach the NAS, by design, so the host does the asking. Once a minute it checks that the card answers on the bus. While a VM holds the card, it also runs `nvidia-smi` inside that VM through the guest agent and takes nothing but plain numbers from it. No firewall rule changed. A card that no VM uses reads Free, which is not a fault. An alert fires after three minutes without an answer from the bus, the state in [case study 47](case-studies.md#47-a-gpu-that-fell-off-the-bus-after-one-shutdown). It is proved in unit tests only.

### Certificates

- `CertExpiringSoon` warns when any probed certificate has under 21 days left.
- `CertProbeFailing` warns when a certificate probe cannot read its certificate for 30 minutes. A failing TLS probe never produces the expiry metric, so without this rule an expiry alert goes silent exactly when it is needed. See [case study 10](case-studies.md#10-two-certificate-probes-that-could-not-fail-loudly).
- Probes cover the Proxmox UI, the NAS and, since 22 December, the wildcard for the home services' private names.

### Gateway

A blackbox ICMP probe pings the gateway, and `GatewayDown` fires after two minutes. The probe needs `CAP_NET_RAW`. In mon01 a systemd drop-in granted it to that one service, rather than widening the container's sysctl. On the NAS, blackbox runs with every other capability dropped and a read-only root filesystem.

A dead gateway also cuts the NAS's way to Telegram, so that alert only arrives once the gateway is back. The external Healthchecks watchdog is the out-of-band signal for that case.

### UPS

NUT's exporter feeds three rules for the host's UPS: on battery, low battery, and runtime under 25 minutes, five minutes before the shutdown threshold. The runtime rule used to fire below 5 minutes, after the host would already have been shutting down.

Since December the low-battery and runtime rules also require the UPS to be on battery. Under the lab's peak load the UPS's runtime estimate falls below its own low threshold, and it raises its low-battery flag while still on mains, so both alerts fired with no outage ([case study 35](case-studies.md#35-two-alert-rules-that-fired-on-the-wrong-event)). NUT's shutdown acts only on battery and low battery together, so the shutdown itself was never at risk.

Alertmanager's warning route waits 30 seconds before its first send. With a 30-second `for` on the rule, an outage shorter than about 75 seconds never notifies, because it resolves first. A 55-second test pull did exactly that. That is the intended floor, and it is written down so a short test is not mistaken for a broken path.

The NAS's UPS is read too since 31 December. DSM already runs a NUT server for it, so the status feed asks that one, and nothing new touches the USB cable. Its metrics have names of their own, because older rules add up the host's without a label. Four alerts cover it: on battery, low battery, no reading for 15 minutes, and a battery that needs replacing. They are proved in unit tests only. In a power cut to the whole house none of them gets out, because the ISP router has no UPS.

### Application probes

blackbox_exporter probes Open WebUI and llm01's model port over HTTP. Each has a rule that fires after three minutes of failure. The alert path was tested end to end, on the probes of two containers that were retired on 31 December.

The model port answers whichever engine is behind it, so another rule says when the spare engine has been running for 30 minutes ([case study 61](case-studies.md#61-a-new-engine-behind-the-old-port)).

### Proxmox readings

Guest and storage state come from the Proxmox API through an exporter, which checks the host's certificate since 31 December. For 56 minutes that day it read nothing, and the alerts that depend on it were blind. A rule now fires when the host is up and Proxmox gives no reading ([case study 64](case-studies.md#64-a-certificate-check-that-blinded-the-monitoring)).

### Kernel log of the host

The host sends each kernel warning to the NAS as it happens, so the last lines before a hang are not lost with it. A rule fires if the host has started and its kernel log stays silent ([case study 65](case-studies.md#65-a-kernel-log-that-netconsole-could-not-carry)).

### Dead-man's switches

- Alertmanager pings a Healthchecks.io check every two minutes through a dedicated watchdog route. An earlier version of this page said every minute. The route's interval is a minute, but a repeat interval equal to the group interval sends on every second tick. If the monitoring stack dies, the pings stop and Healthchecks alerts.
- Until December the NAS also ran a scheduled task every minute that requested the Proxmox web UI and pinged a second check. It read every nightly power-off as an outage. It is retired, not taught about planned downtime: it ran on the NAS, inside the alert path's own failure domain, and the host exporter's down alert covers a host outage while honouring the shutdown silence ([case study 42](case-studies.md#42-retiring-the-old-monitoring-container)).

Healthchecks checks are rotated without a gap: create the new check, repoint the config, confirm it goes green, then delete the old one.

### Planned downtime

The host powers off most nights, and every host and guest alert used to fire each time. Eight scrape jobs for the host and its guests carry a `domain: pve` label, ten until two containers went on 31 December. At a clean shutdown a unit on the host posts a silence on that label to Alertmanager, and at boot it expires it. The unit is ordered after the guest service, so the silence lands before any guest stops and lifts only after they have started. A crash or a power loss posts no silence, so those still alert. A rule fires if a silence outlives the boot by 30 minutes. The gateway, the NAS certificate and the watchdog carry no label, so the silence cannot hide them.

Proved three ways: a crash (the host's exporter stopped, the alert fired and was not suppressed), a stuck silence (the rule fired at 31 minutes) and a real overnight power-off (8 alerts suppressed, the watchdog the only one active, the silence expired at boot).

Since December the silence lifts only after three counts in a row, 20 seconds apart, find no host alert firing, or at 10 minutes. Until then it lifted about 40 seconds after boot, while the apps were still starting, and four of eleven soak boots sent false alerts ([case study 42](case-studies.md#42-retiring-the-old-monitoring-container), [case study 44](case-studies.md#44-lifting-the-overnight-silence-only-when-the-alerts-clear)).

### Status feed and phone widgets

A Claude widget on my phone can fetch only HTTPS on port 443 from hosts I list, and can hold no token. So it cannot ask Prometheus, which listens on loopback, Alertmanager behind the firewall, Grafana or Healthchecks.io. One read-only feed on the NAS answers for all of them.

- Standard-library Python in its own container: read-only root, every capability dropped, an unprivileged user, no new privileges, listening on loopback only.
- It reads Prometheus and Alertmanager on loopback and returns a verdict (all good, N firing, asleep, host down, no data), eight areas, the firing alerts, storage use, and due dates from the certificate probes and my task app. Addresses in alert text are masked. It holds no credential.
- The NAS's reverse proxy publishes it on the NAS's own name on 443, reachable from the LAN and the tailnet, not the internet.
- Tested against a mock Prometheus and Alertmanager in four cases before install: healthy, one alert firing, the host asleep under its silence, and both servers unreachable.

The first two widgets to read it were a status ring with one segment per area, and an expiries calendar. Faults on the way: the first build served the feed on another port and the widget's own checker refused it. The expiries widget read date-only values as UTC midnight and showed them a day early west of UTC, caught under test before the widget was created. A widget only appears in the phone's list after its artifact is opened in the Claude app there and its access approved.

### Record, feed and storage alerts

Added in December ([case study 50](case-studies.md#50-an-undo-that-emptied-the-alert-rules)):

- **MX record.** A DNS probe asks two public resolvers for the tenant domain's MX record. The alert fires only when both answer wrong, so one resolver's fault does not page me. It catches a deleted or changed record, the failure that happened in October.
- **Status feed.** A probe of the feed itself, so the widgets are no longer the only sign it stopped. It first asked the health endpoint, which said ok even when the feed failed.
- **Thin pools and backup age.** A host collector writes each pool's data and metadata use and each guest's newest backup time every 15 minutes. The three pool rules, which had never fired, now read real metrics. New rules fire when a container's newest backup is over 2 days old, a VM's over 8 days, or the collector's file goes stale.
- Both probes and the storage rules were proved: the probes by a drill through to Telegram, the rules in unit tests.

### Gateway, exit nodes and outside services

Added on 29 December. The alerts here are proved in unit tests. Only the lost-device alert has fired on a real event, for the borrowed switch below.

- **The gateway is read by a small exporter of its own.** Standard-library Python, reading the UniFi API with a local account that can only view. The password is sent only to the machine whose certificate it already knows.
- **It keeps totals, not names.** The gateway's front page also returns device names, hardware addresses and the public address. None of that is stored.
- **It found a device my notes did not hold.** The gateway listed four devices and I had recorded three. The fourth was a borrowed switch, adopted and sitting unplugged. The lost-device alert fired for it, so that rule now needs the device to have been seen in the last 14 days.
- **The exit nodes run node_exporter on their tailnet address only,** and one Tailscale grant lets the NAS read them.
- **Seven alerts:** the reader itself, a switch port that loses its link, a lost UniFi device, intrusion prevention switched off, an exit node down, the NAS's own tailnet link, and a full exit node disk.
- **Outside services are shown and never alert.** The status feed reads the public status pages of 14 services I depend on. A provider's outage is nothing I can repair.

### Alerts that open tickets

An alert that has fired for an hour opens a ticket in my task app. The ticket closes itself 15 minutes after the alert has gone, unless I wrote in it. Nothing is concluded while the watchdog is missing, or from a host alert while the host is off. Proved with a made-up alert, and since with a real one: the alert for the borrowed switch opened a ticket on 29 December and closed it by itself.

### A page of checks

A page on the NAS runs more than 60 read-only checks when I open it: alerts, every app at its own port and through the proxy, certificates, backups, the network and the lab. What is wrong comes first.

- **Rules decide. A model only writes.** Fixed rules judge each check. If something is wrong, llm01 gets the finished list and writes two or three sentences. It can be wrong about a cause, but it cannot hide or invent a finding.
- **It can only look.** The checks run in a read-only container as a user with no rights, with no key and no host login. The first plan was a root task on the NAS. A reader that already existed could see everything it needed.

### Reminders

Due dates are alerts too, with a route of their own and daytime hours. They stand for days, so they have to outlive a restart. Since 31 December they use `keep_firing_for` to bridge the gap ([case study 66](case-studies.md#66-reminders-that-came-back-after-every-release)).

### Backup coverage check

A script on the host compares running containers with the members of the nightly backup pool. It writes the gap as metrics to node_exporter's textfile collector every 15 minutes. An alert fires if any running container is outside the pool. I tested it with a throwaway container.

### A false alert worth knowing about

During the renumber, `Llm01Down` fired while llm01 was running. The Proxmox exporter reads guest state from the cluster resources API, which `pvestatd` feeds. Restarting the cluster service without restarting `pvestatd` left every guest reported as unknown, so every guest read as down. Restarting `pvestatd` fixed it.

### Known monitoring gaps

Listed so they are not mistaken for coverage:

- **Mail delivery.** The MX record is checked. Delivery itself is not, and nothing alerts if the host's reports stop arriving. They bounced for two months before I noticed ([case study 39](case-studies.md#39-host-mail-that-bounced-for-two-months)).
- **No syslog receiver yet** for the gateway's firewall and IPS logs.
- **Vault sync, on the devices.** One alert fires when Syncthing on the NAS stops answering. Since 31 December a second one fires when Syncthing runs and takes no connection on its tailnet address, which is what the nine-day outage looked like ([case study 32](case-studies.md#32-a-nas-update-that-silently-stopped-vault-sync-for-nine-days)). Both are proved in unit tests only. Neither says that a device has fallen behind, so I still read each device's last-seen time on the NAS weekly.
- **A crash of the host.** The path for its kernel log is built and has carried real lines, but no crash.

## Backups

| Job | Schedule | Scope | Retention |
|---|---|---|---|
| nightly-lxc | 01:00 | Every container in the `nightly-lxc` pool | 7 daily, 4 weekly |
| weekly-llm01 | Sunday 00:00 | llm01 without its model disk, about 130 GB per archive | 2 weekly |
| Offsite | 02:00 | NAS Hyper Backup to a Hetzner Storage Box: the NAS's shares and the container archives. VM archives stay on the NAS: the first filter for that never matched, and its replacement was proved on 22 December ([case study 40](case-studies.md#40-a-backup-filter-that-never-matched)) | Nightly incrementals |

Design points:

- **Scope by pool membership, not a list of IDs.** Adding a container to the pool is the single act that brings it into scope. Enumerated lists go stale the day a new guest is built. The coverage check above enforces this.
- **`repeat-missed 1` on every job.** With the host off overnight, a clock-scheduled backup would simply never run. A missed run now fires once soon after the next boot. Verified after an overnight power-off.
- **zstd compression** on every job. All jobs finish before the 02:00 offsite run.
- **Read what an offsite version holds, not the folder picker.** In November the offsite task's folder dialog showed the backup share fully ticked while its archive folder was unticked beneath it, so no guest archive had gone offsite since an unknown date. Backup Explorer showed it. The folder is back in scope. The file filter I added to keep VM archives on the NAS never matched, so they went offsite every night until a name pattern replaced it in December ([case study 40](case-studies.md#40-a-backup-filter-that-never-matched)).
- **Container backups use a local tmpdir.** In stop mode to the NAS share, tar runs as the container's mapped UID and cannot write its temp file there.
- **The NFS export is scoped to the host's address.** The renumber sweep found that moving the host without a new export rule would have broken every backup. A manual backup over the new export was one of the renumber's verify gates.
- **The desktop's game library disk had no backup, by design.** The games could be downloaded again, so the disk carried Proxmox's `backup=0` flag. Local game saves lived on it too, which I found only at the teardown in December ([case study 19](case-studies.md#19-a-desktop-backup-that-grew-from-24-to-447-gib), [case study 45](case-studies.md#45-tearing-down-four-gpu-vms)).
- **Expect a desktop archive close to the disk's used space, after a trim.** The desktop, retired in December, had a filesystem that already compresses with zstd, so vzdump's zstd barely shrank it. Blocks the guest has freed but the thin pool still holds are copied too. In November they made the archive 123 GiB with 93G in use ([case study 19](case-studies.md#19-a-desktop-backup-that-grew-from-24-to-447-gib)).
- **The Autopilot lab VM has no backup, by design.** The value of those labs lives in tenant-side objects. Rollback points are Proxmox snapshots taken per lab, and deleted once the lab is banked.
- **The chat front end's database is backed up crash-consistent,** since it is written live in Docker. Acceptable in snapshot mode. A clean dump would need a pre-backup hook.

Two behaviours worth knowing:

- Proxmox retention never prunes archives for a VMID no job backs up any more. That covers destroyed guests and repointed jobs. I protect the final archive I want and free the rest by hand.
- A backup of a stopped VM starts its QEMU process paused, which opens and resets its passed-through devices. A running VM's backup does not touch them.
