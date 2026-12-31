# Case studies

Each entry gives the symptom, what I checked, what settled it and what changed. Where a conclusion is still a hypothesis, it says so. Intune and Entra findings that are part of a lab are written up in [M365 and Intune labs](m365-endpoint-labs.md) and summarised here.

## 1. A GPU that fell off the bus: Gen5 over a Gen4 cable

**Status: closed, October 2026.**

**Symptom.** The RTX 5070 Ti in llm01 crashed and recovered under bursty load (Xid 13, 31 and 109) and stayed clean under continuous load. One morning it fell off the bus during driver initialisation at boot (Xid 79). The guest then logged `RmInitAdapter failed` every 30 seconds. The host logged `vfio_bar_restore: reset recovery - restoring BARs`, meaning the card had lost its config space.

**What I checked.**

- The riser's part number from the order confirmation. I had recorded it as 400 mm for months. It is a 600 mm cable rated **PCIe 4.0**.
- The link speed under load with `nvidia-smi --query-gpu=pcie.link.gen.current --format=csv -l 1`. With the slot on Auto, the board and card both support Gen5, a passive riser cannot report its rating, so the link trained **Gen5**, twice the cable's rated signalling rate.
- The timing. The host firmware trained the link at Gen4 speed. The move to Gen5 came at guest driver initialisation, which is exactly where the boot failure happened.
- Host AER counters. They read zero, and they prove nothing: these root ports advertise no AER capability, so errors are never collected. `LaneErrStat` at both ends of the link is independent of AER and is what I use instead.
- A scheduled backup that ran near the failure. Task logs showed it started 20 seconds after the fault, against a running VM, so it was not the cause.

**Change.** Slot capped at Gen4 in BIOS. Confirmed at the root port with `lspci -vvv` showing `Target Link Speed: 16GT/s`. A load test of 20 model load and unload cycles across the link showed generation between 1 and 4, never 5, with no Xid and no lane errors.

