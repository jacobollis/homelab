# Fulcrum Homelab

A single-node Proxmox homelab and a Microsoft 365 Business Premium tenant that I build, run and break myself. The homelab is working infrastructure first: local AI, self-hosted apps, monitoring and backups all run on it. Until December 2026 it also ran my daily desktop and a video editing VM. A simpler work desktop took the second GPU after them. The tenant is where I practise endpoint management: Intune, Entra ID, Defender and Purview.

This repo documents how it is built, what failed, how I diagnosed it, and what I changed as a result.

Snapshot: 31 December 2026.

## What this demonstrates

| Area | Evidence | Read |
|---|---|---|
| Endpoint management | Windows Autopilot (user-driven, Entra joined), compliance policies on Windows, macOS, Android, RHEL 10 and Ubuntu 24.04, silent BitLocker, Win32 app packaging with supersedence, update rings, Remediations with scheduled drift correction proved, Platform SSO with the Secure Enclave method, FileVault escrow | [M365 and Intune labs](docs/m365-endpoint-labs.md) |
| Identity and access | Conditional Access requiring a compliant device or app protection and blocking unknown platforms, a separate admin account under its own all-resources device policy, a vendor-range exclusion with a compensating MFA policy for a server-side connector, OpenID Connect sign-in for my self-hosted apps and SAML for the NAS, break-glass accounts, consent settings hardened after an accidental admin consent | [M365 and Intune labs](docs/m365-endpoint-labs.md) |
| Endpoint security | Defender for Endpoint onboarded on Windows, macOS and Android, network protection in block mode, web content filtering in Edge and Firefox | [M365 and Intune labs](docs/m365-endpoint-labs.md) |
| Data protection | Sensitivity label with encryption, DLP blocking external email, retention, eDiscovery content search | [M365 and Intune labs](docs/m365-endpoint-labs.md) |
| Network edge | UniFi Cloud Gateway behind a shared ISP router, a live renumber of the whole estate, IPS in block mode, encrypted DNS upstream, zone-based firewall with segmented lab, untrusted-desktop, IoT and guest VLANs, WPA2-Enterprise with RADIUS-assigned VLANs, a scoped mDNS proxy, allow and deny paths tested, with the untested ones listed | [Networking](docs/networking.md) |
| Virtualisation | Proxmox VE 9.3, VFIO passthrough of two GPUs and a whole USB4 controller, a hookscript that lets only one VM at a time hold the shared GPU | [Architecture](docs/architecture.md) |
| Remote access | Tailscale with a four-zone least-privilege ACL, subnet router, self-hosted exit nodes, tailnet-wide DNS filtering | [Networking](docs/networking.md) |
| Monitoring and resilience | Prometheus, Alertmanager and blackbox_exporter on the NAS, off the host they watch, a shutdown silence that tells the nightly power-off from an outage, drive-fault and GPU-absent alerts, certificate expiry and probe-failure alerts, UPS shutdown with NUT, dead-man's switch, offsite backup, a read-only status feed for phone widgets, the host's kernel log kept off the host, read-only gateway and exit node metrics, weekly guest updates on a timer with a mailed report | [Monitoring and backups](docs/monitoring-and-backups.md) |
| Troubleshooting | Sixty-six written-up faults and changes, each with the evidence that settled it | [Case studies](docs/case-studies.md) |

## Scope, stated plainly

- This is a personal lab. The tenant has one licensed user and a handful of devices. It is not fleet or production experience, and I do not describe it as such.
- Several lab endpoints are virtual machines on Proxmox. Where that affects a result, the write-up says so.
- Work in progress is marked as in progress. Open faults and known gaps are listed in the [roadmap](docs/roadmap.md).
- I worked through much of this with an AI assistant as a pair. I ran every command, made every portal change and own every decision recorded here.

## Estate at a glance

```mermaid
flowchart LR
  isp["Shared ISP router<br/>(not mine)"] --> gw["UniFi Cloud Gateway Ultra<br/>firewall, IPS, DHCP, DNS"]
  gw --> sw["UniFi 2.5G switch"]
  sw --> ap["UniFi U7 Lite AP"]
  subgraph host["fulcrum-pve (Proxmox VE 9.3)"]
    llm01["llm01 VM<br/>local AI, RTX 5070 Ti"]
    ap01["win11-ap01 VM<br/>Autopilot lab device"]
    work02["work02 VM<br/>work desktop, RTX 5080"]
    chat01["chat01 LXC<br/>chat front end"]
  end
  sw --> host
  sw --> nas["Synology NAS<br/>backups, subnet router,<br/>monitoring stack, reverse proxy,<br/>small web apps"]
  ups["UPS with NUT"] -.-> host
  nas -- "Hyper Backup" --> offsite["Offsite storage box"]
  nas -- "alerts" --> phone["Telegram"]
  nas -- "OpenID Connect sign-in" --> tenant
  ap01 --> tenant["M365 Business Premium tenant<br/>Intune, Entra, Defender, Purview"]
  devices["MacBook, Mac mini, Android, iPhone"] --> tenant
```

## Layout

| Path | Contents |
|---|---|
| [docs/architecture.md](docs/architecture.md) | Host, GPU and USB passthrough, storage, power, guests |
| [docs/networking.md](docs/networking.md) | Gateway, firewall zones, LAN design, Tailscale ACL, DNS, mail |
| [docs/monitoring-and-backups.md](docs/monitoring-and-backups.md) | Alerting design, detectors, UPS, backup jobs, retention |
| [docs/m365-endpoint-labs.md](docs/m365-endpoint-labs.md) | Tenant labs and findings |
| [docs/case-studies.md](docs/case-studies.md) | Faults and changes, diagnosis and outcome |
| [docs/decisions.md](docs/decisions.md) | Design decisions and the reasons for them |
| [docs/lessons.md](docs/lessons.md) | Operating principles learned the hard way |
| [docs/roadmap.md](docs/roadmap.md) | Open faults, known gaps, next work |
| [SANITISATION.md](SANITISATION.md) | What is deliberately left out of this repo, and how that is checked |
| [scripts/sanitise-check.sh](scripts/sanitise-check.sh) | Pre-publish sweep for identifiers that should not be public |

## About

Jacob Ollis. 1st Line IT Support Engineer at a Modern Workplace MSP since October 2026, building toward endpoint management and, longer term, cybersecurity. Studying for Microsoft AB-900 and AZ-900. First-Class BSc in IT.

LinkedIn: https://www.linkedin.com/in/jacobollis/

## Commit conventions

Prefixes `docs:`, `scripts:`, `configs:`, `infra:`, `chore:`, `fix:`. Present tense, under 70 characters, one logical change per commit. A gitleaks pre-commit hook blocks commits containing secrets.
