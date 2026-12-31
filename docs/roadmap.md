# Roadmap

Open faults, known gaps and next work, as of 31 December 2026. Listed in priority order within each group.

## Done since the last snapshot (12 October)

- SAML sign-in to the NAS working after five months, and a policy to ask for MFA each time. [Case study 60](case-studies.md#60-a-saml-sign-in-that-failed-on-a-missing-signature).
- A new local model engine on llm01 behind Ollama's port, chosen on a fixed test, with Ollama as the spare. [Case study 61](case-studies.md#61-a-new-engine-behind-the-old-port).
- The personal agent moved from ChatGPT to Claude, and a tool closed whose approval did not survive the move. [Case study 62](case-studies.md#62-an-approval-that-belonged-to-the-runtime).
- Khoj and the old task manager replaced by apps on the NAS, archived and destroyed. [Case study 63](case-studies.md#63-a-forced-sync-that-emptied-the-index).
- Proxmox's certificate checked by the monitoring, after a first try that left it blind for 56 minutes. [Case study 64](case-studies.md#64-a-certificate-check-that-blinded-the-monitoring).
- The host's kernel log sent to the NAS, in place of netconsole. [Case study 65](case-studies.md#65-a-kernel-log-that-netconsole-could-not-carry).
- Reminders that no longer repeat after a restart. [Case study 66](case-studies.md#66-reminders-that-came-back-after-every-release).
- The NAS's UPS and the RTX 5080 read into the monitoring, an alert for Syncthing's lost network address, and the Mac mini set to shut itself down on a low battery. [Monitoring](monitoring-and-backups.md#ups).
- One Microsoft sign-in for my own apps on the NAS, and their seven old passwords switched off. [Case study 54](case-studies.md#54-one-sign-in-for-seven-apps-through-entra-id).
- Grafana and Open WebUI behind Entra ID, with a client secret shown on the way and replaced the same evening. [Case study 55](case-studies.md#55-a-client-secret-pasted-into-the-wrong-box).
- A power page for the Proxmox host with a three-right token, in place of a phone app that signed in with a password. [Case study 56](case-studies.md#56-a-second-button-press-that-reset-a-windows-vm).
- The commute app rebuilt on the NAS as a public transport planner, and three faults of its first two days fixed. [Case study 57](case-studies.md#57-a-live-feed-that-was-connected-and-empty).
- One release script in place of fifteen installers. [Case study 58](case-studies.md#58-fifteen-installers-replaced-by-one-script).
- A local model on work02 tried as a code writer against hidden tests. [Case study 59](case-studies.md#59-a-local-model-that-built-the-specs-mistake).
- The gateway and the exit nodes read into Prometheus, outside services on a dashboard, a dashboard page for the phone and a page of read-only checks. [Monitoring](monitoring-and-backups.md#gateway-exit-nodes-and-outside-services).
- Seven drive alert rules found reading metrics that do not exist, repointed and unit-tested, and a rule added for readings that stop updating. [Case study 51](case-studies.md#51-seven-drive-alerts-that-could-never-fire).
- The dashboard made to read right with the host off: no-data tiles grey, no invented readings, silenced alerts left out of the count. [Case study 52](case-studies.md#52-dashboard-tiles-that-showed-numbers-with-no-reading).
- Small web apps on the NAS for personal records and a media archive, with nightly database copies and a restore of all five proved. [Case study 53](case-studies.md#53-a-restore-test-that-failed-on-a-good-backup).
- Alerts for a late offsite backup, stale drive readings, due dates, the web apps and their database copies, proved in unit tests. Two due-date alerts have reached Telegram.
- The update script's first catch-up after a missed Saturday mailed OK. Its start time after boot was not read from the journal.
- A work desktop, work02, on the RTX 5080, after a reset failure under the wrong driver. [Case study 47](case-studies.md#47-a-gpu-that-fell-off-the-bus-after-one-shutdown).
- DMARC at quarantine, proved. [Case study 48](case-studies.md#48-a-dmarc-move-that-waited-for-reports-that-could-not-come).
- Unknown platforms blocked by a new Conditional Access policy, CA006, proved report-only and On. [Case study 49](case-studies.md#49-blocking-sign-ins-from-unknown-platforms).
- MX record, status feed, thin-pool and backup age alerts, and an undo that emptied the rules on the way. [Case study 50](case-studies.md#50-an-undo-that-emptied-the-alert-rules).
- The offsite filter proved, a certificate probe for the private names' wildcard, and the NAS's containers on the new resolver.
- The overnight silence now waits for the host's alerts to clear, proved against a mock and on a real boot. [Case study 44](case-studies.md#44-lifting-the-overnight-silence-only-when-the-alerts-clear).
- The desktop, the editing VM and two test VMs destroyed, each keeper archived and read back first, scripts, grants and a firewall rule cleaned up. [Case study 45](case-studies.md#45-tearing-down-four-gpu-vms).
- A phone's lost compliance traced to the DNS blocklist stopping Defender's reporting. [Case study 46](case-studies.md#46-a-phone-ruled-non-compliant-by-its-dns-filter).
- The update script's first scheduled run mailed OK. [Case study 41](case-studies.md#41-weekly-guest-updates-with-a-report-that-cannot-be-skipped).
- The old monitoring container retired after an 11-night soak, and the host dead-man's switch retired with it. The soak found the overnight silence lifting too early. [Case study 42](case-studies.md#42-retiring-the-old-monitoring-container).
- Guest updates on a weekly timer, with a mailed report from every run and the first new kernel through the editing VM's wrapper. [Case study 41](case-studies.md#41-weekly-guest-updates-with-a-report-that-cannot-be-skipped).
- The NAS found resolving through the ISP router for at least two months, and moved to the gateway. [Case study 43](case-studies.md#43-a-nas-that-resolved-through-the-isp-router-for-two-months).
- The home services moved onto private HTTPS names with a wildcard certificate and a landing page, and a read-only status feed built for two phone widgets. [Networking](networking.md#private-names-for-home-services), [monitoring](monitoring-and-backups.md#status-feed-and-phone-widgets).
- Host mail found bouncing for two months, traced to a beta DNS filter and then a residential IP listing, and fixed with authenticated submission. [Case study 39](case-studies.md#39-host-mail-that-bounced-for-two-months).
- A backup filter found never matching, so the VM archives had gone offsite after all. Replaced, proof owed. [Case study 40](case-studies.md#40-a-backup-filter-that-never-matched).
- Monitoring moved to the NAS, off the host it watches: a parallel run, a firewall that filtered nothing given its first rule, a shutdown silence that tells the nightly power-off from an outage, and the cutover proved. The soak runs to mid-December. [Case study 36](case-studies.md#36-moving-monitoring-off-the-host-it-watches).
- Weekly guest updates scripted on the host, after the first run killed its own upgrade, SELinux blocked the editing VM and the second run found a lock held by a VM. [Case study 37](case-studies.md#37-an-update-script-that-killed-its-own-upgrade).
- A share holding the monitoring secrets found readable by three accounts, one of them a forgotten account from a destroyed VM, and closed. [Case study 38](case-studies.md#38-monitoring-secrets-readable-by-three-share-accounts).
- Storage rebalanced: the desktop and both test VMs moved off the overcommitted pool after a metadata check, and the desktop and llm01 cut to 32 GB. [Architecture](architecture.md#rebalanced-in-december).
- A physical Ubuntu 24.04 laptop enrolled in Intune, with the Linux compliance policy and its custom script widened from RHEL to Ubuntu. [M365 labs](m365-endpoint-labs.md#linux-ubuntu-2404-on-a-physical-laptop).
- An agent's deny list found not to cover its new model runtime: the agent stopped, then cleared against the framework's documented control with a canary checked on disk. [Case study 34](case-studies.md#34-an-agents-deny-list-that-did-not-cover-its-runtime).
- Two alert rules found firing on the wrong event during a parallel run, and fixed on both systems after promtool unit tests. [Case study 35](case-studies.md#35-two-alert-rules-that-fired-on-the-wrong-event).
- The old UniFi controller container retired, with two protected final archives.
- One DNS token per host for certificate renewals. The NAS got its own, and the old shared token was deleted and proved dead.
- The dead SMART exporter job deleted. Every scrape target reads up.
- The WAN moved from the PowerLine pair to a direct cable.
- The desktop's file share mount moved to a dedicated NAS account with access to one share, and the admin account's password rotated. Correction: in December that account was found able to read a second share through a group grant ([case study 38](case-studies.md#38-monitoring-secrets-readable-by-three-share-accounts)).
- The desktop archive's regrowth traced to untrimmed blocks and old snapshots, and its root filesystem cut from 93G to 50G. [Case study 19](case-studies.md#19-a-desktop-backup-that-grew-from-24-to-447-gib).
- The game controller replaced, and a passthrough line that named a host port instead of the device fixed. [Architecture](architecture.md#usb-passthrough).
- A nine-day vault sync outage traced to a NAS package update that left Tailscale without its kernel interface, fixed, and guarded by a boot task that waits for the address. [Case study 32](case-studies.md#32-a-nas-update-that-silently-stopped-vault-sync-for-nine-days).
- A sync client on the Mac mini traced, by a capture on the NAS, to a Local Network permission lost at a self-update. [Case study 33](case-studies.md#33-a-sync-client-that-never-sent-a-packet).
- Security pass across the estate after a NAS advisory, a Proxmox kernel advisory for the NFS server and a gateway kernel fix: the NAS, the host to Proxmox VE 9.3, the containers, llm01, the editing VM, the lab device and the exit nodes, each checked afterwards. The gateway was already on a version past its fix, by auto-update. The exit nodes' automatic reboots proved.
- The game controller moved off the USB switch to passthrough by USB ID, after it froze for seconds at a time.
- Exit nodes found running kernels up to fourteen months old with newer ones installed, then patched, set to reboot themselves on a staggered schedule, and Tailscale set to update itself. [Case study 31](case-studies.md#31-exit-nodes-that-patched-themselves-and-never-rebooted).
- WPA2-Enterprise with the gateway's RADIUS server: one SSID, the VLAN chosen per user, the Lab user's deny and my user's positive control proved from a phone. [Networking](networking.md#wpa2-enterprise-with-radius-assigned-vlans).
- Update round across the host, the containers and llm01, each backed up first. The GPU driver on llm01 updated in its own step and held again on purpose.
- Open WebUI pinned to a release tag and updated with a cold database copy, and a text-to-speech sidecar added for Norwegian listening practice.
- The Windows Enterprise E3 expired at its term with no further charge.
- The gateway's IPS found blocking my own Git fetches as an outbound SSH scan. The signature kept on and scripted Git moved to port 443. [Case study 30](case-studies.md#30-my-own-gateway-blocked-my-git-fetches-as-a-scan).
- SSH into the Mac mini for deploys: key-only Remote Login for one user, reachable on the tailnet from the MacBook only, password login proved refused.
- The NAS's first data scrub completed in about six and a half hours, pool healthy. The NAS certificate renewed on schedule. The firmware reads Power On when mains returns after a UPS shutdown.
- The work desktop kept off the vault search service by design, since its firewall zone blocks that container.
- UniFi Cloud Gateway in place, LAN renumbered, gateway hardening complete. [Case study 13](case-studies.md#13-renumbering-a-live-estate-behind-a-new-gateway).
- Zone-based firewall with a Lab zone and five policies, and the lab VM moved onto the Lab VLAN with every allow and deny path proved. [Networking](networking.md#zone-based-firewall-and-the-lab-vlan).
- The gateway's mDNS proxy turned off after a capture showed it reflecting the estate into the lab. [Case study 16](case-studies.md#16-the-gateway-announced-the-estate-into-the-lab).
- IoT zone for the speaker pair, with app control on one port and the mDNS proxy scoped to two networks and one service. [Networking](networking.md#iot-zone-for-the-speaker-pair).
- A connector deny test that passed for an administrator, traced to the Global Administrator exemption and closed with a Conditional Access block. [Case study 28](case-studies.md#28-a-deny-test-that-passed-the-wrong-way).
- A retired mailbox's sign-in failures traced to a dead job on the NAS, and the job removed. [Case study 29](case-studies.md#29-a-retired-mailbox-still-trying-to-sign-in).
- The Finnish exit node retired, the NAS's Tailscale client updated with its subnet route intact, the unused Intune licence cancelled. Correction: that update also left Tailscale without its kernel interface and stopped vault sync for nine days ([case study 32](case-studies.md#32-a-nas-update-that-silently-stopped-vault-sync-for-nine-days)).
- Message relay rebuilt on the new Mac mini, and the Untrusted desktop's direct path to it proved after the gateway policy moved to its address.
- Wake-on-LAN from power-off fixed: the firmware setting was off. [Case study 27](case-studies.md#27-wake-on-lan-that-my-notes-said-was-on).
- A server-side Microsoft 365 connector admitted through Conditional Access with a vendor-range exclusion and a compensating policy, and the admin account moved to its own all-resources device policy. [Case study 26](case-studies.md#26-a-server-side-connector-blocked-by-a-device-policy).
- The old MacBook retired: its SSH keys revoked on GitHub, the NAS and every exit node, its sync and tailnet entries removed, Activation Lock off, erased.
- Replacement Mac built as a corporate Intune Mac with Platform SSO and FileVault escrow, and the git repo moved onto it with every gate rerun. [M365 labs](m365-endpoint-labs.md#corporate-build-of-the-replacement-mac).
- FileVault escrow policy in place, the Mac mini's key rotated into Intune. [M365 labs](m365-endpoint-labs.md#filevault-escrow).
- An API key that leaked through vault sync contained and rotated. [Case study 25](case-studies.md#25-an-api-key-that-synced-to-every-device).
- Platform SSO with the Secure Enclave method piloted on the Mac mini, with admin work moved to its own macOS user. [M365 labs](m365-endpoint-labs.md#platform-sso-pilot-on-the-mac-mini).
- A Norwegian exit node built and hardened, and the inert SSH rule to the exit nodes fixed with one narrow grant. [Case study 23](case-studies.md#23-an-exit-node-bought-for-its-ip-and-an-ssh-rule-that-did-nothing).
- Separate cloud-only admin account in place, admin roles removed from my daily account, break-glass accounts rechecked. [M365 labs](m365-endpoint-labs.md#separate-admin-account).
- RTX 5070 Ti link investigation closed after nine clean cold boots at Gen4, then the firmware's primary display moved to the integrated GPU. [Case study 1](case-studies.md#1-a-gpu-that-fell-off-the-bus-gen5-over-a-gen4-cable).
- edit01's boot fault fixed and its checks on the Untrusted network finished. [Case study 21](case-studies.md#21-a-video-editing-vm-that-booted-to-a-cursor).
- Host and llm01 upgraded, an unrecorded Docker Engine removed from the host first. [Case study 22](case-studies.md#22-a-docker-engine-on-the-hypervisor-that-nobody-recorded).
- Remediations lab complete: scheduled drift correction proved three times, then the licence wound down. [M365 labs](m365-endpoint-labs.md#remediations).
- Guest network on the gateway's built-in guest zone: internet only, client isolation proved against a positive control. [Networking](networking.md#guest-network).
- Open WebUI in its own container in front of llm01, backed up and probed.
- work01's game library moved to a disk with no backup: archive from 447 GiB back to 36.8 GiB. [Case study 19](case-studies.md#19-a-desktop-backup-that-grew-from-24-to-447-gib).
- NAS: SFTP and rsync off, port 22 closed, DDNS entry removed, monthly data scrubbing scheduled, volume encryption recorded.
- Untrusted zone for the desktop VMs, with SMB to the NAS, direct Tailscale paths and a Discord block. [Networking](networking.md#untrusted-zone-for-the-desktop-vms).
- Teleport off, gateway backups copied to the NAS, DHCP reservations for every fixed-MAC client, client names matched to Tailscale names.
- `Llm01GpuAbsent` alert, built and proved.
- Certificate alerting fixed: NAS probe added, a real certificate on the Proxmox UI, probe-failure alert added. [Case study 10](case-studies.md#10-two-certificate-probes-that-could-not-fail-loudly).
- UPS shutdown with NUT, an exporter and an unplug test. [Case study 15](case-studies.md#15-a-ups-nobody-was-reading).
- Gateway ICMP probe with a `GatewayDown` alert.
- Leftover snapshots, a stale network stanza and dead monitoring rules removed.

## Open faults

- The Autopilot lab VM ignores a shutdown request from Proxmox. It has no guest agent, so Proxmox can only press its power button, and Windows leaves no trace of the press. Shut it down from inside Windows until then. [Case study 56](case-studies.md#56-a-second-button-press-that-reset-a-windows-vm).

## Gateway roadmap

1. **Next:** deliver the WPA2-Enterprise profile to the Mac mini through Intune, with the server certificate trusted by an Intune profile. First find out whether a username-and-password profile prompts at first join. If it does, the done-when needs certificate authentication.
2. A time-boxed WireGuard and Teleport lab, torn down afterwards.
3. A syslog receiver for firewall and IPS logs.
4. Open question: the block-to-gateway counter on each segmented network rises with no client on the VLAN. Most likely the gateway's own traffic, not proven.
5. Name the two unidentified things the speakers try: a gateway service and a connection toward the main network. Needs the syslog receiver.
6. Guest network loose ends: ping to the guest gateway fails, the guest zone's counters do not match the tests, and the wired guest port is untested.

## Monitoring and power

1. Fire the alerts added since 23 December through to Telegram, starting with the drive and offsite backup alerts. Most are proved in unit tests only.
2. Read one backup report through the new mail path. The update script's reports already arrive by it.
3. Find any other Defender reporting names the DNS blocklist stops, on the phone and both Macs, and prove the allowlist with a reversal test.
4. Remove the per-container DNS workarounds now the NAS resolves through the gateway.
5. Pull the plug of the NAS's UPS for two minutes. That should bring its first alert to Telegram and its end after it.
6. Rerun the restore test for the web apps, whose own fault is corrected.
7. Optional: test the full UPS shutdown path at a time the host would be off anyway.

## Security hardening

- Prove that CA007 asks again at the NAS, with a wait of over five minutes between two sign-ins.
- Prove that Entra refuses an unassigned account at the apps' sign-in and at the NAS, and decide whether that sign-in needs a Conditional Access policy of its own.
- Remove the three Tailscale grants that served the commute app on the Mac mini, or keep the SSH one as a recorded decision.
- An approval for the agent's filing tool that works under its present runtime. Written and tried on stand-ins, not installed.
- A passkey for the admin account, once the authentication methods policy is checked.
- Windows LAPS through Intune for the lab device, which currently has no local admin route by design.
- A dedicated Tailscale tag for the subnet router, so route auto-approval applies to it alone.
- Prove the connector policy's seven-day re-authentication, prove the admin block refusing live, and decide whether the connector's write scopes are wanted.
- Decide the admin account's roles: keep Global Administrator as a recorded decision, or narrow it, with Global Administrator kept on the break-glass accounts. A passkey and an authentication strength for admin roles either way.

## Lab work

- The Mac mini was replaced too. Capture its Platform SSO, FileVault and sign-in evidence before writing up its build.
- Restore the Windows Business plan on my account. The admin centre shows it saved, but the user's licence record has not changed since before the save.
- Retention label, published on 11 October: check it now shows in OneDrive, then apply it to a file and record it.
- Sensitivity label: open the protected file in Word desktop as an outside identity to evidence the refusal.
- Research whether a standard user's one-click override of a threat-intelligence block can be prevented. Record nothing until it is verified.
- Lab device teardown in the correct order once all evidence is banked.
- Capture the Conditional Access block on the Ubuntu laptop in the sign-in log.

## Repo

- Firewall policy, deny-test and Intune screenshots from the lab VLAN, taken on 15 October, to add with addresses and device names redacted.