**Since then.** `Llm01GpuAbsent` now alerts if the card is missing at boot, so a failed morning cannot pass unnoticed again. See [monitoring](monitoring-and-backups.md#gpu-absent-alert).

**How it closed.** One boot failure is one event, so I set a bar before calling it: seven consecutive clean cold boots at Gen4, each through the driver initialisation where the card had failed. The host powers off most nights, so most mornings are a test. Nine clean cold boots came in over eight days, with `nvidia-smi` listing the card, no Xid lines and `LaneErrStat` at zero. Two of them were logged in a separate chat and nearly missed from the count. The boots ran on two guest kernels, because a kernel update had landed earlier than my notes said, which points the result further at the link speed and away from the kernel. Running the link beyond the cable's rating was the cause. I did not rerun Gen5 as a positive control once the cap was in.

**The second suspect, changed after.** The card was also the firmware's primary display, so the firmware initialised it at every boot before VFIO took it. I left that alone until the record closed, so the result had one variable, then moved the primary display to the integrated GPU. The verify gate I had written for it was wrong: the kernel's `vgaarb` line still named the 5070 Ti as boot VGA afterwards. This host boots with `initcall_blacklist=sysfb_init`, and without sysfb the kernel picks the lowest-addressed VGA device whatever the firmware setting. The evidence for the change is where the firmware screen now appears.

**Also learned.** A previous incident with the same `RmInitAdapter` lines had been credited to a hypervisor-hiding CPU flag. Those lines are what a card produces after falling off the bus. The full VM stop and start that applied the flag also reset the card, and that most likely fixed it. I kept the flag and corrected the record.

## 2. A GPU VM that did everything right and showed nothing

**Symptom.** A new desktop VM with the RTX 5080 passed through loaded the NVIDIA driver, set a valid mode and trained the HDMI link. The TV showed nothing usable.

**What went wrong in the diagnosis.** I spent two evenings varying the OS on the broken VM: four Linux userlands, all black. I checked cables, modes, refresh rates, DSC and EDID. I compared kernel display state between a working VM and the broken one. It was identical in every field.

**What settled it.** Inverting the experiment. Booting the same live ISO on a VM that already worked rendered immediately. That proved the VM object was the variable and the OS never had been. A diff of `qm showcmd` output between the two VMs showed no relevant difference in PCI topology or firmware. The difference was CPU pinning: the working VM was pinned to one CCD of the 9950X and its SMT siblings with 16 cores.

**Change.** Pinning plus 16 cores on the new VM, which then drove the TV. It is now required configuration for any GPU VM on this host. The mechanism is unknown, and so is which half of the change mattered. Dropping back to 8 cores with the pinning kept would answer that in one reboot.

**Lessons.** When two systems differ and one works, test the working one. Ask first whether the panel reports no signal or signal with black, because those are different faults. And a diagnosis is only as good as the platform it was made on: an earlier conclusion that a RHEL login manager was defective was made on this same broken VM, and may have been the VM's fault all along.

## 3. A Win32 app that reported an install it never did

**Symptom.** A PowerShell 7 Win32 app showed Installed on the lab device, with the right version present. The report had no exit code and no download time.

**What settled it.** The MsiInstaller event log showed SYSTEM installed that version nine days earlier. The MDM diagnostics log showed the installer was a forgotten line-of-business app for the same product, assigned to the same group. The Win32 app's detection rule found the product code and reported success without installing anything.

**Change.** Deleted the LOB app. The supersedence test that followed showed the full sequence: not found, download, install, exit code 0, detected.

**Lesson.** Detection by product code cannot tell who installed a product. Prove the install happened.

## 4. BitLocker: Intune said Succeeded, the drive said otherwise

The policy required XTS-AES 256. Every setting reported Succeeded and the encryption report said Encrypted. `manage-bde -status`, run as SYSTEM through an Intune platform script because the device has only a standard user, showed **XTS-AES 128**. Windows automatic device encryption had encrypted the drive before the policy arrived, and the method setting applies only at encryption time.

Lesson: read the device before claiming a BitLocker posture. Full write-up in [M365 and Intune labs](m365-endpoint-labs.md#bitlocker-the-premise-failed-and-that-became-the-finding).

## 5. A compliant Mac that Entra could not see

The Mac was enrolled and compliant in Intune. Every Entra sign-in from it showed no device ID. Device-based Conditional Access on macOS needs the Enterprise SSO plug-in, delivered by a configuration profile you deploy on purpose. Deploying it was the only change between Failure and Success. Full write-up in [M365 and Intune labs](m365-endpoint-labs.md#the-sso-extension-finding).

## 6. Linux password compliance that ignored the password policy

Three different ways of making RHEL enforce a 14-character minimum all left Intune reporting the old length. The agent measures the user's actual password at authentication through `pam_intune`, not the configured policy. A password change and one sign-in fixed it.

The mistake worth recording: I made three configuration changes before reading the agent's own log, which listed the expected and actual value for every setting. Evidence first, then hypotheses.

## 7. A five-week outage behind an alert I nearly tuned out

**Symptom.** The Khoj probe alert fired at most boots. The timing suggested a slow start after the nightly power-on, so the obvious fix was a longer `for` on the rule.

**What settled it.** Querying `probe_success` across a boot before touching the rule. It read 0 for the full 30 minutes. The service refused connections. All five containers had exited about five weeks earlier and never restarted, because the compose file had no restart policy.

**Change.** Brought the stack up, added `restart: unless-stopped` to every service, bound an exposed VNC port to localhost, and moved secrets out of the compose file into a mode-600 env file. Verified the next morning: the probe read 1 after a cold boot with no manual start.

**Lesson.** Test a false-positive theory against the data before tuning an alert. Lengthening the timer would have hidden a real outage.

## 8. A mail outage found by someone else

**Symptom.** An outside sender reported a bounce: "Host found but no data record of requested type", for type A.

**What settled it.** The domain's DNS had moved to Cloudflare at some point, and the MX, SPF, autodiscover and DKIM records were never recreated there. The sender found no MX, fell back to the apex A record, found none and gave up. Records in the registrar's DNS panel did nothing, because the nameservers pointed elsewhere.

**Change.** Recreated every record in Cloudflare, enabled DKIM, published DMARC at `p=none`, and verified end to end: Microsoft 365's domain health check, then the receiving side's `Authentication-Results` showing SPF, DKIM and DMARC passing. Microsoft's DKIM enable step failed at first while both CNAMEs already resolved publicly. It succeeded later the same evening without any change.

**Lessons.** Recreate every record before switching nameservers, then check each dependent service's own health page. Read the SOA or NS answer to find the authoritative provider before editing anything. And a service with no probe fails silently until someone else notices, so mail-flow monitoring is on the roadmap.

## 9. A drive test voided by its own control

**Symptom.** An NVMe drive had hung twice in one M.2 slot with clean SMART data. To test it in isolation without taking lanes from a GPU, I put it in a USB enclosure and ran a sustained random-I/O workload. It failed reproducibly at the same point, under both UAS and BOT transports.

**What settled it.** A known-good drive in the same enclosure and workload failed the same way at the same point. That voided both runs. The enclosure's USB bridge wedges under sustained 4K random queued load and takes the host USB controller down with it. Sequential load runs clean.

**Outcome.** The drive's fault was never isolated. It left the estate as a retailer return. The enclosure is now used for sequential work only, on a USB controller that carries nothing the host depends on.

**Lesson.** A failing test rig proves nothing until a known-good part passes it.

## 10. Two certificate probes that could not fail loudly

**Symptom.** The NAS certificate expired in September 2026 with no warning, although a certificates rule group existed. The NAS's renewal task had shown Success every day while its deploy step failed for five weeks.

**What settled it.** Three separate faults.

- **The renewal.** A task's status proves only that it exited cleanly. I rebuilt the deploy to create a throwaway local admin for each run and delete it afterwards, so no admin password is stored, and pointed it at the local HTTP port so deployment never depends on the certificate it replaces. Verified by the certificate DSM actually serves.
- **No probe had ever targeted the NAS.** The rule group probed the Proxmox UI and the old UniFi controller only. Found during the renumber's dependency sweep.
- **The Proxmox probe had failed silently since the July rebuild.** `openssl s_client` showed Proxmox's self-signed certificate. The Let's Encrypt setup from before the rebuild had never been restored, while my notes still said Let's Encrypt. The probe failed TLS verification, so it never produced the expiry metric, so the expiry rule had nothing to evaluate. It was blind, not quiet.

**Change.**

- A NAS probe, resolved through a local hosts entry on the monitoring container. The tailnet name points at an address the monitoring container is not allowed to reach, by design.
- A real certificate on the Proxmox UI from Proxmox's built-in ACME client, using a DNS challenge and a new DNS token scoped to one zone. The token went onto the host without appearing on screen or in any transcript.
- A new `CertProbeFailing` rule, so a probe that cannot read its certificate alerts on its own.
- After each change, I queried the expiry metric and checked that every expected instance appeared.

**Lessons.** Pair every expiry alert with a probe-failure alert. After a rebuild, check what each service actually serves, not what the notes say.

## 11. A config edit that did nothing, and a red alert lost in the noise

While rotating dead-man's switch URLs, a `sed` substitution matched nothing because the old value was typed wrong. sed exits silently when nothing matches. A `grep -o` extract of the URL looked valid inside a broken line. Alertmanager's watchdog check went red, the alert arrived among a batch of test alerts, and it went unnoticed for six days.

Changes: match on a fixed prefix rather than the full old value, grep the file after every edit, test the exact value the service will use, and end every monitoring session by checking that Healthchecks and the Alertmanager alerts page are green or explained.

## 12. A stale device object that still claimed to be compliant

After the Mac mini was factory reset and re-enrolled, Entra held two device objects for it. The stale one still read compliant and managed, left over from the earlier enrolment. Intune mapped only to the live one.

An orphaned object that claims compliance is a risk if anything ever authenticates as it. Safe sequence: disable the stale object, sign in from the Mac and confirm the sign-in log shows the live device ID passing CA001, then delete the stale object. Entra deletes by object ID, not device ID, which matters when two objects share a display name.

## 13. Renumbering a live estate behind a new gateway

**Goal.** Put a UniFi Cloud Gateway in front of the estate, to learn gateway and firewall work and to unblock VLANs and DHCP reservations.

**The design changed before any work started.** The first plan put the ISP router in modem mode and kept the existing subnet. The ISP router belongs to the household, and other people's devices use it, so modem mode was off the table. With the ISP router still routing, the gateway's WAN takes an address in the old subnet, so the LAN behind it had to move. The result is double NAT and a new private /24, with every static device keeping its last octet.

**Dependency sweep.** Before writing the runbook, I grepped the old subnet across the host, every container, the VMs and the NAS, with secrets masked in the output. It found three dependencies my notes did not hold:

- The NAS exported the backup share to the host by IP. Moving the host without a new export rule would have broken every backup.
- The NAS exported the AI image share only to llm01's address from August. llm01's mount had been refused for two months, and nothing had noticed.
- The monitoring container's hosts file held hand-added names that the certificate probes resolve through.

grep cannot see everything, so the runbook also listed by name what had to be checked by hand: Khoj's model URL, which lives in its database, the NAS's task scheduler, and the DNS rewrites at NextDNS and Cloudflare.

**Method.**

- Additive pre-staging first: the new subnet route beside the old one in the Tailscale policy, new NFS export rules, new firewall rules on llm01, and a staged copy of the Prometheus config checked with `promtool`.
- The host and llm01 kept their old address as a second address until cleanup. A session over the old address survives the change, so `netplan try` could be confirmed, and a management path stayed open to anything not yet moved.
- One machine at a time, pilot container first, monitoring last.
- Nine verify gates before cleanup, including a manual backup over the new export, a subnet-route test from a phone on mobile data, and a message sent and received through the relay on the work desktop.
- A written rollback for each stage.

**What went off script, recorded rather than hidden.**

- I recabled before pre-staging, so the pre-staging ran over a temporary alias on the Mac. Statics on one switch keep talking through a renumber. Only traffic leaving the subnet stops.
- The runbook restarted the Proxmox cluster service but not `pvestatd`, which left every guest reported as down and raised a false `Llm01Down`.
- After the old host address was removed, the web UI looked dead. A DNS rewrite still pointed at the old address. The host itself was fine.
- llm01's Tailscale client came back logged out after hours without DNS. Restarting `tailscaled` restored it with the same identity.

**Outcome.** Every gate passed. Two monitoring targets turned out to have no exporter behind them at all, which led to [case study 15](#15-a-ups-nobody-was-reading). The llm01 image share works for the first time since August.

## 14. Gateway hardening, proved rather than assumed

Each gateway change was checked by its effect, not by the setting page.

- **Encrypted DNS.** The gateway's custom DNS option wants a DNS stamp, not a DoH URL, and rejected the URL. I built the stamp, decoded it to check it, then proved it by resolving a name only a NextDNS rewrite knows, through the gateway. The NextDNS test endpoint confirmed DoH with the gateway's device name.
- **IPS.** Turned on in Notify and Block. I then checked that Tailscale still made direct connections through double NAT, from an owned device to an exit node and from a phone on mobile data to the Proxmox UI.
- **Reservations.** The access point was first given a static address inside the DHCP pool, where the gateway could lease the same address to another client. Moved to the static band outside the pool.
- **Zone-based firewall.** Before writing the Lab policies, I read the gateway's routing table. The ISP router's subnet is a connected network on the WAN side, so it counts as External. A rule allowing Lab to the internet would also have allowed Lab to the ISP router and the household's devices. The Lab policies block that subnet explicitly. See [networking](networking.md#zone-based-firewall-and-the-lab-vlan).

## 15. A UPS nobody was reading

**Symptom.** After the renumber, the `nut` scrape job stayed down. Nothing listened on its port, and no UPS software was installed on the host at all. The UPS had been plugged into the host by USB the whole time, but a power cut would have run the host until the battery died, with no shutdown and no alert.

**Change.**

- Installed NUT. The driver first failed with "insufficient permissions on everything", because the UPS was plugged in before the package's udev rule existed. Reloading udev rules and replaying USB add events fixed it.
- The UPS firmware reports a different model from the one the USB ID database names. I recorded both and flagged the label check rather than picking one.
- The UPS's own thresholds were 5 minutes and 10 percent, too little to stop two GPU VMs and wait on network storage. The driver now ignores the UPS's low-battery signal and raises its own at 20 minutes or 30 percent.
- The `upsmon` password was generated on the host and written into both config files without ever being displayed.
- Installed a UPS exporter as a hardened systemd service with a dynamic user, after checking its download against the release checksum file.
- Realigned the runtime alert, which used to fire after the shutdown would already have started.

**Test.** Pulled the UPS's mains plug with the loads on it. NUT logged the switch to battery, with about 60 minutes of runtime at 11 percent load. The first pull was 55 seconds and sent nothing, because the alert resolved inside Alertmanager's group wait. A three-minute pull delivered both messages.

**Still open.** The end-to-end shutdown, and whether the BIOS boots the host by itself when power returns.

## 16. The gateway announced the estate into the lab

**Symptom.** The Lab-to-Gateway block policy had counted tens of thousands of hits since the morning. The lab VLAN held only one VM. The gateway's flow view showed nothing for that policy, even with logging on.

**What settled it.** The Proxmox bridge is VLAN-aware, so the host can see every VLAN on its trunk. I ran a 60-second `tcpdump` on the trunk filtered to the Lab VLAN, with MAC addresses shown. Only two senders appeared: the lab VM, making ordinary HTTPS connections, and the gateway itself.

The gateway was sending IGMP reports, UniFi discovery packets, and mDNS records **reflected from the main network**. They included names and addresses for my phone and Mac mini, and a speaker's model, MAC address and serial number. The firewall blocked the lab VM from connecting to any of them, but it could still read their names and addresses.

The cause was the gateway's mDNS proxy, set to Auto. On Auto it reflects every network's service announcements into every other network. Firewall policy controls connections. It does not control what the gateway itself announces.

**Change.** mDNS proxy set to Off. The main network is the only one with my own devices on it, and mDNS works within one subnet without a proxy. A second capture showed no reflected records.

**What did not change.** The counter kept rising, about 60 a minute even with the lab VM shut down. So the reflection was a real finding, but it was not what the counter counted. I tested the explanation one variable at a time, proxy off and then the VM off, and kept only what each step showed. The remaining traffic is most likely the gateway's own IGMP and discovery packets on the Lab interface. That is recorded as unproven.

**Lessons.** Segmenting with firewall rules is not the same as isolating a segment. Check what the gateway puts on the wire, not only what it allows through. When a vendor's flow view is empty, capture on the wire before concluding there is no traffic.

## 17. Segmentation that quietly sent LAN traffic to London

**Context.** Moving the work desktop VM into the Untrusted zone. The plan said Tailscale would be unaffected, because it leaves through the WAN and its own ACL already limits the desktop to two hosts.

**What I measured.** Before the move, I took a baseline with `tailscale ping` from work01. Both of its allowed peers, the NAS and the Mac mini, answered directly over the LAN, in 1 ms and 7 ms. After the move, both answered `via DERP(lhr)` in 25 to 35 ms, with "direct connection not established".

**Why it mattered.** Nothing failed. Syncthing synced and the message relay worked. But traffic between two machines on the same switch was now going out over the 100 Mbps PowerLine link to a relay in London and back. Tailscale hides a broken direct path by relaying, so without the baseline I would not have seen it.

**Cause.** Tailscale's direct path is WireGuard over UDP between the two machines' LAN addresses. The new zone blocked everything to the main network except SMB, so the direct path was blocked too.

**Change.** One more policy: UDP 41641 from Untrusted to the NAS and the Mac mini only, with return traffic allowed. Those are the same two hosts the tailnet ACL lets work01 reach, so the gateway policy mirrors the ACL, and the ACL still decides which services inside those hosts work01 can use. Both paths went back to direct, at 1 ms and 7 ms.

**Lessons.** Take a `tailscale ping` before and after any segmentation change. A plan's assumption that an overlay network "isn't affected" by the underlay is a claim to test, not a fact.

## 18. A speaker pair behind a firewall, designed from a capture

**Goal.** Move a wired stereo speaker pair onto an IoT network, keep control from the phone app on the main network, and leak nothing into the other segments. The vendor documents ports but not which side connects or how discovery crosses networks, and its own staff advise against cross-VLAN setups. I set a fallback first: if it failed, the speakers would go back.

**Baseline before any change.**

- A capture on each segmented VLAN, with the mDNS proxy Off. The gateway sends its own service query once a minute on every network. Without that baseline, the first capture after the change would have looked like a leak.
- A capture on the main network while relaunching the app. The app discovers by mDNS and by SSDP at the same time. Only mDNS can cross this gateway.
- A passive capture could not see the speaker's full service record. The phone's repeat queries listed answers it already had, so the speaker stayed silent, and other replies went unicast to the phone's switch port. So I asked the speaker directly with `dig @<speaker> -p 5353 -t PTR _sonos._tcp.local`. The answer gave the control port, TCP 1443, and the protocol. That one port became the whole allow rule.

**Change, one stage at a time.**

1. The IoT network and zone, with seven policies. A pre-filled factory address in the DHCP guarding field was corrected before any device joined.
2. The mDNS proxy set to Custom: the main and IoT networks only, the speaker service only. The scope was proved both ways while the speakers were still on the main network. A capture on IoT showed the gateway forwarding the app's query (the positive control). Captures on Lab and Untrusted showed only their baseline (the negative).
3. Both switch ports moved together, because the two speakers form a stereo pair, then both unplugged together so they took new leases. Their WiFi was already off, so no wireless mesh could bridge the old and new networks.

**Result.** The app found and controlled the pair, both channels. The control policy counted 160 hits. That counter is the proof, because the gateway cannot generate traffic into IoT on that port itself. Lab and Untrusted still showed only their baseline.

**One wrong reading, caught.** AirPlay was first reported as still working. That test used the phone's Now Playing controls for the speaker app, which run through the app on 1443. Tested properly, from another app with the speaker app closed, AirPlay was gone, as the proxy scope implies. I left it off.

**Lessons.** Find out what a client actually does before writing cross-VLAN rules. Ask an mDNS device directly when a capture comes up empty. Prove a proxy's scope with a positive and a negative capture. Test a feature from a path that cannot borrow another feature's working route.

## 19. A desktop backup that grew from 24 to 447 GiB

**Symptom.** The work desktop's nightly archive was 24 GiB on 11 October. A week later one run wrote 195 GiB, the next 375 GiB, and a manual run 447 GiB. The backup share's usage climbed with each one.

**Diagnosis.**

- `df` inside the VM showed 456 GB used on the root filesystem, and `du` put 416 GB of it in one directory: a game library I had installed on 14 October. The snapshot list confirmed the install date.
- The VM's filesystem is Btrfs with zstd compression. vzdump compresses with zstd too, so it had almost nothing left to save. The archive tracks used space, not the disk size.
- The offsite job carried the 195 GiB archive over the 100 Mbps PowerLine link at under 3 MB/s, for about half a day.

**A wrong reading, caught.** Proxmox showed the backup share with a 1 TiB total, and I read that as the volume's free space and predicted a Sunday shortfall. The total is the shared folder's quota in DSM, and two days later it read 2 TiB. The prediction was wrong. The quota is the real ceiling, and the volume's free space had never been recorded, so I read it in Storage Manager.

**Decision.** Removing the library would have kept an earlier decision that gaming stays off the host. I chose to keep it, on a disk that backups skip, because the games can be downloaded again from the store and are not worth backing up.

**Change.**

1. Added a 600 GB second virtual disk with `backup=0`, hot-plugged.
2. Formatted it Btrfs, mounted by UUID with `nofail`, so a missing disk cannot stop the desktop booting.
3. Moved the library with the store client's own move tool, then ran `fstrim` on the root filesystem so the thin pool got the freed space back.
4. Freed the three large archives by hand.

**Result.** The next manual archive was 36.8 GiB. An archive that size cannot hold a 340 GB library, so the exclusion works as configured. The share dropped to 24% used.

**Lessons.** Read the guest's own used space before blaming the backup tool. On a compressed filesystem, plan backup space from `df`, not from the compression ratio vzdump shows. Before predicting a shortfall from a storage total, find out which limit that total is.

**Since then.** By late November the archive had grown again, to 123 GiB, with 93G in use inside the VM. Two causes. First, the thin pool still held blocks the guest had freed. The host showed 25% of the 600 GB disk allocated, and one `fstrim` in the guest dropped that to 16%, although the trim timer was enabled and the mount used async discard. vzdump copies allocated blocks, used or not. Second, snapper's default limit of 50 snapshots on a rolling distribution held 35G of replaced package versions. I cut the limit to 10, moved 14G of game mods to the library disk by copy, compare, then delete, and trimmed again. The root filesystem went from 93G to 50G, and the host's allocation to 9%. The archives taken after the clean-up read 47 to 48 GB, and the first one after the disk moved to another pool 44.9 GiB, in the range expected. The `df` lesson above holds only after a trim: compare the host's allocation with `df` in the guest before reading archive growth as data growth.

## 20. A guest network that needed no custom rules

**Goal.** A guest WiFi network that reaches the internet and nothing else, with no guest able to reach another, on the gateway's own guest zone.

**The plan was nearly wrong twice.**

- I planned a custom rule to block the ISP router's LAN. After the network existed, the zone held a built-in rule blocking every private range. Before it existed, the zone showed only a default block, so reading it first would have led to a duplicate rule. I dropped the custom rule.
- The plan named a switch port to set to the guest network. Before changing it, the live port list showed my notes had two ports swapped. The named port carried the Mac mini. Changing it would have moved a managed Mac onto the guest network.

**The form changed a setting behind my back.** The new SSID defaulted to a captive portal. Switching to a standard SSID reset WPA2/WPA3 to WPA2 only. A full reread of the form caught it.

**Test design.** One laptop on the guest SSID with Tailscale quit, so the subnet route could not reach what the guest network should not. Its own DNS profile resolves over DoH, so I tested the gateway's resolver with `dig` against the guest gateway. Every private target timed out: the NAS, the gateway's admin on two networks, the ISP router, a speaker on the IoT network. A public site loaded. For isolation, ping between two guest clients failed, and the same pair answered on the main network. Without that positive control, the failed ping proved nothing.

**What I could not explain.** The hit counters. The rules that should have blocked the private ranges stayed at zero, a different built-in rule counted thousands, and the captive portal rules counted with no portal enabled. A counter shows where the gateway logged a packet, not which rule decided its fate. The deny is proven from the client. The attribution waits for a syslog receiver.

**Lessons.** Read a zone's built-in rules after the network joins it. Read the live port list before changing a port. Reread a whole form after it changes mode. Strip the test client of overlays first. Pair every isolation test with a positive control. Treat hit counters as supporting evidence only.

## 21. A video-editing VM that booted to a cursor

**Symptom.** edit01 showed the firmware splash and the boot menu, then a black screen with a white cursor. The TV had signal. It had gone unnoticed for weeks.

**Leads, before looking.** It was the VM's first boot on a new firewall zone and on a newly upgraded host kernel, so both were suspects. So was missing CPU pinning.

**What settled it, in order.**

1. `qm agent 104 ping` and `network-get-interfaces` from the host. The guest agent answered, with an address on the new network. The OS and the network were up under the black screen. That ruled out the network lead in a minute.
2. A text console. `nvidia-smi` could not reach the driver. The display manager had failed three times to start the display server.
3. `rpm -q kernel --last` and the module tree. The NVIDIA module existed only for the previous kernel. A routine `dnf upgrade` six weeks earlier had installed a newer kernel and made it the default.
4. The VM config. CPU pinning was already set, so my notes were wrong on that point too.

**Cause.** The NVIDIA driver had been installed with NVIDIA's `.run` installer without DKMS, so it was built for one kernel only. With nouveau blacklisted, the first boot on the new kernel had no display driver. The fault predated both the firewall move and the host upgrade.

**Change.** Snapshot first. Installed the same driver version again with `--dkms` on the running kernel. `dkms status` then listed it for that kernel, and future kernel updates rebuild it. After a reboot the login screen came up, `nvidia-smi` showed the card, and DaVinci Resolve opened. I then finished the VM's checks on its firewall zone: lease, internet, and Tailscale showing internet-only peers.

**Also corrected.** My notes had the OS as Rocky Linux 8.6; it had been 8.10 since its build. An attempt to check `dkms` on a system without it triggered PackageKit's prompt, and answering yes installed a package: a change I made without meaning to.

**Lessons.** Ask the guest agent before debugging a black screen. Install out-of-tree drivers with DKMS, and check `dkms status` after a guest kernel update, before the reboot. Read the release file before recording a guest's OS.

## 22. A Docker engine on the hypervisor that nobody recorded

**Context.** A planned upgrade of the Proxmox host, held for a week until the GPU test closed: 191 packages and a new kernel.

**Found first.** `apt update` listed a Docker package source. `dpkg -l` showed Docker Engine and containerd installed two months earlier, with no containers and no images, and nothing in my notes. The install date matched the day I hand-built a container that runs Docker Compose. The likeliest explanation is that container's install command run in the host shell. I cannot prove it.

**Why it mattered.** Docker sets the iptables FORWARD policy to DROP. Guest traffic on the Proxmox bridge was unaffected only because `net.bridge.bridge-nf-call-iptables` was 0. Turning on the Proxmox firewall for any guest NIC can set it to 1, and then every bridged guest packet would meet Docker's DROP. A latent outage, waiting for an unrelated change.

**Change.** Stopped Docker and containerd, purged the packages, deleted their data directories, the package source and its key. The next `apt update` showed no Docker source. Then the upgrade, with `apt full-upgrade` so the new kernel package came in, and the old kernel kept in the boot menu as the fallback. After the reboot, the FORWARD policy read ACCEPT, every guest came back, both GPUs were bound to vfio-pci, and both drove their VMs on the new kernel.

**Lessons.** Audit a hypervisor's package sources against your notes before upgrading it. Check `dpkg -l` for anything that belongs in a guest. Keep Docker in guests.

## 23. An exit node bought for its IP, and an SSH rule that did nothing

**Context.** I wanted a Norwegian IP for Norwegian TV that is limited to Norway, for language study. My first reason was the direct undersea links from the UK to Norway. That reason was wrong: an exit node is where traffic leaves, so for anything in the UK a Norwegian exit is a detour. The UK exit stays the daily default.

**Choosing the provider.** The first offer I found was a VPS site named after the country. Its page named a third-party company, ran orders through another company's client area, sat on a Norwegian datacentre operator's servers, and contradicted itself on location, cores and refunds. I bought direct from the datacentre operator instead.

**The test before the build.** An IP lookup site proves geolocation only. Streaming services also check datacentre ranges, so the go/no-go was a programme that plays only in Norway. It played, so I kept the server.

**Build and hardening.**

- Tailscale installed and advertised as an exit node under the existing exit-node tag. The image had no `curl`, so the install script failed first and the next pasted line ran anyway, harmlessly.
- Password and keyboard-interactive SSH off, then public TCP 22 dropped at the provider's firewall rather than on the host, so a host-side mistake cannot lock me out. A port test from home then timed out, as intended. The way back in is the provider's console, with the root password in my password manager.
- `unattended-upgrades` installed. It did not switch itself on: the APT setting read empty until I wrote the config by hand and read it back.

**The SSH rule.** My policy had a Tailscale `ssh` rule to the exit-node tag, recorded for weeks as probably inert because no network grant reached that tag. `tailscale ssh` to the new node timed out with the node online, which confirmed it. I added one narrow grant, members to the exit-node tag on TCP 22 only. After that, Tailscale SSH opened a root shell on the new node and on the UK node. Tailnet traffic arrives inside WireGuard over UDP, so the provider firewall rule on TCP 22 does not affect it.

**Lessons.** Pick an exit node's location for the IP it gives you. Test the purpose against the service itself before building out. A Tailscale `ssh` rule needs a network grant to the same destination. Close public SSH at the provider, and keep a console route in.

**Since then.** The Finnish exit node was retired a week later. Before deleting it I checked its peers: the only active one was my own SSH session, and nothing had used it for days. The policy file and DNS held no reference to it. Then the node came off the tailnet and the server was deleted. Three exit nodes remain. All three were patched on 8 November, which showed that switching unattended-upgrades on was only half the job ([case study 31](case-studies.md#31-exit-nodes-that-patched-themselves-and-never-rebooted)).

## 24. A Platform SSO join refused by a setting I changed the day before

**Symptom.** The replacement Mac enrolled in Intune, then Platform SSO registration failed with "Registration failed and will automatically retry in a few minutes". The Mac mini had registered the same way the day before.

**What settled it.** The Mac's dialog gave no reason, so I went to the Entra audit log and filtered on the Device Registration Service. One failed Register device entry, for my daily account: "Administrator policy does not allow user ... to device join". That pointed at Entra's Device settings, where "Users may join devices to Microsoft Entra" read Selected, with only the admin account in it.

**Cause.** I had narrowed that setting during the admin account split the day before and not recorded it. My notes still said All. The Mac mini's registrations ran before the change, so the pilot never hit it. Platform SSO joins the Mac in the signed-in user's name, so the daily account needs join rights.

**Change.** A group holding the daily and admin accounts, set as the only entry in that setting. Not All, because All includes the break-glass accounts, which every Conditional Access policy excludes, and nothing should be joining devices as them. Not the Platform SSO user group either, so SSO targeting and join authority stay separate. The retry then joined the Mac.

**Lessons.** When a Platform SSO registration fails, read the Device Registration Service audit log before guessing. Record every tenant setting changed along the way, including ones changed in passing. This one surfaced a day later on a different machine.

## 25. An API key that synced to every device

**Context.** My Obsidian vault syncs through Syncthing, with the NAS as the hub. The vault's Khoj plugin connects to my self-hosted Khoj instance with an API key. The new Mac needed its own key.

**The wrong conclusion.** The old Mac connected to Khoj with an empty key field in the plugin's settings file. I read that as "the plugin keeps the key per device" and did not test it. I created a key for the new Mac and entered it. The plugin wrote the key into its settings file inside the vault, and Syncthing carried it to every vault device, the NAS, and from the NAS towards the offsite backup. I found it by checking the file afterwards, with a count and a length, never the value.

**Containment, then rotation.** Rotating first would only have spread the new key the same way. So the order was:

1. An ignore pattern for that one file on the NAS hub, then on both Macs. Syncthing does not sync ignore files between devices, so each device needs its own.
2. Rescan everywhere and confirm Up to Date, with "Reduced by ignore patterns".
3. Delete the key on the Khoj server and create a new one under the same name, in one step.
4. Enter the new key on the new Mac only, then prove it stayed there. The settings file hashed differently on the two Macs, and the old Mac's copy held the revoked key.

The leaked key still sits in each old copy of the file and in backups. Ignored files are left on disk, not deleted, and backups are not rewritten. It is revoked, so every copy is dead. The key never went into a chat.

**Also found.** Eleven Syncthing conflict copies of plugin settings files, which sync to every device like any other file. I diffed each against the current file before deleting it: the plugin lists matched, and one minor setting had been lost.

**Lessons.** Prove where an app stores a secret before entering one on a synced device. Plugin settings in a synced vault are shared state, so exclude per-device files before the first device writes them. Contain first, then rotate.

## 26. A server-side connector blocked by a device policy

**Symptom.** A Microsoft 365 connector for an AI assistant, linked to my daily account, failed every sign-in with AADSTS530003, device required to be managed.

**What the sign-in log showed.** A non-interactive sign-in to Microsoft Graph with no device, OS Linux, client app Browser, and a Node.js identity library as the user agent, from the vendor's network. The connector redeems tokens on its own servers. My compliant-device policy applied, because Graph carries Office 365 audiences and Linux is in the policy's platform list, and it failed, because a server process can never present a device.

**The first fix considered was wrong.** Excluding the connector's app from the policy. Conditional Access targets the resource the token is for, not the client asking for it, so that exclusion would have changed nothing. It was dropped before anything was saved.

**Design.** Three constraints: the exclusion as narrow as Microsoft allows, nothing weakened for the admin account, and a control on whatever path it opens.

1. Move the admin account first. A new policy requires a compliant device for the admin account on all resources. I proved it with an admin sign-in before touching the original policy.
2. Exclude only the vendor's published egress range from the original policy, as a named location marked not trusted. Not the app, the user or the platform. The admin account is excluded from it too, now that it has its own.
3. A compensating policy on that range only, for the daily account only: require MFA, with a seven-day sign-in frequency. Report-only first, then on.

**Evidence.** Before: the connector failed under the device policy. Report-only: the connector signed in, the device policy read not applied because of the location exclusion, and the new policy read report-only success. Enforced: success, with the MFA and sign-in-frequency controls satisfied.

**Proving enforcement needed a fresh token.** After switching the policy on, the next log export held no connector entry at all. That was not a pass. Conditional Access is evaluated only when a token is issued, and the connector was running on a cached one. A fresh call the next morning produced the enforced result.

**Residual risk, recorded.** The excluded range is shared by every customer of that vendor. A stolen refresh token replayed from it would skip the device check. The compensating policy limits that with the MFA claim and the seven-day re-authentication. It does not stop a replay inside that window. In a client tenant this would need a written risk decision from the data owner, and a scheduled check of the vendor's published range.

**How the consent was granted.** The audit log's portal view showed nothing, so I exported it. The export held the record. My daily account had granted organisation-wide admin consent sixteen days before the connector's first sign-in, while it still held Global Administrator. It was the same pattern as the [admin consent incident](m365-endpoint-labs.md#tenant-administration-incident-an-accidental-admin-consent), and it happened before I split the admin account out. The connector registers two enterprise apps, each with its own grant. I set Assignment required on both and assigned only the daily account. That restriction turned out not to bind administrators ([case study 28](#28-a-deny-test-that-passed-the-wrong-way)).

**Not yet shown.** The compensating policy refusing a token without an MFA claim, and the seven-day re-authentication happening in practice.

## 27. Wake-on-LAN that my notes said was on

**Symptom.** The host never woke from power-off. It had been an open fault for three weeks, and the main suspect, a forced NIC link speed, had already been ruled out.

**What I checked, in order.**

- **Link in standby.** With the host off, the switch port and the board's port both showed link lights. So the NIC kept standby power, and the firmware's power-saving mode was not cutting it.
- **The sender.** The wake command printed the right MAC and the current broadcast address. The host stayed off.
- **The wire.** A packet capture on another wired Mac on the same network caught a 102-byte UDP packet to the broadcast address on port 9, from the NAS. That is a magic packet's exact payload: six bytes of FF and the MAC sixteen times. So the packet left the NAS and crossed the switch.
- **The firmware.** The BIOS power screen read Power On By PCI-E: **Disabled**. My notes had said "WoL on" for weeks, from a source I cannot trace. Nothing pointed to a BIOS reset, since other settings made in October had survived.

**Change.** Power On By PCI-E enabled and saved, with a photo before and after. After the next normal shutdown, one wake command booted the host, confirmed in the host's boot list.

**A near-miss.** The first test plan cut power at the PSU switch. The same BIOS screen showed Restore on AC Power Loss set to Power On, so restoring power would have booted the host by itself and proved nothing. Caught before it ran.

**Side effect.** The host's catch-up backups, which start soon after a boot that follows an overnight power-off, were cut short by the test shutdown. I checked for leftover locks and partial files on the NAS, found none, and reran both jobs clean.

**Lessons.** Read the firmware setting itself before trusting a note that says it is on. Capture on the wire to split sender faults from receiver faults. Before a power-cut test, check what the board does when power returns.

**Repeated.** The second test came a day later, from my workplace over the tailnet. The host's boot list showed a normal shutdown the night before, and one wake command booted it. I waited for its catch-up backups to finish before shutting it down remotely.

## 28. A deny test that passed the wrong way

**Context.** The AI assistant's Microsoft 365 connector holds an organisation-wide grant ([case study 26](#26-a-server-side-connector-blocked-by-a-device-policy)). I set Assignment required on both of its enterprise apps and assigned only my daily account. To prove the restriction, I connected the connector as my admin account and expected a refusal, AADSTS50105.

**It connected.** The assistant read the admin account's profile and granted scopes through Microsoft Graph.

**Contain first.** Before reading anything, I disconnected the connector, revoked the admin account's sessions, and reconnected it as the daily account. A Graph call through it then returned the daily account.

**Why assignment did not refuse.** Both apps listed only the daily account, and Assignment required read Yes on both. Microsoft's troubleshooting article for AADSTS50105 says it plainly: the assignment requirement does not apply to Global Administrators. The admin account is one. So are both break-glass accounts. My test used the one kind of account the control ignores, so it could never have shown the control working.

**Why my admin device policy did not refuse either.** The connect started in a browser on a compliant, Entra-joined Mac. Every later token on that session carried the Mac's device claims, including the ones the vendor's Linux servers redeemed. A compliant-device policy shows where a session started, not where its tokens are used.

**Change.** A Conditional Access policy that blocks the admin account from the connector's server app. Conditional Access does apply to administrators. The policy simulator lists it as applying with Block access. I have not yet repeated the connect to see it refuse live.

**Residual risk, recorded.** The break-glass accounts are Global Administrators excluded from every policy, so neither assignment nor the new block stops them. Accepted, as the recovery path. The daily account can still authorise the connector from an unmanaged machine, since no device policy targets the server app.

**Lessons.** A deny test only counts if the test account is subject to the control. Restrict administrators with Conditional Access, not assignment. When an expected failure succeeds, that is the finding: contain it, then read the logs.

## 29. A retired mailbox still trying to sign in

**Symptom.** A non-interactive sign-in export showed the NAS's old alert mailbox failing token refresh every morning at 04:00, from home, with the user agent "Synology". My notes said nothing had tried to use that mailbox for weeks, and its app grant had been deleted.

**What I checked.** The NAS's cron table had one 04:00 entry, a scheduled task. That task was an rsync job pulling from a VPS retired three weeks earlier. It failed every night, and each failure made the NAS try to send a notification through the retired mail sender, which tried its dead token.

**Change.** Deleted the task. The NAS's alerts already go through Synology's own notification service. Its last copy of the old VPS's files, 3 MB, is still to be archived or deleted.

**Also caught.** While cleaning up in Entra, I nearly deleted the NAS's single sign-on app registration, which has a similar name. I stopped before saving. Check an object's app ID before deleting it, not its name.

**Lesson.** Sign-in logs for a retired account can point to a stale job on another machine. When decommissioning a server, search every machine's schedulers for jobs that call it.

## 30. My own gateway blocked my Git fetches as a scan

**Symptom.** I set up a deploy script on the Mac mini, run over SSH from the MacBook, that pulls a small app's release from GitHub and restarts its containers. The first run worked. The second hung at `git fetch`. Nothing had changed on the Mac mini in the five minutes between them.

**What I checked.** From the Mac mini, a plain TCP test to GitHub on port 22 timed out, while GitHub on 443 and GitHub's SSH-over-HTTPS host on 443 both connected. So the network worked, and only one port was failing. A path that worked minutes earlier and now drops silently points at something on the path, not at keys or config. The gateway's log had two "Threat Detected and Blocked" events from the Mac mini to GitHub on port 22, five minutes apart. The signature was 2003068, "ET SCAN Potential SSH Scan OUTBOUND". A handful of fetches and SSH checks in a few minutes looked like a host scanning outward, and the IPS dropped it.

**Change.** I left the signature on. It is the alert a compromised machine scanning outward would raise, and I would rather route around it than turn it off. The Mac mini's SSH config now sends GitHub traffic to GitHub's SSH host on port 443. I checked that host's key against GitHub's published fingerprint before trusting it. The script's Git SSH also got a 10-second connect timeout, so a blocked path fails fast instead of hanging. The third run fetched over 443, recreated the container, and it came up healthy. The MacBook is not exposed to the same rule while it uses the UK exit node, since its traffic leaves inside the tunnel.

**Also caught.**

- The first run reported success but changed nothing. With every build layer cached, `docker compose up -d --build` left the old container running on a bare image ID. The script now passes `--force-recreate`, and I check the container's created time after a deploy.
- Remote Login on the Mac mini had no host keys until I generated them, so the first config test failed with `no hostkeys available`. Login is key-only for one user, and a forced password login was refused, which proves the setting rather than just reading it. The tailnet grant allows SSH to the Mac mini from the MacBook only.
- I pasted an SSH config block into an interactive zsh prompt instead of into the file. zsh on macOS does not treat `#` as a comment there, and command lookup ignores case, so `HostName` ran `/bin/hostname`. It refused to rename the Mac without sudo. I checked all three of the Mac's names afterwards. Config now goes in with a heredoc.

**Lesson.** When a connection that just worked starts timing out, read the gateway's security events before changing keys or config. A security control that blocks your own traffic is working. Route the legitimate traffic around it rather than switching it off.

## 31. Exit nodes that patched themselves and never rebooted

**Context.** Four Tailscale security bulletins were reported in late October, fixed in a client release my three exit nodes did not have. I read them from third-party summaries, not Tailscale's own page. Some sit in the Tailscale SSH server, which all three run. The exposure was low, since their SSH rules give root sessions to my own devices only, but the admin console showed all three behind.

**What I checked first.** On each node: the running kernel, the Tailscale version, the Debian release, the unattended-upgrades setting, the kernels in `/boot`, and `/var/run/reboot-required.pkgs`. Then a simulated `apt full-upgrade`, to see that nothing would be removed.

**Finding.** Unattended-upgrades was on and working on all three. It had installed every Debian update, kernels included. Nothing had ever rebooted the nodes. The UK node still ran the kernel it was built with, from August 2025, with eleven newer kernels installed and waiting. The German node had nine waiting and the Norwegian node one. Apt showed only six packages pending, so the package list looked nearly current while the running kernel was over a year old. Tailscale lagged for a separate reason: its own package repository sits outside the origins unattended-upgrades installs from.

**The upgrade.** Upgrading Tailscale restarts its daemon, which ends the Tailscale SSH session the upgrade runs in. So each upgrade ran as its own systemd unit with a log file, which outlives the session. On every node the session dropped, and after reconnecting the unit read finished and the log ended cleanly. Then a reboot, then the kernel, Tailscale version and failed units read again, then an exit test from another device through each node. Before rebooting the UK node, I opened its provider's web console to confirm the way back in.

**Change.** Each node now reboots itself after an update that needs it, at a set time, staggered so the three never go down together. One node runs on Oslo time and the others on UTC, so I read each node's time zone before choosing its slot. Tailscale now updates itself on all three. All three run the current kernel and Tailscale release.

**What this corrects.** Case study 23 checked that unattended-upgrades was switched on, and stopped there. That was half the job. A node that installs patches and never reboots is not patched.

**Since then.** By 28 November all three nodes ran a newer kernel than the one I rebooted them onto by hand, with no reboot pending, so the automatic reboots work. Tailscale's auto-update did not keep up: all three read it on and still ran the previous release sixteen days after the next one. I updated them by hand, again in their own systemd units. I also read Tailscale's own bulletin page this time. It confirms the four October bulletins and their fixed version.

**Lesson.** Judge a host's patch level by its running kernel, not by apt. Compare `uname -r` with what is installed, and set automatic reboots with a time. Third-party repositories need their own updater or a deliberate origin entry.

## 32. A NAS update that silently stopped vault sync for nine days

**Symptom.** Nothing in my Obsidian vault was syncing. The NAS is the Syncthing hub. Its web UI listed every device as disconnected, showed the folder up to date, and read two of two listeners working.

**What I checked.** Every peer had failed together, so the fault was at the hub. Each device's last-seen time on the NAS was 30 October, the morning I updated the NAS's Tailscale package by hand. The NAS's own outbound attempts to devices on its own LAN failed with "network is unreachable", which happens when the source address a service is bound to has gone. Syncthing on the NAS listens only on its tailnet address. `ip -br addr show tailscale0` on the NAS answered that the device did not exist.

**Cause.** The package update had left Tailscale running in userspace mode, with no kernel interface. Everything that listens on all interfaces kept working: the subnet route, `tailscale ping` and the NAS admin page over the tailnet. That is why the update looked clean when I checked the route straight afterwards. Only the one service bound to the tailnet address stopped. Its listener count still read healthy, because the sockets were opened before the address went away.

**Change.** From a LAN session, since restarting Tailscale ends sessions over the tailnet: Tailscale's host configuration command, a package restart, then a Syncthing restart. The interface came back with its address and both Macs read up to date within minutes. A boot task now does the same at every start. Its first version waited for the interface to exist, and the interface appeared a few seconds before its address, so the task now waits for the address itself, with a timeout. A manual run proved it with no other step.

**Also found.**

- An older boot task already existed, recorded as covering package updates. The outage disproved that record. I built the new task before reading it, so both exist until the old one is deleted.
- The traded-in Mac mini was still listed as a device on the NAS. Removed.
- Four sync conflict copies appeared once sync resumed. I compared size, hash and the lines each side lacked before deleting them. They were the stale side.

**The next update.** On 15 November the next Tailscale package updated cleanly, with the interface holding its address straight away. One clean result does not prove the cause is gone, since it was never found. After every update on the NAS I read the interface and the sync status, not `tailscale ping`. The update in December was the second clean one in a row.

**Still open.** Nothing alerted for nine days. The monitoring container cannot reach the NAS's tailnet address, by design, since no grant lets one infrastructure node reach another. A sync check needs another vantage point. Until I choose one, I read each device's last-seen time during the weekly NAS check.

**Lesson.** A health check that passes through a different path from the service proves nothing about the service. After a network change, test the exact address and port each service binds to.

## 33. A sync client that never sent a packet

**Symptom.** Synology Drive on the Mac mini showed a connection error. Its sync task said the server's certificate had changed, and re-entering the connection failed with "check your network settings". The Proxmox UI did not load from the Mac either, which pointed me at the network.

**What I checked, in order.**

1. Routing and the VLAN. The Mac, the NAS and the host are on the same network, so their traffic never crosses the gateway. From Terminal, the Drive port and the admin port on the NAS both answered. The Proxmox host did not answer at that hour either. It is usually off overnight, so I set it aside.
2. A NAS upgrade. The NAS's version file dated its last upgrade to before the Mac mini was set up.
3. The certificate. I suspected the Drive server would not present an elliptic-curve certificate. Instead of reissuing the real certificate as RSA, I bound a temporary self-signed RSA certificate to the Drive server. It failed the same way, so the theory went, and the renewal path stayed as it was.
4. The client's logs. The first secure-channel failure was logged on 19 November, the day the client updated itself to a new build. None of the client's logs back to 13 November held one before that. On the NAS the Drive service was listening and its own log held no errors.

**What settled it.** A packet capture on the NAS, filtered to the Mac and the Drive port, during a connect attempt. It saw zero packets. The client never sent anything, which cleared the server, the certificate and the path in one step.

**Cause.** In macOS Privacy & Security, the client's Local Network permission was off. I turned it on and the connection and the sync task went green. Most likely the self-update reset it. That rests on the timing and is not proven. Terminal has its own grant, which is why every test I ran from Terminal passed.

**The certificate message.** The client had pinned the certificate the Drive server presented when it first paired. The server's certificate binding had since changed, and a binding change takes effect at the service's next restart. Every NAS service is now on one certificate and the old one is deleted, on my own check, not yet read back from a screenshot. The Mac now connects by the certificate's hostname. My DNS answers that name with the NAS's tailnet address, so on this LAN client a hosts entry maps it to the LAN address.

**The same morning.** Firefox on the same Mac could not reach the Proxmox host's LAN address, while Safari and Terminal could. Its Local Network switch read on. Switching it off, quitting Firefox and switching it on fixed it. Two apps on one Mac with a broken grant in one morning, by two different routes. The cause is not known, and it is an open item.

**Lesson.** Capture on the server before blaming the network. Zero packets means the client never sent. After any app update on a Mac, check its Local Network permission before testing the path, and treat a switch that reads on as unproven until the app itself connects.

## 34. An agent's deny list that did not cover its runtime

**Context.** In November I set up a personal AI agent, OpenClaw, on the Mac mini. It runs in its own standard macOS user with no admin rights, I message it from my phone, and beyond replying to me its only outside access is reading one mailbox. Its tool policy denies whole groups of tools, the file system group among them. Under its first model provider I proved that policy by asking for a denied tool and reading the refusal. Then I moved it to a ChatGPT subscription, which runs every turn through OpenAI's own coding-agent runtime, Codex.

**Symptom.** After the switch I asked the agent for its exact tool list. OpenClaw's tools were gone. In their place were the runtime's own, among them `apply_patch`, a file editor, although the policy denied the file system group.

**The first test.** I asked it to write a canary file, run a shell command and fetch a page. All three were refused, and a search of disk found no canary. The write failed with "No usable execution environment is available". I recorded that as luck: a missing environment that an update could supply, not a policy. The agent's log had no line for any of these calls, so it could not settle the question either. I stopped the agent's service and disabled it. Stopping alone would have lasted until the next login, since it is a per-user launch agent. I read the disabled state back.

**What settled it.** OpenClaw's own documentation for that runtime. Any deny entry outside the runtime's audited list of safe denials puts every turn on a restricted surface, with no execution environment. The runtime's tools stay in the list but cannot run. So the refusal I had called luck was the documented control.

**The second test.** I wrote the pass rule down before testing. If `apply_patch` was gone, or still listed and refused with no environment, the agent went back on. If a canary reached the disk, it stayed off and moved back to the first provider. I also turned off OpenClaw's own `apply_patch` setting. The tool stayed in the list, so that setting governs OpenClaw's tool, not the runtime's. The canary write was refused with the same message, and a search found no file. The agent went back on.

**What I keep.** At least one group entry in the deny list. A list holding only the audited names would put turns back on the full surface, with an execution environment. After any change of runtime, provider or model, I read the tool list again and test each risky class with a request whose result I can check on disk.

**Still open when this was written.** The fallback to a second provider at a usage limit, and a multi-step mail task. The mail task passed in December. The fallback was never seen working, and the subscription ended on 30 December ([case study 62](#62-an-approval-that-belonged-to-the-runtime)).

**Lessons.** Under a provider runtime, an agent's tool list is not its control surface. Read the framework's own policy docs before judging it. A refusal counts when the docs tie it to a policy and a canary on disk confirms it. A log can only audit what it records.

## 35. Two alert rules that fired on the wrong event

**Context.** I am moving Prometheus, Alertmanager and blackbox_exporter from the monitoring container to the NAS, so monitoring stops going dark with the host, which is off most nights. The new stack runs in parallel with the old one, its alerts sent nowhere, until it proves itself. The move is still in progress and will get its own write-up.

**Symptom.** Comparing the alerts firing on both systems, the new one showed `NvmeDriveVanished` for all three NVMe drives. The old one showed nothing.

**Cause.** The rule kept drives present now and absent five minutes earlier. In PromQL, `A unless B` keeps what is in A, and A was the drives present now. So it fired when a drive appeared and never when one vanished. On the old system every drive had been present for months, so it stayed quiet and looked healthy. The new system had five minutes of history and saw every drive appear at once.

**Test before the fix.** promtool, at the version the existing server runs, unit-tests a rule against made-up series. Two cases: one drive appearing, one vanishing. The old rule fired for the new drive and missed the vanished one, which proved the test could see the fault. The corrected rule also requires the host's exporter to be up, so a dead exporter does not read as every drive vanishing. It passed both cases. I applied it on both systems, and both then showed only the watchdog.

**The second rule pair.** The alert history on both systems held `UpsLowBattery` and `UpsRuntimeLow`, while the UPS read on mains. Under the lab's peak load the UPS's runtime estimate falls below its own low threshold, and it raises its low-battery flag while still on mains. NUT's shutdown acts only on battery and low battery together, so the host shutdown was never at risk. The alerts were wrong. Both now also require the on-battery flag. A three-case test failed the old rules on mains under load and passed the new ones. Applied on both systems.

**What this corrects.** My monitoring notes say every new alert is proved by making it fire. That proves the alert path. Neither of these rules had been tested against data that should and should not fire it.

**Lessons.** Unit-test an alert rule with data that should and should not fire it, and run the old rule through the test first. A parallel run of a new monitoring system is a free test of every rule: treat any difference in firing alerts as a finding, not noise.

## 36. Moving monitoring off the host it watches

**Context.** Monitoring lived in mon01, a container on its own drive inside the host. That survived a failed host drive, but the host powers off most nights, so monitoring went dark with it, and the NAS's dead-man's switch read every night as an outage. I moved the stack to the NAS, which runs around the clock on its own UPS. A small VPS was the other option. Most of the data comes from inside the house, and Healthchecks.io already gives the outside view, so the NAS won.

**Parallel run.** The same versions as mon01, in Container Manager, with an Alertmanager that sent nothing. Three containers crash-looped at first start. blackbox could not read its config, because dropping every capability also drops root's right to read a file it does not own. Prometheus could not write its data, because the share's access control refused the containers' user, so the data moved to named volumes. The Proxmox exporter needed a writable temporary folder on its read-only filesystem. Gate 1 ran 24 hours: the alerts firing matched mon01's. The NAS's history held seven more, and the host's boot list put every one inside the night it was off, with mon01 off too.

**What the move exposed.** DSM's firewall read enabled and held no rules, so it filtered nothing. Prometheus and Alertmanager have no authentication, so any LAN client, or any tailnet member through the subnet route, could read every metric or post a silence that muted every alert. Prometheus now listens on loopback, and the firewall admits Alertmanager's port from the Proxmox host alone. The deny rule was first saved as Allow. Only the negative test, from a machine I had proved could reach the port beforehand, caught it.

**Teaching it about the nightly power-off.** Ten scrape jobs for the host and its guests carry a `domain: pve` label. At a clean shutdown a unit on the host posts a silence on that label, and at boot it expires it. It is ordered after the guest service, so the silence lands before any guest stops. A crash or a power loss posts nothing, so those still alert. A rule fires if a silence outlives the boot by 30 minutes. Two rules aggregate the label away, `absent()` and `count by`, so they carry it as a rule label, with promtool tests run against the old rules first. The label edit itself reloaded successfully and changed nothing. The config is bind-mounted as a single file, and an in-place edit writes a new file the container never sees. A restart, and a read of the file inside the container, fixed it.

**Gate 2.** A crash: the host's exporter stopped, and the alert fired unsuppressed. A stuck silence: the rule fired at 31 minutes. A real night: the silence was posted at shutdown, 8 alerts were suppressed with only the watchdog active, and the silence expired at boot 23 hours later.

**Cutover.** The live Alertmanager config holds the Telegram token. A plain copy over the existing file would have kept that file's mode and left the token readable to other share users, so it went across with its permissions kept. mon01 boots with the host every morning, so stopping its services would have brought them back the next day and doubled every alert. They were disabled. A test rule that always fires proved the new path: the firing and resolved messages reached Telegram, and the Healthchecks watchdog stayed green with mon01 silent.

**Found afterwards.** Building a storage row on the dashboard, I queried each metric before using it. Three thin-pool rules read metrics that do not exist. They had never fired, on mon01 or the NAS. No alert covers pool usage yet. That is listed as a gap, with a host collector planned after the soak.

**Still open.** A seven-day soak to mid-December, then mon01 is archived and destroyed. The NAS's own host check and the host heartbeat still read the nightly power-off as an outage. Alert links point at Prometheus's loopback address.

**Since then.** The soak passed and mon01 is gone. The host check and the heartbeat were retired, not taught about the nightly power-off. Reading the soak found a flaw in the silence itself: it lifts before the guests' apps answer, so some boots send false alerts ([case study 42](case-studies.md#42-retiring-the-old-monitoring-container)). Alert links still point at loopback.

**Lessons.** A parallel run across a planned power-off differs by design. Match the differences to the boot list before calling the gate. A successful reload proves the parse, not the change. Read the change back. Query a metric before trusting the rule that names it. Test a deny rule from a source proved to reach the port first.

## 37. An update script that killed its own upgrade

**Context.** Updating the guests by hand took an hour or two every Saturday. I chose one script on the host over handing an agent root: the containers through `pct exec`, the VMs through the QEMU guest agent, the four VMs that share the RTX 5080 started, updated and shut down one at a time under the GPU lock, Windows through the Windows Update Agent API. The desktop, on a rolling distribution with community packages, and the Intune lab device, on its update ring, stay out of it.

**Before the first run.** The first dry run failed on a real VM. The script expected a process ID from the guest agent, and with the timeout I had set, the agent waits and returns the finished result. The offline test had passed because its mock was written around the same wrong belief. The dry run also found a VM in a suspended state, which still holds the GPU. The GPU lock treats any state but stopped as holding the card, and the script now uses that rule too.

**First run: the agent killed its own upgrade.** llm01's upgrade included the guest agent. Its install script restarted the agent, and systemd stopped everything in the agent's process group, the package run that had started it included. The package log showed a start with no end, and `dpkg --audit` showed a new kernel unpacked and not configured: no initramfs, no GPU driver build. `dpkg --configure -a` over SSH finished it. The driver built for the new kernel, and the GPU answered after the reboot. Each package transaction now runs as its own systemd unit inside the guest, polled from the host, and a reboot waits for `dpkg --audit` to print nothing.

**First run: SELinux on the editing VM.** The agent there may not run the package manager. I recommended an SELinux boolean whose name read as "let the agent run unconfined". It covers only programs carrying one particular label, and the denial came back with it on. The fix is one root-owned wrapper with fixed actions and no free input, carrying that label. It lives outside the freeze-hook folders that hold the same label, because the agent runs everything in those at every snapshot.

**Second run.** llm01 went through the new unit path for real. The editing VM's package manager could not resolve its mirror 35 seconds after a cold start, and the script reported it and left the VM running. The next run then said another run held the lock while none was running. `fuser` named the editing VM's QEMU process: it had inherited the lock's file descriptor when the script started it. With the VM started by hand and given two minutes, it then updated through its wrapper, and the editing software opened afterwards. Both Windows VMs failed with exit code 255, and the agent's message was thrown away by my own logging. One pass had run for over 10 minutes when a single failed status call ended it.

**Version 6.** The first command after a start is retried for up to two minutes, because an agent answers ping before it can run anything. A poll survives five minutes of missed replies. Agent errors reach the log. VMs start without the lock's descriptor. A second version of the editing VM's wrapper waits for its mirror to resolve. It was written that day and installed two days later. Both Windows VMs then installed the December security update and finished clean.

**Not yet shown.** Version 6 on the Linux VMs, and a new kernel through the editing VM's wrapper with its reboot and GPU check.

**Since then.** Both shown on 17 December by version 7, which now runs on a timer ([case study 41](case-studies.md#41-weekly-guest-updates-with-a-report-that-cannot-be-skipped)).

**Lessons.** A tool that runs commands through a service it may upgrade must run them outside that service. A mock tests your assumptions, not the platform: run a dry run against the real system first. An SELinux boolean's name is not its scope, and the denial after the change is the proof. An agent that answers ping is not a guest that is ready.

## 38. Monitoring secrets readable by three share accounts

**Context.** Before the NAS became the alert path, I checked who could read the share holding the monitoring stack. It holds the Telegram bot token, the Proxmox exporter's API token and Grafana's secrets.

**Finding.** Three accounts could read it, through the default users group: the disabled guest account, the desktop's file share account, and an account that appeared in none of my records. The desktop sits on the Untrusted VLAN, which is allowed SMB to the NAS. My notes said the desktop's account had no access beyond its one share. That was the ticked boxes, not the effective permissions.

**The unknown account.** Read and write on the documents share, and every application allowed, the NAS's admin portal included. The connection log held its logins, and every one on the visible page came from the gaming VM I destroyed in October, the newest the day before. It was that VM's old mount account. Its only client no longer existed, so I deleted it rather than disabling it. The NAS prints dates month first, and I first read the account's password-change date as February rather than August, so I checked the log's dates against a known event before relying on them.

**Change.** No Access set on each of the other two accounts, not on the group. In DSM, No Access overrides every other grant, and the group holds my admin account too. The desktop's account also had its own home folder, now No Access. Reopened, the permissions held.

**What this corrects.** The roadmap entry of 5 December described the desktop's account as having access to one share. It also had read access to a second.

**Lessons.** Read a share's effective permissions per user, not the ticked boxes. A service account outlives the machine it served: when retiring a machine, list the accounts it used on other systems. Check a log's date format against a known date before reading one.

## 39. Host mail that bounced for two months

**Context.** The Proxmox host emails a report after every backup run, success or failure. Mail is the alert channel I read first each morning. In December I noticed I had not seen a host email in months.

**Symptom.** The host's journal showed nothing for the unit I asked for, because on this host Postfix runs as `postfix.service`. The mail log was clear in one line per message: every notification bounced with `dsn=5.4.4`, because Postfix found no MX record for the recipient's domain. The last report that arrived was in October.

**Isolating DNS.** `dig MX` through the gateway returned NOERROR with no answer for both of my mail domains, while a large provider's MX came through. NextDNS's public resolver answered both. So the fault sat in my NextDNS profile, not in the domains. Its raw DNS logs named it: the MX queries were "Blocked by DNS Payload Delivery", a beta security setting. Allowlisting the domains did not override it. Turning the setting off did.

**The first fix that failed.** With DNS working, the receiving provider deferred the host's mail because the sender's subdomain had no records. I tried relaying through Exchange Online with a certificate connector. The TLS handshake succeeded, and Exchange refused at the recipient stage: the home IP sits in my ISP's residential range on the Spamhaus PBL. That is a policy listing of the whole range. It does not expire, so waiting would not help. I deleted the connector, since it trusted any certificate for the tenant's domain.

**The fix.** Authenticated submission to my mail provider over port 587, with a token made for one address. Postfix needed `libsasl2-modules` before it could log in at all. The provider accepts only the address the token belongs to, so every sender on the host is rewritten to it, which covers cron mail and bounces too. IPv4 only, since the network has no IPv6.

**Proof.** A notification test logged `status=sent` with a queue ID. The message arrived with SPF, DKIM and DMARC passing, and its submission ID header equalled the queue ID Postfix logged, which proves the message that arrived was the one sent. A side effect: the host no longer sends from the tenant domain, so moving that domain's DMARC policy to quarantine no longer waits on it.

**Not yet shown.** A real backup report after the next boot, sent through the new path.

**Lessons.** When mail goes silent, read the MTA log first, then ask the resolver directly and compare it with a public one. A beta security filter can break one record type for some domains. A home IP cannot deliver mail directly: use a provider's submission service.

## 40. A backup filter that never matched

**Context.** In November I found the offsite backup had stopped carrying guest archives, and fixed it with the archive folder back in scope and a file filter excluding VM archives, `*.vma.zst`, to keep them on the NAS by decision. I published that here as the state of things.

**Finding.** The first run after the change took 45 hours and added 759.7 GB, and the nightly runs after it took 2.5 to 3.5 hours, far more than container archives need. Backup Explorer on a December version listed VM archives. The File Filters dialog showed an empty list, which first read as a setting that was never saved. The task's config file held the pattern all along. It had simply never matched anything. I do not know why the extension pattern failed.

**Result.** The VM archives have gone offsite every night since 28 November. That is more protection than I chose, at the cost of hours of upload on a 28 Mbps line each night and about 3 TB of the storage box's 5 TB. I am keeping what has gone up, by decision: the box is flat-priced and has room.

**Change.** A name pattern, `vzdump-qemu-*`, added and read back from the config file. The proof is the next version: a run well under an hour, a few GB added, and no VM archive in Backup Explorer. If it still carries one, the VM jobs move to their own storage outside the offsite task's scope.

**What this corrects.** The monitoring and backups page and the roadmap said VM archives stay on the NAS. They did not.

**Since then.** Proved on 22 December. The newest version in Backup Explorer holds container archives and logs and no `vzdump-qemu-` file, and I confirmed where the list ended before reading the absence.

**Lessons.** Prove a backup filter by what the next version holds, not by the dialog or the saved setting. Prefer a name pattern you can read in the file over an extension pattern.

## 41. Weekly guest updates with a report that cannot be skipped

**Context.** The update script from [case study 37](case-studies.md#37-an-update-script-that-killed-its-own-upgrade) ran when I started it. I wanted it to run every Saturday without me. I kept the schedule on the host as a systemd timer rather than a scheduled AI task, since the job needs root on the host and an agent should not hold that.

**The report first.** An unattended run that stops early is invisible. Version 7 sets an exit trap before it takes the lock or runs any check, and the trap mails the outcome: OK, a failure, an abort with its reason and the log's tail, or a refused run because another holds the lock. I tested the abort and the held lock against mocks before it went near the host. The mail uses the authenticated path from [case study 39](case-studies.md#39-host-mail-that-bounced-for-two-months).

**The catch-up problem.** With `Persistent=true`, a Saturday missed while the host was off runs at the next boot, at the same moment as the backups that also catch up. No timer setting delays only the catch-up. The delay went into the service instead: a pre-start step that sleeps until the host has been up 10 minutes. A unit file needs each `$` written as `$$`. `systemctl show` printed the `$$` back, which proves nothing about what runs. A throwaway unit with the same quoting echoed the computed values, and that was the proof.

**Other changes.** Retries and missed polls are now logged, through their own file descriptor, which every VM start and reboot closes, so a guest cannot inherit it as it inherited the lock before. The Windows count comes from result lines, so an update retried in a later pass counts once. After an OK result for a VM, the script deletes its own pre-update snapshots beyond the newest two, by name pattern. A failed run deletes nothing.

**Proof before the timer.** I started the service by hand, exactly as the timer would. Every covered guest read OK in 16 minutes, and the summary mail arrived a minute later. The editing VM took a new kernel. The script saw a driver build for it, rebooted the VM and listed the RTX 5080 36 seconds later. That was the first new kernel through the wrapper, the item case study 37 left open. One Windows VM's first command failed once with the agent not yet running, and the logged retry went through. Only then did I enable the timer.

**Not yet shown.** The first scheduled run, on Saturday 19 December.

**Since then.** The first scheduled run on 19 December mailed OK and took its snapshots on both VMs. The first catch-up after a missed Saturday is still to be read.

**Lessons.** A scheduled job needs a report it cannot skip, sent from a trap set before the first check. A missed timer fires straight after boot. Put any delay in the service. Prove a scheduled job by starting its service by hand before enabling the timer. Let an automatic job delete only what it made, and only after it succeeded.

## 42. Retiring the old monitoring container

**Context.** Monitoring moved to the NAS in December ([case study 36](case-studies.md#36-moving-monitoring-off-the-host-it-watches)). The old container stayed for rollback through a soak of at least seven days, and Gate 4 had to pass before I destroyed it.

**The soak.** Eleven clean shutdowns. The host's journal showed each one post a silence and the next boot expire the same silence, within 41 seconds of boot. No boot expired a silence without a shutdown before it, so there was no crash. No notification failed, and at most one silence was ever active.

**A misleading first reading.** My query for the stuck-silence rule over 10 days returned 1. It had no `alertstate` filter, and `ALERTS` holds pending alerts too. The rule goes pending for the 40 seconds each silence lives after boot and never fired.

**The 20 messages.** Telegram had sent 20 notifications. My subquery with a one-minute step had counted 3 minutes with extra alerts, so I read the receiver's history instead. All 20 came in four batches, each within a minute of a boot's silence expiring, each resolved about five minutes later. The silence lifts about 40 seconds after boot, while the application probes still fail, so the alerts that had fired under it overnight went straight out. False alarms, and no fault missed. Still open, with the fix planned: the host waits until no host alert is firing, up to 10 minutes, before it lifts the silence, unit-tested against a mock Alertmanager first.

**Since then.** Fixed and proved on a real boot on 22 December ([case study 44](case-studies.md#44-lifting-the-overnight-silence-only-when-the-alerts-clear)).

**Before the destroy.** `pct destroy --purge` cleans pools and backup jobs, not scripts. A grep for the container's ID found it in the update script's container list, so destroying it first would have broken the next Saturday run. Three gated edits removed it, and the script passed `bash -n`.

**Final archive.** The first stop-mode archive failed. I wrote the command fresh and left out the local temporary folder, and tar in an unprivileged container cannot write its temp file to the NAS share. That lesson was already in my notes from October. The rerun with the local temporary folder took 14 seconds, and the archive reads protected with a note.

**Destroy.** The container left the tailnet first, then was destroyed with purge. Read back: gone from the pool and the backup coverage check, its archives still listed. llm01's three firewall rules for its address were deleted by rule spec, not number, and llm01's exporters still read up from the NAS.

**The host heartbeat.** The NAS's scheduled check of the Proxmox UI and its Healthchecks.io heartbeat still read every night as an outage. I retired both rather than teach them about planned downtime. They ran on the NAS, inside the alert path's own failure domain, so they added no independent signal, and the host exporter's down alert already covers a host outage while honouring the silence. The NAS task was disabled before the check was paused, because a ping resumes a paused check. Both go after a week if nothing is missed.

**What this corrects.** The decisions page said the dead-man's switch stays loud during planned downtime. It is now retired.

**Lessons.** Lift a maintenance silence when the alerts it covers have cleared, not when the host is back. Read `ALERTS` with `alertstate="firing"`. Read the receiver's history for what was actually sent. Before destroying a guest, grep every script for its ID. Build a one-off command from the job that already works.

## 43. A NAS that resolved through the ISP router for two months

**Context.** On 17 December I moved the home services onto private HTTPS names served by the NAS's reverse proxy ([networking](networking.md#private-names-for-home-services)), and pointed the Khoj probe at its new name. The next day the new status widget showed Khoj unreachable for 16 hours.

**Khoj was healthy.** Its containers had been up eight hours, the host and the NAS both got a 200 from its address, and a hand probe of that address passed. My first theory was a firewall rule lost while retiring the old monitoring container. Khoj's container has no firewall at all, so that was wrong, and the hand test of the old address had pointed the wrong way.

**The target.** Prometheus showed the probe's target as the new name, and the NAS could not reach it. `/etc/resolv.conf` on the NAS named the ISP router and the ISP's search domain. A request with the name pinned to the NAS's own address returned 200. My records had said the NAS used the gateway since the renumber in October. It never had. For at least two months every lookup the NAS made bypassed NextDNS: its filtering, its logs and its rewrites.

**What hid it.** Two monitoring containers carried `extra_hosts` entries for the Proxmox name. The night before, the landing page's Proxmox monitor had failed until I gave that container its own DNS server. Each workaround fixed one symptom of the same fault.

**Fix.** DSM's preferred DNS server set to the gateway, and `resolv.conf` read it back. The name answered 200 with no override. The probe still failed, because a container keeps the `resolv.conf` it started with. A restart picked up the gateway, and the probe read 1. Let's Encrypt, Cloudflare's API and Tailscale's package server all answered through the new resolver.

**Since then.** The other five containers were restarted on 22 December, and each now reads the gateway.

**Still open.** The workarounds come out after a few clean days. NextDNS's logs get read for anything the NAS's overnight jobs now trip over.

**Lessons.** Read the host's resolver, not the setting you recorded. A second per-container DNS workaround means the host is wrong. After changing a probe's target, read `probe_success` for the new target. Restart containers after a host DNS change and read the file inside them.

## 44. Lifting the overnight silence only when the alerts clear

**Context.** The host silences its own alerts at a clean shutdown and lifts the silence at boot. The soak in [case study 42](case-studies.md#42-retiring-the-old-monitoring-container) showed it lifting about 40 seconds after boot, while the apps were still starting, so four of eleven boots sent false alerts.

**The fix.** At boot the script now counts the host's firing alerts every 20 seconds and lifts the silence after three clear counts in a row, or at 10 minutes. A failed or malformed answer counts as unknown and resets the run, never as zero, so a NAS that is not answering cannot end the silence early. The unit's start timeout went to 15 minutes. systemd runs the stop action only after a start that succeeded, so a start killed at the old 90 seconds would also have cost the next shutdown its silence.

**Tests first.** Against a mock Alertmanager the old script lifted the silence at once with three alerts firing. The new one passed seven cases: clear, resolving, flapping, errors then clear, never clearing, always failing, and malformed answers.

**An interrupted live test.** The live test used a test alert that ended after three minutes. It was stopped one count in, and the rollback block that stood straight under it was then run. That left a live seven-day silence over every host and guest alert. Putting the new script back and running it finished the job: three clear counts, the silence expired, none left active. I had put the rollback next to the test, which invited running it as the next step.

**Proof on a real boot.** The script counted 6, 5, 2, 0, 0 and 0 firing, then lifted the silence 100 seconds after it started. No Telegram message came. The old script would have lifted it at the first count, with six firing.

**Lessons.** Lift a maintenance silence when the alerts it covers have cleared. Treat an unanswered query as unknown, never as zero. A unit that waits at boot needs a start timeout longer than its longest wait. Keep a rollback away from the test it belongs to, and after an interrupted test, read what it left behind.

## 45. Tearing down four GPU VMs

**Context.** In December I retired every VM that shared the RTX 5080: the daily desktop, two short-lived Windows test VMs and, later the same day, the video editing VM. I was not editing, and the editing software runs on my MacBook. The card stays in the host, with no use chosen yet.

**The archive was bigger than planned.** I had planned the desktop's final archive at about 45 GiB from a reading two weeks old. It was 139.6 GB. Its root disk held 136G, 69G of it game content that had landed there since. I read each disk on the day before archiving.

**What no backup covered.** The game library disk carried Proxmox's `backup=0`. Games can be downloaded again, but local game saves cannot. They lived in the compatibility layer's prefixes on that disk, 43 MB inside 566G. I copied them and the photos folder to the NAS and listed the copy back before going further.

**Order.** Archive with protection on, read the log's last line and the protected marker, destroy, test the archive with `zstd -t`, and only then free the older archives, about 389 GiB. The editing VM followed the same order: a protected 25.26 GB archive, tested, then the destroy.

**Steps written in November were stale.** The teardown steps for the Windows VMs covered the GPU lock script. The guest update script came in December and named all four VMIDs, and its next timer run was days away. A grep of the scripts and the backup jobs for each VMID found them. Both scripts were edited with line-anchored `sed`, tried first on copies of the pasted lines, empty arrays included, then checked with `bash -n` and a dry run that listed only the containers and llm01.

**The firewall rule.** The desktop's file share rule on the Untrusted zone went with it. From the editing VM, before the delete, the NAS's SMB port read open. After it, blocked, while an outside HTTPS port stayed open as the control. Without the first reading, blocked could have been true all along.

**Tailscale.** Two grants and the alias they used were removed in one save. The other grants keep their numbers, since my notes cite grants by number. A parsed comparison showed every other grant, the SSH rules, tag owners and auto-approvers unchanged. The NAS's sync device and file share account for the desktop went too, and so did the message relay server on the Mac mini, whose only client was the desktop.

**Result.** One of the two 4 TB pools fell from about 40% data to under 1%, and the 1 TB drive is empty. Each final archive stays protected at least until the end of January.

**Lessons.** At teardown, grep every script and job for the VMID, whatever the recorded steps say. Read a VM's disks on the day you archive it. Before destroying a VM, ask what lives on its unbacked disks that cannot be downloaded again. Hold the destroy until the archive is read back. Remove a tailnet alias and every grant that uses it in one save, and do not renumber the rest. Probe before and after deleting a firewall rule, with a control.

## 46. A phone ruled non-compliant by its DNS filter

**Symptom.** Outlook and Teams on my Android phone were refused with Entra error 530002: the device must comply. The Intune app listed one failing setting, sync with Defender for Endpoint. Defender's app said it could not connect to check the device's health.

**My first reading was wrong.** I called the DNS filter unlikely, because 530002 is a compliance verdict on a known device, and pointed at Defender's machine risk score in the compliance policy. That was the failing setting, but not the cause.

**The log.** NextDNS's log for the phone showed Microsoft telemetry names blocked by the HaGeZi Pro++ list. I allowlisted Defender's UK reporting endpoint. Within minutes Defender read healthy, the Intune app read Compliant, and Outlook and Teams signed in.

**Two more misreadings, both mine.** I read the allowlisted name's green bar in the log as an ordinary answer and said the filter was ruled out. In NextDNS green means allowed by the allowlist. I then put the recovery down to Defender waking up. The allowlist was the fix.

**Not proven.** The blocked entry for that name before the change was not captured, and no reversal test was run. The order of events is the evidence. The proof would be to remove the entry, force a Defender sync and watch the device go non-compliant.

**Still open.** Defender reports through more than one endpoint, and the Macs run it behind the same profile. I am reading the log for other blocked Defender names and allowlisting only names that belong to Defender, not a whole telemetry domain, since an entry covers every subdomain.

**Lessons.** A device's compliance can depend on its DNS filter, through a security agent that cannot report. When a compliance setting fails, find which service supplies it and check that service's reach. Read a filter log's colours from the vendor's legend.

## 47. A GPU that fell off the bus after one shutdown

**Context.** After the teardown in [case study 45](case-studies.md#45-tearing-down-four-gpu-vms) I wanted a simple work desktop, hard to game on. I first recommended Debian 13 with no GPU. A web console suits an hour, not a working day, so the RTX 5080 went back in. Debian 13 packages NVIDIA's 550 driver, which users report does not support the RTX 50 series, so the choice moved to Kubuntu 26.04.

**My order was wrong.** I had the card attached while the guest had only the built-in `nouveau` driver. The first reset was clean. From the next shutdown the reset failed: the kernel waited 65 seconds for the card after its function-level reset, then gave up. The next start was refused with the device not responding and a note that a host reboot might be needed. The other GPU, on llm01, reset normally throughout.

**Recovery.** The card came out of the VM's config. The NVIDIA 595 open driver installed in the guest with no card present, since the package does not need the hardware. Then a full host power-off. `setpci` read the vendor ID back as `10de`, an NVIDIA card answering, where a lost card reads `ffff`. With the card attached again, `nvidia-smi` named it, and after a shutdown it still read `10de`. A second shutdown, the first with the card as the main display, also left it answering.

**Not proven.** `nouveau` as the cause fits the timing, nothing more.

**Making it hard to game on.** A 64 GB disk, no game controller passed through, no admin rights for the daily account, no snap store, and one gateway policy that blocks Discord, Steam, Roblox and Instagram. The GPU runs any game that gets past all that. It is a speed bump, not a wall.

**Lessons.** Put the NVIDIA driver into a Linux guest before attaching the card. When a GPU does not come back from a reset, stop and power-cycle, then test a shutdown, not only a start. Check the distribution's packaged GPU driver before choosing the distribution.

## 48. A DMARC move that waited for reports that could not come

**Context.** The tenant domain's DMARC policy sat at `p=none`. My notes said to move it to quarantine after a few weeks of aggregate reports showed every legitimate sender passing, and that reports arrived daily.

**What I found.** Reading the mailbox through the Microsoft 365 connector: one aggregate report, from October, and the last message sent from the domain on 11 October. Reports come only when mail is sent. Nothing had sent from the domain in eleven weeks, so the wait could never end. Deleted reports cannot be ruled out, and the connector would not return the zipped report itself, so its contents went unread.

**Why moving was safe.** Exchange Online is the only recorded sender, and it passed SPF, DKIM and DMARC in October. The host's mail left the domain in [case study 39](case-studies.md#39-host-mail-that-bounced-for-two-months).

**Change and proof.** The record now reads `p=quarantine`. A message from the tenant to a personal address arrived with SPF and DKIM passing and `dmarc=pass (p=quarantine dis=none)` in the receiver's headers. Rollback is `p=none`.

**Lesson.** Name the event that ends a wait, and check that it can happen.

## 49. Blocking sign-ins from unknown platforms

**Gap.** My compliant-device policy names Android, Windows, macOS and Linux, and the app protection policy covers iOS. A sign-in whose platform Entra cannot identify met neither, and reached Office 365 with MFA alone.

**Policy.** A new policy, CA006, that includes any platform, excludes the five named ones and blocks, with the break-glass accounts excluded. It follows Microsoft Learn's pattern for blocking unknown or unsupported platforms.

**The first test rig did not work.** Edge's developer tools user agent left Entra reading macOS, and the sign-in failed on the device requirement, not the new policy. The error page's Device platform line showed it. Firefox with its user agent overridden to a Chrome OS string worked. I checked `navigator.userAgent` first, and removed the setting afterwards.

**Proof.** In report-only: MFA passed, the five older policies read Not applied, the new one read Failure. Then On: the same test was refused with 53003, platform blank, and the new policy was the only one reading Failure. Edge on the Mac still opened Outlook.

**Connector.** The Claude connector's sign-ins carried macOS and showed Not applied in report-only. Its cached token hid the new policy until I disconnected and reconnected, which forced a fresh sign-in. A refresh judged from the vendor's servers has not been seen yet.

**Limit.** Platform comes from the user agent, which a client can forge. A forged named platform lands on the older policies, which require a compliant device.

**Lessons.** Prove the disguise before trusting a negative test. A connector's cached token hides a new policy until a fresh sign-in.

## 50. An undo that emptied the alert rules

**Context.** I added two alerts on the NAS: one for the tenant domain's MX record, asked of two public resolvers and firing only when both are wrong, and one for the status feed's health endpoint. A drill pointed the MX check at a wrong host and stopped the feed container, with a timer to put both back. Telegram showed both alerts, and the drill undid itself.

**The fault, mine.** I had printed an undo command above the script it belonged to. It was run as the next step. Its backup did not exist yet, and `cat backup > live` truncates the live file before `cat` fails, so it emptied the rules file and Prometheus reloaded with no rules.

**What it looked like.** Telegram sent Resolved for both drill alerts. With no rules, every alert resolves, fault or not. Only the watchdog's silence would have shown it.

**Recovery.** I had recorded the rules file's hash. The earlier backup plus the block still in the install script rebuilt it to that exact hash, and 39 rules were live again.

**Then the storage alerts.** A host collector now writes thin-pool data and metadata use and each guest's newest backup time every 15 minutes. The three pool rules that had never fired ([case study 42](case-studies.md#42-retiring-the-old-monitoring-container)) now read real metrics, and three new rules cover backup age per guest and a stale collector. All were unit-tested before install. 42 rules in all.

**Lessons.** An undo must check its backup before it opens the live file, and never sits beside the commands to run. After a Resolved, read the probe. Record a file's hash before changing it, so it can be rebuilt. Drill an alert by breaking what the probe expects, with a timer that puts it back.

## 51. Seven drive alerts that could never fire

**Context.** I was bringing the dashboard up to the day's monitoring changes. Before using a metric on a panel I check that it exists, and this time I ran the same check over every live alert rule: take each rule's expression, pull out the metric names, and compare them with the metric names Prometheus actually holds.

**Found.** Seven of 42 rules read `smartctl_*` metrics that nothing exports: all five drive health rules and two of the four temperature rules. They had never fired and never could. In the readings held, no drive had a media error or a critical warning, so nothing was missed.

**Why it lasted.** On 7 December three thin-pool rules turned out dead for the same reason ([case study 50](case-studies.md#50-an-undo-that-emptied-the-alert-rules)). I fixed those three and did not run the check over the rest of the file. The other seven stayed dead for sixteen more days.

**Fix.** The rules now read the metrics the host's collectors do export: the NVMe health and wear values, and the drives' own temperature sensor read at every scrape. A temperature from a file the collector rewrites now and then would have repeated one hot reading until `for: 5m` passed by itself. The old rules failed the new test for all seven and the new ones passed all 13 cases. Against live data each found three drives and had not been true at any point in 14 days. After the write, 7 rules had changed, 35 were untouched, and none read a missing metric.

**One more catch.** The installer compared the loaded expressions with the text it wrote and never found a match, because Prometheus prints label matchers in alphabetical order. On the stand-in it put the old rules back, as designed, and the comparison was fixed before the real install.

**Then.** Five of the seven read files that a collector rewrites. If a collector stops, the rules keep reading the last healthy values. A new rule fires when either file is more than an hour old.

**Not proven.** No drive alert has been fired through to Telegram. These rules are proved in unit tests only.

**Lessons.** Run a new check over everything it applies to, on the day you learn it. `for:` measures time only on a live reading. Prometheus prints label matchers in its own order.

## 52. Dashboard tiles that showed numbers with no reading

**Context.** The host powers off overnight. During a reboot I took screenshots of the Grafana overview while the host was off.

**What they showed.** Tiles with no data kept a coloured ground: drive health read green, UPS charge and Guests red. The firing alerts tile counted Prometheus's alerts, silenced ones included, so it read 3 in red under the overnight silence.

**Found while building the fix.** Five tiles showed a number with nothing behind it. Host CPU read 73%, the last sample before the shutdown. Guests running read 0 in green and GPU present 0 in red, because `or vector(0)` turns no reading into a reading of 0. Storage used and backup coverage gaps kept their last value from a range query over 6 hours.

**Fix.** Every stat and bar tile has a mapping for no data, with its own text and grey. Tiles that state the present use instant queries. Counts come from expressions that are empty when the source is gone and 0 only when it answers. Firing alerts counts Alertmanager's unsilenced alerts.

**The first version was wrong, and the test showed it.** It counted only alerts Alertmanager had marked active. Alertmanager sorts an alert into active or silenced only when it next handles that alert's group, so two alerts sat unsorted for over 4 minutes while the tile read 0 in green with a real alert firing. The tile now shows the unsorted count beside it.

**Tested.** Prometheus and Alertmanager at the live versions, with the live rules and captured readings, through the host off under a silence, the gateway down as well, Alertmanager stopped, and the host back with no GPU and every guest stopped. The tiles were drawn with Grafana's own panel code at the version in use, and the old dashboard reproduced the screenshots before the fix was tried. The installer refused weakened or broken versions of the file and put back damaged ones.

**Proof.** Installed with the host off: the old count read 5, the new one 0, with five alerts silenced and 17 host tiles grey. With the host up, every tile showed a value and none was grey.

**Lessons.** A tile with no data takes its lowest threshold's colour unless told otherwise. `or vector(0)` invents a reading. A range query with last not null shows an old reading as current. Grafana's tiles can be tested without a Grafana server.

## 53. A restore test that failed on a good backup

**Context.** The NAS hosts small web apps of my own: personal records and a media archive. Claude wrote the app code, the nightly backup script and the restore test. One script copies each app's database every night into a share inside the offsite backup's scope. Backups I have never restored prove nothing, so the test restores each copy into a fresh app and asks the app for its records.

**The failure.** Four apps passed. The media archive failed: the app on the copy showed one more item than the copy held.

**Cause.** The backup was good. The live app saved a new item after the copy was made. The test app shared the live app's media folder and took the new item in when it started. The check that failed compared the restored app with the copy it was started on, so any item saved between the copy and the test failed it. The comparison with the live app had passed.

**Fix.** Compare up to the copy's newest record, and count anything later on its own. The fix was reproduced first, with items arriving during the test: the old check failed the same way, the corrected one passed.

**A looser check needs its own failing cases.** The corrected test was then run on four copies made bad on purpose: an old item missing, the ten newest missing, one item's text changed and one followed source missing. It failed on all four. The ten newest missing would have passed without a second rule: the copy must reach the newest record the live app held before the copy was made.

**Proof.** A second run passed every line for all five apps, with every stored file named and none missing. The archive's restore steps were also rehearsed over a database damaged until the app would not start.

**Lessons.** A test on a copy beside a live app must allow for the time between them. A looser check needs cases that should fail. A backup is proved by an app that serves it, not by a file that opens.

## 54. One sign-in for seven apps, through Entra ID

**Context.** Seven small web apps on the NAS each had a password of their own. Every new app would have added another. I wanted one sign-in through my Microsoft tenant. Claude wrote the code, and I made the app registration, the consent and the assignment.

**Design.**

- A small sign-in app sends the browser to Entra ID and takes back an ID token. It uses OpenID Connect with no client secret, because it only needs to know who signed in.
- It checks the token's signature, issuer, tenant, audience, nonce and times, then accepts one object ID and nobody else.
- The app I was opening gets a signed ticket that works for that app only, once, within a minute. It then sets a cookie of its own.
- One cookie for the whole domain was the first plan. It would also have been sent to services on other machines under the same domain, so I dropped it.
- A backup password on the sign-in app covers a day when Microsoft or the internet is down. It gives one day, not thirty, and ten wrong tries block an address.

**Tested before the install.** All seven apps ran in a rig with a stand-in for Entra ID. Ten kinds of bad answer were refused. A real browser then found what the scripted test had not. The Sign out button was refused, because a page that sends no referrer sends `Origin: null` on its own forms.

**The first install stopped at its first line.** On the NAS, `sudo` drops the folder that holds Docker from the search path. The rehearsal had kept it. Nothing had changed. The rehearsal now uses the same bare environment, and the first script fails there too.

**Proof.** I signed in through Microsoft. For each app, a good ticket opened it. A forged ticket, another app's, one from another window, a used one and an ended session did not.

**Then the old passwords went.** The next day one command switched all seven off, with another command to bring them back. A script of my own that checks the apps still used two of them. That was found right after the lock and before the script's next run.

**Not proved.** Entra itself refusing an account that is not assigned. I have not read which Conditional Access policies applied to the sign-in either.

**Lessons.** To learn who someone is, an ID token is enough. A stand-in must refuse what the real system refuses. Before closing a way in, search your own scripts for it.

## 55. A client secret pasted into the wrong box

**Context.** Grafana and Open WebUI can use Entra ID directly. Each exchanges a code for tokens on its server, so each needs a client secret. I made one app registration per service, so either can be switched off alone. A script asked for each client ID and secret, tried them against Microsoft, installed them and tested the result.

**A first stop.** The script did not find its own files. On the NAS, `sudo` changes the home folder to root's, and the rehearsal's stand-in had kept mine. This was the same kind of fault as the search path the day before ([case study 54](#54-one-sign-in-for-seven-apps-through-entra-id)).

**The exposure.** On the next run I pasted Open WebUI's secret into the box for its client ID. That box showed what was typed. So the secret was on the screen, in the script's results file in my synced notes, and in the chat with Claude.

**Response.** Claude found it while reading the results file. The line was removed, and no other text file in the notes held it. I made a new secret, the script tested and installed it, and I deleted the old one in Entra. The new secret was live 12 minutes after the first.

**What limited it.** The registration has no permission beyond the sign-in, and one user is assigned to it.

**Change.** Both boxes are hidden now. The client ID is shown only after Microsoft has accepted the pair. Results are searched for secrets before they are kept.

**Not evidenced when this was written.** My own sign-in at both services in a browser. The script proved that Microsoft accepts each pair, and that each service sends the browser to the right tenant with its own client ID and return address. I signed in at both that evening.

**Lessons.** Hide every box that stands beside a secret. A secret that was seen is replaced, not explained. New one first, test it, then delete the old one.

## 56. A second button press that reset a Windows VM

**Context.** I used a phone app to wake the Proxmox host and start its guests. It signed in with a password. A small page on the NAS took its place, with an API token.

**The token.** Claude first advised against a button that shuts the host down, saying it needed wider rights. That was wrong. Proxmox has one right for exactly that. The token holds three: see guests, start and stop guests, and shut the host down. The installer asks Proxmox what the token may do and compares the answer with those three. In rehearsal the token was given one right too many, and the installer put everything back.

**Waking the host.** A container on Docker's own network cannot send a wake packet to the LAN, because the broadcast is not passed on. The page shares the NAS's network instead and listens on loopback only. A capture on the NAS showed the packet leaving with the host's address in it.

**The fault.** The Autopilot lab VM did not shut down from the page. It has no guest agent, by design, so Proxmox can only press its virtual power button. Claude took a sleeping display for the cause and wrote a fix that pressed the button a second time. I installed it.

**What happened.** Within seconds of the second press Windows was reset hard. Its System log held events 41 and 6008, and no shutdown event. The fix was undone about ten minutes after it went in.

**The next explanation was wrong too.** Fast Startup was the second theory. The log ruled it out: Windows had never begun a shutdown. Two earlier single presses had left no trace at all.

**State.** Shutting the host down from the page and waking it the next morning both worked. Since then it has started a guest on three days, in 6 to 8 seconds. The lab VM is still open, and I shut it down from inside Windows. If that VM stays, the guest agent goes in, installed in Windows first and enabled in Proxmox after that.

**The page was suspected once more.** The next afternoon the host went off by itself. The page's log held nothing for that minute. The host's journal read `Power key pressed short.` Most likely I had knocked the case. A short press does nothing now.

**Lessons.** Do not ship a fix on a cause that is not proved. Read the guest's own log before the fix. Never turn an ignored request into force. Prove a token's rights as an exact set.

## 57. A live feed that was connected and empty

**Context.** My commute app ran on the Mac mini. In December it was rebuilt on the NAS as a door-to-door public transport planner, with an open-source routing engine in a second container. Claude wrote the code, I ran the installs. Its first two days brought three faults.

**The feed.** Every check said the live train feed was connected, and my notes said live delays reached the planner. A count at the planner showed no train in it at all. The app could match a live message to a trip only through a daily file from the supplier, and that file had stopped coming on 24 December. The timetable build now leaves its own index of trains by number and day. The planner held 1,608 live trains after the fix, and the installer tests that number.

**The memory.** The app had grown to 8.1 GB and the NAS's swap was full. A first route to a new place took 15 seconds. The routing engine was fine. Its data had been pushed out to the hard drives by the other container. The likely cause was a cache with no limit: every bus on the map loaded its line's timetable and kept it. The cache has a limit in bytes now, and both containers have memory limits. The next morning, after eleven hours, the app held 1.8 GB with no swap. First routes took between 0.2 and 2.9 seconds right after the fix.

**The map.** That evening stops and stations took a minute to appear. I suspected the smaller memory. It was a queue. The service for ship positions takes one question every 3.5 seconds, and every move of the map put another request in line. Each one held one of the app's 40 workers, so once all 40 waited, everything else waited as well. In a test rig 80 quick moves held everything up for 120 seconds. Now only the newest view waits and older ones are told to come back. The same test gives 0.02 seconds. On the NAS the slowest answer during forty quick moves was 239 ms. The old version was not timed there.

**Lessons.** A feed that answers is not a feed that carries anything, so count where the data is used. Give every cache a limit on the day it is written. Look at who waits, not only at what is slow.

## 58. Fifteen installers replaced by one script

**Context.** Each change to the NAS apps came with its own installer and undo. By 28 December five of them had to be undone in one fixed order. Six carried older versions of an app and would have put them back if run again.

**Change.** One script now carries every app, the landing page and the alert rules. It knows the version before and after of every file and stops if a live file is neither. For each app it keeps the running version, starts the new one, signs in, tests it and counts its records. An app that fails is put back by itself and the others go on. It replaced fifteen scripts and ran eleven times on its first day. After each run the live files were read back and compared with what was built.

**A good version put back by a bad test.** On one run 17 of 18 parts passed. The media archive had been put back because a count read 1 before and 0 after. The test had counted what the app was busy with at that second. That list is out of the count now, and the corrected script passed 18 of 18 eight minutes later.

**A file that did not change.** The evening before, an update had failed twice on one app. The first message said the app had not started, although its own log said it had. Claude guessed at a slow start and gave it more time. The second run named the file. Docker on the NAS had taken a script for unchanged, because one digit had changed and its size and date had not. Every file that goes into an image now carries the time of the build.

**What the rehearsal hid.** Every release first runs on a stand-in for the NAS, failures and undo included. The stand-in was too kind three times. Its `sudo` kept the search path, then the home folder, and its Docker noticed the changed file. It now behaves as the NAS does in all three.

**Still open.** The restore test, which covers eight of the apps, ran on 29 December. Every copy could be used but one, where the test's container lacked a setting that the real one has. The test is corrected and has not been run again on the NAS.

**Lessons.** Many small installers are a debt. An older script that still works is the dangerous one. Count what is kept, not what is going on. A check that says no must say what it saw.

## 59. A local model that built the spec's mistake

**Context.** work02 runs Strata, a local AI app that splits a model between the RTX 5080 and RAM. I wanted to know whether a local model could write code while Claude wrote the spec, the hidden tests and the review.

**Choosing the model.** Published scores pointed at Qwen3.8-Flash-Next. On one task of my own with 24 hidden tests, Mistral 5 Nano passed 24, Qwen4-35B-A3B 23 and Qwen3.8-Flash-Next 10.

**Trial 1, a change to a running app.** Ten new tests. The live code passed 2, and Mistral's version 10 at the first try. It went live that evening with the app's next update.

**Trial 2, a new page.** It reads my notes and sorts the open items by date. It passed 21 of 21 hidden tests at the first try. On the real file, nine of the ten items under Due now were not due. The spec had counted every mention of the day's date. The tests came from the same spec, so they could not see it.

**Trial 3, the correction.** 23 of 23 at the first try. The page was then compared with Claude's own version of it over 400 different days on the real file, and the two agreed on every one.

**Verdict.** The split works, and for a page this small it saved nothing. The spec ran to about 6,600 characters and Claude's own page to about 5,000. It is worth using where the code is much longer than its description. Installers, sign-in and anything on live data stay with Claude, and every answer gets the tests and a review.

**Limits.** One task chose the model, and three small trials tested the split. That is a start, not a benchmark.

**Lessons.** Test models on your own task. Tests written from a spec cannot see the spec's mistake, so run each build on real data before trusting it.

## 60. A SAML sign-in that failed on a missing signature

**Context.** Since July I had an enterprise app in Entra ID meant to sign me in to the NAS's admin page with SAML. It is for practice. The NAS keeps its own password and TOTP sign-in, and nothing depends on this one. It had never worked.

**The message.** On 30 December the NAS said the URL was different from the SSO settings. Claude took that for the cause and sent me to compare the same address in three places. All three were right already.

**What settled it.** The NAS's own log, read afterwards with a read-only script: `Verify SAML response failed. Reason: getSignature is null`. It was there twice, once for each of the last two tries. Entra signs the assertion inside the response unless told otherwise. The NAS was set to look for a signature on the response itself.

**Change.** In Entra, the signing option went to Sign SAML response. The next sign-in worked.

**What the message was tied to.** The sign-in page is readable script. By its code the message comes from a check of the host name when the button is pressed, and has nothing to do with signatures. Why it showed after those two tries is not explained.

**Then the way in was narrowed.** Assignment is required, with one user. A sign-in in a private window worked after that. The NAS asks for no second factor of its own on this route, so I added a Conditional Access policy, CA007. It asks for MFA at every sign-in to this one app.

**Not proved.** That CA007 asks again on a second sign-in, and that Entra refuses an account that is not assigned. CA007 went straight to On, with no report-only stage. I have not read the sign-in log.

**Lessons.** Read the program's log before believing its message. A SAML answer can be signed in two places, so compare the signing option on both sides as closely as the addresses.

## 61. A new engine behind the old port

**Context.** Several of my apps, a chat front end and a probe all asked llm01 for answers on Ollama's port. I wanted to try Strata there, which splits a model between the graphics card and RAM. That lets a 16 GB card run a 40 GB model. Strata does not speak Ollama's language, and by its own documents it has had no outside security audit.

**The test came first.** Claude wrote 30 questions from the prompts the apps really send, with made-up material, and fixed the marks before either model saw them. Each question was asked twice.

| Model | Score | App answers, middle and slowest |
|---|---|---|
| `gpt-oss:20b` in Ollama | 129 of 140 | 0.7 s and 3.0 s |
| Mistral 5 Nano in Strata | 140 of 140 | 2.7 s and 6.8 s |

The new model is slower, and well inside the tightest limit any app sets, 40 seconds. The question that separated them asked for a serial number that the notes did not hold. `gpt-oss:20b` made one up both times.

**One small program in place of many changes.** The first plan was to change each app, give Strata a key and open its port. Instead a small translator listens on Ollama's port while Strata runs. No app and no firewall rule changed. It passes on four addresses and refuses the rest, so Strata's settings and tools never meet the LAN. Strata itself listens on loopback only.

**The way back is automatic.** The two services exclude each other. If Strata does not start, or gives no answer for two minutes, Ollama takes over on the same port. A new alert says so after half an hour, since the port answers either way.

**Proof.** The translator's log showed good answers to each caller by address. A good answer in an app would have proved nothing, because some of them fall back to a hosted model by themselves. The first boot was the next morning. Strata took 73 seconds to load and no alert went out.

**Not proved.** The fallback on llm01 itself. Switching, a crash and a failed start were tried on a real systemd with stand-ins for both engines.

**The trial's own silence fired an alert.** Claude had set one for three hours. The rule that catches a forgotten silence fires after 30 minutes, and it did.

**Lessons.** Answer on the old address before changing every caller. Set the bar before the second model runs. Ask a model for something that is not there. A fallback that hides the fault needs another proof.

## 62. An approval that belonged to the runtime

**Context.** The personal agent in [case study 34](#34-an-agents-deny-list-that-did-not-cover-its-runtime) reads mail and cannot send any. In December it also got one tool that moves a message into a review folder. Each call asked me on my phone first. Deny, allow once and a refused move to the bin were all proved.

**The change.** On 30 December the agent moved from a ChatGPT subscription to Claude by API key. That changed the runtime under it as well.

**What the rehearsal showed.** Claude rehearsed the switch on the installed version, with stand-ins for the model, the mail server and my phone. The filing tool moved a message at once and asked nobody. The approval was a setting that only the old runtime reads. Nothing in the agent's configuration looked different.

**Response.** The tool went on the deny list as part of the switch. Afterwards the list of callable tools came from the gateway itself, not from the model's own account of it. It held six, all of them reading or status tools.

**What comes next.** Claude has written a plugin that asks before each move and names the subject. A second lock in the mail server refuses any move that does not carry the plugin's permit, because a plugin that fails to load protects nothing. Both have run against stand-ins only. Neither is installed, and the tool stays closed until deny, no answer and allow once are proved on the real agent.

**Lessons.** An approval can belong to the runtime and not to the tool. After a change of runtime, call every gated tool again and see it stopped. Ask the program what a model may call, not the model. Ask what happens when the guard itself is missing.

## 63. A forced sync that emptied the index

**Symptom.** Khoj, the search over my notes, gave the NAS an address it had not had since October. It named its source, and the source was an old copy. The index had last taken in my notes on 22 December, and the file that describes the NAS today was not in it.

**The wrong repair.** Claude advised a forced sync from the Obsidian plugin, and I ran it. A count of the project's state and history files in the index read 14 before and 2 after.

**Cause, read too late.** In the plugin's code a forced sync first deletes the owner's notes on the server, then uploads them in batches, and stops at the first batch that fails. The server took 112 seconds to store the first batch, and no second one came. The NAS's proxy most likely gave up after 60 seconds. The delete had worked and the upload had not. The notes themselves were safe in the vault. Why the index had stopped on 22 December is not known.

**Decision.** No repair. A small app on the NAS already read the vault for my search page. Claude extended it to write, search by meaning and answer questions through llm01, and it took Khoj's place the same evening.

**The gate.** Ten questions with known answers, two of them about things that are not in the notes. Ten of ten were right, none made up, in 7 to 11 seconds each.

**What it may write.** The project files that document this estate are mounted read-only inside the app. A write from inside the container was refused by the file system. A rule in the app's code alone would have been a promise. A save over a note that another device has changed is refused as well.

**Retirement.** Khoj came out of the monitoring and the app menu first. Then its container and the old task manager's were archived, both archives were read to their end, and only then were the containers destroyed.

**Lessons.** Read what a force button deletes before pressing it. Take the same count before and after a repair. An answer from notes is as old as the index.

## 64. A certificate check that blinded the monitoring

**Context.** The Proxmox exporter had read the host's API without checking its certificate since the first build. A release on 31 December switched the check on.

**The fault, Claude's.** Two files had to change together. The exporter now checked the certificate. Prometheus went on asking for the host by its address, which the certificate does not name. So the exporter got nothing from Proxmox for 56 minutes.

**What it hid.** The alert for llm01 being down and both alerts for backup space read those metrics. A rule such as `pve_up == 0` says nothing when there is no reading at all. Nothing was wrong with the guests or the backups in that hour, but no alert would have said so.

**Why the release passed.** Its own test asked by name, and the name worked. The rehearsal had missed it too, because the stand-in for the exporter answered to any name.

**How it was found.** Claude read `Guests 0/2` on the page of checks, in the output I had pasted after a release.

**Fix.** Prometheus asks by name and keeps the old label, so the history stays in one series. The stand-in was made to refuse as the real exporter does and shown to fail on the faulty release before the new one was tried on it. A new alert fires when the host is up and Proxmox gives no reading. The release script now lists every target Prometheus can read before it starts, and fails if one is missing at the end.

**Lessons.** Test what the consumer asks, not a question of your own. Compare what could be read before a change with what can be read after it. An alert on a metric is blind when the metric goes. Two settings that only work together are one change, forward and back.

## 65. A kernel log that netconsole could not carry

**Gap.** When the host hangs, its last kernel messages die with it. netconsole used to send them off the box. It died with the old network card, and moving it to the working one had been on my list since October.

**Why the plan was wrong.** Claude read the kernel's source before building. netconsole cannot use a card that belongs to a bridge, and the working card does. Attached to the bridge itself, it would have kept the containers' interfaces out.

**What runs instead.** A small program on the host reads the kernel's message buffer and sends each warning or worse to a container on the NAS as one UDP packet. It is locked in memory, so it needs no disk once it runs. If the kernel panics, the board's firmware storage keeps the last messages, and the program sends them after the next start. The NAS accepts packets from the host alone.

**The first install failed.** The container could not have the usual port for kernel logs. The error said only `OSError`. The NAS's own syslog service held the port. The second version took another one and prints the reason when a port is refused.

**Proof and limit.** A real kernel line reached the NAS. A crash has not been seen through, and I will not stage one, because it would cut the power to every guest. A hang that stops the program too sends nothing more. An alert fires if the host has started and its kernel log stays silent.

**Lessons.** Read the source before planning around a feature. Print the reason for a failed bind, and ask who holds the port.

## 66. Reminders that came back after every release

**Symptom.** On 31 December one due date reached my phone four times in an hour: resolved, firing, resolved, firing. That was one pair for each release I had run.

**Cause.** The reminders are Prometheus alerts on a metric that my task app serves. A release restarts the app or Prometheus. The reading is gone for a minute, the alert ends, and with `for: 5m` it comes back as a new one. For an alert about a fault that is harmless. A reminder stands for days, so every restart repeats it.

**Fix.** `keep_firing_for: 10m` carries the alert over the gap, and `for: 1m` lets it return before Alertmanager gives it up. A unit test showed the gap ending the old rule and not the new one. promtool cannot restart Prometheus, so the rest was tried on a real one with a stand-in for the app: the app away, Prometheus restarted, and both. The old rule fired again each time and the new one never did. The price is that a finished reminder stands for ten minutes more.

**Not yet seen.** A later release that restarts the app or Prometheus and sends no second message.

**A number that counted something else.** The same day closed a search that had run since the 30th. My page of checks said that one message to Telegram had failed. It had added up every kind of notification. In 14 days no message to Telegram had failed, and two pings to the external watchdog had. The two have rows of their own now.

**Lessons.** An alert that lasts for days must outlive a restart. Try on the real program what a unit test cannot hold. Name what a number counts.
