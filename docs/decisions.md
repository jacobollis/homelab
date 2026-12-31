# Decisions

Short records of design decisions: what was chosen, what it rules out, and why.

## Monitoring lives on a different drive from the host OS

The monitoring container sits on a separate NVMe pool. The host had two controller hangs on one drive. Monitoring that shares a failure domain with what it monitors goes quiet at the moment it matters.

## Backup scope is pool membership, not a list of IDs

A list of VMIDs goes stale the day a guest is added. Pool membership makes one act, adding the container to the pool, bring it into scope. An automated check alerts if a running container is outside the pool, so the rule is enforced rather than documented.

## Backups catch up after downtime instead of assuming the host is up

The host powers off overnight. Every backup job carries `repeat-missed 1`, so a missed run fires once after the next boot. A boot-triggered script was planned first and proved unnecessary.

## The dead-man's switch stays loud during planned downtime

Until December the NAS dead-man's switch could not tell overnight power-off from an outage, and I did not mute it. Muting would have swapped a false positive for a real blind spot. Superseded by its retirement, below.

## The work desktop is untrusted on the tailnet

work01 was where I browsed and installed desktop software. It carried `tag:untrusted`, which gets internet only plus two grants scoped to named hosts. Leaving it untagged would have put it in `autogroup:member` and given it full reach into infrastructure. work01 was destroyed in December 2026. A new desktop VM gets the same tag.

## No infrastructure-to-infrastructure grant

Nothing on `tag:infra` can reach anything else on `tag:infra` over the tailnet. Administration flows from my own devices to infrastructure, never sideways.

## Gaming moved off this host

Three gaming VMs were retired. The host's job is work, local AI, editing and labs. Removing gaming also removed Discord and game launchers from the estate and simplified GPU sharing to two VMs at the time.

## A game library on the desktop, on a disk with no backup

In October I put a game library back on the work desktop, which partly reverses the decision above. The gaming VMs stay retired and Discord stays blocked. The library sits on its own virtual disk with Proxmox's `backup=0`, because games can be downloaded again from the store and would otherwise make the desktop's backup more than ten times larger. [Case study 19](case-studies.md#19-a-desktop-backup-that-grew-from-24-to-447-gib). It ended with the desktop in December, after the local game saves on that disk were copied off. [Case study 45](case-studies.md#45-tearing-down-four-gpu-vms).

## Infrastructure as code dropped

I ran Terraform against the Proxmox API in a dedicated container and retired it in October 2026. The estate is one node with a small number of hand-built guests, and my target is endpoint management, not DevOps. The container and its state were archived. In November I decided not to publish the Terraform files either. They would evidence DevOps work, outside my lane, so I make no claim about them here.

## Automation stack retired

n8n, a regression watcher, a container-image update watcher and an Uptime Kuma instance were retired together. Before removing n8n I checked what called into it, not only what ran on it. One active workflow was receiving webhook calls from an undocumented Uptime Kuma instance.

## Lab endpoints are disposable, tenant objects are the evidence

The Autopilot lab VM has no scheduled backup. Its value lives in the Intune and Entra objects and the captured evidence. Rollback uses per-lab snapshots. Teardown order matters: delete the Intune record, deregister from Autopilot, then remove the Entra object, then destroy the VM. Deleting the VM alone leaves a registration keyed to a serial that no longer exists.

## One Mac stayed unenrolled

The old MacBook was deliberately unmanaged. It was the negative case for the require-compliant-device policy. With every device compliant, there is no way to show the policy blocking anything. That evidence is captured. Its replacement is enrolled, and the work desktop, an unmanaged Linux machine inside the policy's platform scope, now shows the block on demand.

## The iPhone gets app protection, not enrolment

It is a personal phone. App protection on Outlook, Teams and Edge plus a Conditional Access requirement keeps work data inside managed apps without putting the device under management. It also gives the tenant a real BYOD scenario next to the managed Windows, macOS, Android and Linux devices.

## CA001 targets Office 365, not all resources

Requiring a compliant device for all resources includes the Entra and Intune admin portals. A mistake in the policy could lock me out of the tools needed to undo it.

**Corrected in October.** Targeting Office 365 does not keep the admin portals out of scope. They request tokens for Office 365 services, and an admin sign-in with no device identity was refused in Entra as well. I kept the Office 365 target, since it still keeps the policy off most non-Office resources, but the protection against locking myself out is the two break-glass accounts that every policy excludes, not the policy's scope.

## The NAS service mailbox is excluded from Conditional Access

The NAS authenticates from a device that will never be compliant. Without the exclusion, NAS alerting fails silently. The mailbox has interactive sign-in blocked.

## The BitLocker cipher mismatch is left in place on the lab device

Moving the lab VM to XTS-AES 256 needs a full decrypt and re-encrypt. The finding is the mismatch and Intune's silence about it. The real fix is policy ordering during ESP, which matters on the next device, not this one.

## No false licence attestation

Remediations needs Windows Enterprise per user. The portal lets any tenant tick a box attesting to that licence. I bought the licence instead. The same rule applies to Secure Score: I do not mark an action as resolved by a third party or alternate mitigation unless one really covers it.

## SAML SSO for the NAS is a learning exercise

The NAS already has a password and TOTP. Entra SAML sign-in to it is for hands-on federation practice. It works since 30 December, and nothing depends on it. The local sign-in stays. DSM asks for no second factor on this route, so a policy of its own has Entra ask for MFA each time ([case study 60](case-studies.md#60-a-saml-sign-in-that-failed-on-a-missing-signature)). The apps on the NAS sign in through Entra by OpenID Connect instead, which does not touch DSM ([case study 54](case-studies.md#54-one-sign-in-for-seven-apps-through-entra-id)).

## Single-variable changes on hardware faults

When the GPU riser fault pointed at link speed, a second suspect sat in the same BIOS screen. I changed one setting and left the other until the first result is in. A clean result with two possible causes teaches nothing.

## Double NAT behind the shared ISP router

The ISP router belongs to the household and other people use it, so modem mode is not mine to choose. The gateway sits behind it and everything I own is behind my own firewall. Double NAT costs inbound port forwarding, which I do not use, and IPv6 prefix delegation. Tailscale still connects directly through it.

## A distinctive private range for the LAN

The new LAN is a private /24 away from the default ranges consumer routers use. A Tailscale subnet route for a common range clashes with the local network on almost any network I connect from. A distinctive range avoids that, and later VLANs follow the same numbering.

## Re-adopt the switch and access point, do not migrate the controller

The estate has one switch and one access point, and Ubiquiti's guidance on moving a self-hosted site to a gateway console is thin. Factory reset and fresh adoption took minutes and left nothing half-migrated. The old controller container was stopped, not deleted, as the rollback, and set not to start at boot in the same step.

## Old addresses kept as second addresses until every check passes

The host and llm01 carried both the old and new address during the renumber. Any session over the old address survived each change, and every machine stayed reachable until the cleanup stage. Removing the old address was the last step, after nine verify gates.

## Content filtering stays in NextDNS, not on the gateway

Two filters in series make every blocked-site problem twice as hard to diagnose. The gateway forwards DNS to NextDNS over DoH, so LAN-only devices get the same filtering as the tailnet without a second filter.

## No port forwards and no standing VPN server

Tailscale is the only remote access path. A UniFi VPN server appears only in a time-boxed lab that ends with every server turned off. The brokered VPN found enabled on the gateway is to be turned off on the same principle.

## The lab VLAN cannot be reached from the main network

The default would let the main network start connections into Lab. Nothing there needs to: I manage the lab VM through the Proxmox console and Intune reaches it over the internet. Keeping the default block means a compromised lab device and a compromised main-network device cannot meet in either direction.

## The UPS shuts the host down early

The UPS's own thresholds were 5 minutes and 10 percent. Stopping two GPU VMs and waiting on network storage needs more. The shutdown now starts at 20 minutes of runtime or 30 percent charge. On a battery that gives about 60 minutes at normal load, that still leaves 40 minutes of running time first.

## One DNS token per host for certificate challenges

The Proxmox host got its own DNS token, scoped to one zone with DNS edit and zone read, rather than reusing the token shared by older services. Losing one host's token then exposes one host. The NAS got its own in November. I then deleted the old shared token and proved it dead with a failed call. Copies of it sat in old archives, and deleting files could not recall those, but revoking the token made every copy useless.

## The gateway's mDNS proxy is off

On Auto it reflected service announcements from the main network into the lab VLAN, including device names, addresses and a serial number. My own devices all sit on one network, where mDNS works without a proxy. If a later phase puts speakers on an IoT network, the proxy goes to Custom with only those two networks named, never back to Auto.

## Client names match Tailscale names

Guests appear in UniFi under the same `pve-<guest>` names they carry on the tailnet, so one machine has one name across the gateway, Tailscale and the incident notes.

## The desktop VMs get a LAN zone that mirrors their tailnet tag

work01 and edit01 already carried `tag:untrusted` on the tailnet: internet, plus two named hosts. The Untrusted firewall zone applies the same rule on the LAN: SMB to the NAS, Tailscale packets to the same two hosts, nothing else on the main network. One trust decision, enforced at both layers. Since December the zone holds no VM and its SMB rule is gone.

## Discord is blocked with Block, not Reject

Block drops silently. On my own desktop that is fine, and it gives a probe nothing to read. For a client's users I would use Reject or a block page, so nobody mistakes a policy for a fault. Discord came off the list in December. The policy still uses Block.

## The mDNS proxy is scoped to two networks and one service

Speakers on the IoT network need their announcements to reach the phone app on the main network. The proxy runs in Custom mode with only those two networks and the one service the app needs. Lab and Untrusted are outside its scope, and captures prove nothing reaches them. Auto, which reflected everything everywhere, stays off the table.

## The speakers get one control port in, nothing else

The speaker's own mDNS record names TLS on TCP 1443 as its control port. That is the single allow from the main network, with replies allowed back, and only to the two speakers. AirPlay would need another port plus a range of dynamic ports into IoT, so it stays off.

## Open WebUI gets its own container

The chat front end runs apart from the model host. Model experiments on llm01 never take the interface down, and the container can be rebuilt without touching the GPU VM.

## The replacement Mac is enrolled without Apple Business

Automated Device Enrollment needs Apple Business, and Apple Business verification needs a registered organisation that matches a D-U-N-S record. This lab has no registered organisation, and I will not claim one. So the replacement Mac becomes corporate-owned the way the Mac mini did: its serial is registered in Intune as a corporate identifier before first power-on, then it enrols through Company Portal. I record the gaps against ADE as gaps: a local admin can remove the management profile, Intune's macOS LAPS cannot manage the local admin account without ADE, and nothing enrols during Setup Assistant.

## Platform SSO with the Secure Enclave method

The replacement Mac uses Platform SSO with the Secure Enclave method: phishing-resistant, unlocked with Touch ID, and the local password stays local. Password sync is the only method that ties the Mac password to Entra, and I do not want that. Microsoft allows one SSO extension payload per device, and supports Platform SSO on user assignments only. So the policy is assigned to a user group, and the Mac mini's older SSO extension profile was unassigned when the Mac mini moved over.

## The guest network uses the gateway's built-in guest zone

The Hotspot zone's built-in rules already block every private range and allow DNS and DHCP to the gateway. A custom zone would have meant writing and maintaining the same rules by hand. No captive portal: the SSID is password-protected and the portal adds nothing for a household. Client isolation is on.

## Docker stays in guests, never on the hypervisor

An unrecorded Docker Engine on the Proxmox host set the FORWARD policy to DROP, one sysctl away from cutting off every bridged guest. Containers run inside LXCs or VMs. Before any host upgrade, I compare the host's package sources with my notes. [Case study 22](case-studies.md#22-a-docker-engine-on-the-hypervisor-that-nobody-recorded).

## Administration from a separate cloud-only account

Business Premium has no Privileged Identity Management, so a separate account is the practical control. The admin account is cloud-only and used only from its own macOS user on a managed Mac. It holds an Entra ID P1 licence and no productivity apps or mailbox. Since October it has its own policy requiring a compliant device on all resources, rather than sharing the daily account's Office 365 policy. My daily account holds no admin role, so an accidental sign-in or consent prompt cannot become an organisation-wide decision again.

## Admin work gets its own macOS user, not a policy exclusion

Under Platform SSO, a second Entra account in the same macOS user signs in as an unknown device. Excluding the admin account from the compliant-device policy would have fixed that by putting the most privileged account under the weakest rule. A separate macOS user registered with Platform SSO keeps the admin account inside the policy.

## A Norwegian exit node, bought for its IP

An exit node is where traffic leaves the tailnet, so a distant one adds a detour for anything near home. The reason to have one in Norway is a Norwegian IP, for geo-restricted Norwegian TV used for language study. It replaced the Finnish exit node, which was retired a week later. I bought it from the datacentre operator, not from a country-named reseller of the same servers, because an exit node's value depends on the provider's IP reputation. [Case study 23](case-studies.md#23-an-exit-node-bought-for-its-ip-and-an-ssh-rule-that-did-nothing).

## Device join rights go to a named group

Entra's "Users may join devices" setting holds one group with the daily and admin accounts. Not All, because All includes the break-glass accounts, and nothing should join devices as them. Not the admin account alone, because Platform SSO joins a Mac in the daily user's name. [Case study 24](case-studies.md#24-a-platform-sso-join-refused-by-a-setting-i-changed-the-day-before).

## FileVault is enabled by policy, not in Setup Assistant

On a Mac Intune will manage, I decline FileVault at setup and let the policy enable it at the first logout. The key then goes to Intune and is never shown. A Mac encrypted at setup needs its key rotated before Intune holds one.

## The git repo moved to the new Mac as a whole folder

The clone moved as a hashed archive, so `.git`, the local tag holding the replaced June history, the hook setup and the private denylist all came with it. Hashes matched on both Macs. On the new Mac the gates were rerun before any commit: the sanitise check, a gitleaks scan of the full history, and a hook test with a staged fake key, which the private-key hook blocked.

## A vendor's egress range is excluded, with a compensating control

A server-side connector can never present a device, so a device policy can never pass it. I excluded only the vendor's published egress range from the device policy, marked not trusted, and put a policy requiring MFA with a seven-day sign-in frequency on that range for the daily account alone. Excluding the app would have done nothing, since Conditional Access targets the resource. Excluding the user would have removed the device check everywhere. [Case study 26](case-studies.md#26-a-server-side-connector-blocked-by-a-device-policy).

## The old Mac's keys were revoked before the erase

Each host's `authorized_keys` was edited from the new Mac, one line at a time, by fingerprint, with a dated backup and a second login proved after each change. The exit nodes now hold no SSH keys at all, so the only way in is Tailscale SSH under the narrow grant, plus each provider's console. GitHub lists one key, the new Mac's.

## Administrators are restricted with Conditional Access, not assignment

Assignment required does not apply to Global Administrators, so it cannot keep an admin account out of an app. A Conditional Access block on the app's server side does. The break-glass accounts stay outside both, as the recovery path. [Case study 28](case-studies.md#28-a-deny-test-that-passed-the-wrong-way).

## Exit nodes are pinned, never chosen automatically

The MacBook was found with automatic exit-node selection on, so Tailscale was choosing where its traffic left. An exit node changes the source address of every sign-in and the DNS path, so it is a deliberate setting: pinned to the UK exit on the MacBook, none on the Mac mini.

## An IPS signature that blocked my own traffic stays on

The gateway's outbound SSH scan signature dropped my Git fetches from the Mac mini. I kept it, because it is the alert a compromised host scanning outward would raise, and moved scripted Git to GitHub's SSH host on port 443. Suppressing it would have fixed one script and blinded the gateway to the real case. [Case study 30](case-studies.md#30-my-own-gateway-blocked-my-git-fetches-as-a-scan).

## The Mac mini takes SSH through macOS Remote Login, from one device

The Mac mini runs the standalone Tailscale app, which does not offer Tailscale SSH, so deploys use macOS Remote Login. Login is key-only, for one standard user, with root login off, set in a config file that sorts ahead of Apple's and proved with `sshd -T`. On the tailnet one grant allows it from the MacBook only. macOS also answers on the main LAN, since launchd owns the socket and the listen address cannot be narrowed, so key-only login is the control there.

## Exit nodes reboot themselves, on a staggered schedule

Unattended-upgrades installed kernels on the exit nodes, but nothing rebooted them, so one node was still on its build kernel fourteen months later. Each node now reboots itself after an update that needs one, at its own time, so the three are never down together. Tailscale updates itself, since its repository is outside unattended-upgrades. Its auto-update proved slow, sixteen days behind a release, so after a bulletin I push the update by hand. The trade is a short nightly outage on one node at a time, which costs nothing at that hour. [Case study 31](case-studies.md#31-exit-nodes-that-patched-themselves-and-never-rebooted).

## The GPU driver on llm01 stays held

The NVIDIA packages on llm01 are held, and I update them by hand. Ubuntu's unattended-upgrades installs security updates on its own, and a driver replaced under a running Ollama leaves the loaded module and the libraries on different versions until a restart. A held driver changes only when I run the procedure: save the hold list, release it, upgrade, check the module is built for the running kernel, restart the VM from the host, check the GPU, hold again.

## Container images are pinned, and updates are changes of their own

Open WebUI ran a floating tag, so any pull could bring a new version and a database migration. It now runs a release tag, and the speech sidecar is pinned by digest. An update means editing the image line, after a container backup and a cold copy of the database, with the new image pulled while the old one keeps serving.

## The gateway and network devices stay on auto-update

The gateway, its apps, the switch and the access point update themselves daily, overnight. During a security pass I found the gateway already on a version past a critical kernel fix, with no step from me. I judged that from the version number, not a release note for the exact build. The cost is that major versions arrive unannounced, so I read the appliances' versions at the start of every patch pass instead of assuming my notes are current.

## The editing VM stays on Rocky Linux 8

Rocky 8.10 is the last 8.x release and gets security updates until May 2029. The editing software's readme still names Rocky 8 as its Linux minimum, and Rocky documents no supported in-place major upgrade. I patch 8.10 and will build a fresh Rocky 9 VM when the vendor names a newer base, or by early 2028, with the current VM kept as the rollback. Superseded in December: the editing VM was destroyed, below.

## The personal agent keeps a group entry in its deny list

Under its current model runtime, OpenClaw puts every turn on a restricted surface with no execution environment when the deny list holds an entry outside the runtime's audited set. A deny list of audited names only would put turns back on the full surface. So at least one group entry stays, whatever else changes. [Case study 34](case-studies.md#34-an-agents-deny-list-that-did-not-cover-its-runtime).

## Monitoring moved to the NAS, not to a VPS

The host powers off most nights, so monitoring inside it went dark every night. A small VPS would give an outside view, but most of the data comes from inside the house, and Healthchecks.io already watches from outside. The NAS runs around the clock on its own UPS and sits on a different failure domain from the host. [Case study 36](case-studies.md#36-moving-monitoring-off-the-host-it-watches).

## Guest updates run from a script on the host, not from an agent

The weekly guest updates are scripted on the host, with every step logged, rather than run by an AI agent with root. A script does the same thing every week and can be read in full. The desktop and the Intune lab device stay out: one runs a rolling distribution with community packages, and the other takes its updates from Intune. [Case study 37](case-studies.md#37-an-update-script-that-killed-its-own-upgrade).

## The travel laptop runs Ubuntu, not Linux Mint

Intune enrols only Ubuntu LTS and RHEL on Linux, and my Conditional Access policy needs a compliant device for Office 365 on Linux. A Mint laptop could not reach the tenant's mail. [M365 labs](m365-endpoint-labs.md#linux-ubuntu-2404-on-a-physical-laptop).

## Host alerts and backup reports go to email

Telegram was offered for the host's backup reports and declined. I read my mail first thing each morning and Telegram about two hours later, which is too late to act on a failed overnight backup. The monitoring stack's alerts stay on Telegram. [Case study 39](case-studies.md#39-host-mail-that-bounced-for-two-months).

## The host dead-man's switch is retired, not taught about downtime

The NAS's check of the Proxmox UI and its Healthchecks.io heartbeat read every night as an outage. Teaching them about the shutdown silence would have kept a signal that ran on the NAS, inside the alert path's own failure domain, so it added nothing independent. The host exporter's down alert covers a host outage and honours the silence. The external watchdog on the alert path stays. [Case study 42](case-studies.md#42-retiring-the-old-monitoring-container).

## Home services get private names, not public records

The names live only as rewrites in my DNS filter, and the certificate comes from a DNS challenge, so nothing about the home network appears in public DNS and no port is opened. The cost is that a device off the tailnet cannot reach them, which is the point. [Networking](networking.md#private-names-for-home-services).

## Phone widgets read one feed, not the monitoring stack

A widget cannot hold a token, and opening Prometheus or Alertmanager to the phone would undo the loopback binding and the firewall rule. One read-only feed with no credential, loopback-bound and published through the proxy, gives the widgets what they need and nothing else. [Monitoring](monitoring-and-backups.md#status-feed-and-phone-widgets).

## Guest updates run on a timer and always mail a report

The schedule is a systemd timer on the host, not a scheduled AI task, because the job needs root there. The report is sent from an exit trap, so a run that aborts or is refused still says so. [Case study 41](case-studies.md#41-weekly-guest-updates-with-a-report-that-cannot-be-skipped).

## Unused GPU VMs are destroyed, the GPU stays

In December I destroyed the desktop, the editing VM and two test VMs rather than keep patching VMs I was not using. The editing software runs on my MacBook. Each keeper got a protected final archive, held at least to the end of January. Selling the RTX 5080 was weighed and declined for now: it stayed in the host with no use chosen, and the GPU lock script stayed with an empty list for the next GPU VM. Later the same day a simpler work desktop took it ([case study 47](case-studies.md#47-a-gpu-that-fell-off-the-bus-after-one-shutdown)). [Case study 45](case-studies.md#45-tearing-down-four-gpu-vms).

## The overnight silence waits for the alerts to clear

Lifting the silence on a timer would just move the race. Lifting it when the host's alerts have been clear for three counts in a row matches what the silence is for, and a 10-minute cap means a guest that never comes up still alerts. [Case study 44](case-studies.md#44-lifting-the-overnight-silence-only-when-the-alerts-clear).

## The work desktop is awkward to game on, not locked down

work02 has a small disk, no controller, no admin rights for the daily account, no snap store, and a gateway block on a few game and social sites. The GPU still runs any game that gets past those, and I accept that. The point is friction for me, not a control against an attacker. [Case study 47](case-studies.md#47-a-gpu-that-fell-off-the-bus-after-one-shutdown).

## Unknown platforms get their own block, not a wider CA001

A separate policy for unknown platforms leaves the compliant-device policy as it was, and Microsoft documents the pattern. Widening CA001 to any platform would have pulled iOS into a policy that iOS handles through app protection. [Case study 49](case-studies.md#49-blocking-sign-ins-from-unknown-platforms).

## DMARC moved without waiting for reports

The wait for weeks of passing reports could never end, since nothing sends from the domain but Exchange Online, which already passed. A test message under the new policy is the proof, and `p=none` is the rollback. [Case study 48](case-studies.md#48-a-dmarc-move-that-waited-for-reports-that-could-not-come).

## One sign-in for my apps, but no shared cookie

One cookie for the whole domain would have been simpler. It would also have gone to every other service under that domain, on other machines. Each app gets its own cookie instead, after a signed ticket that is good once. The Microsoft account was chosen over passkeys because it also covers Grafana and Open WebUI. [Case study 54](case-studies.md#54-one-sign-in-for-seven-apps-through-entra-id).

## The power page's token holds three rights

The page that wakes the Proxmox host and starts its guests could have used an administrator's token. It holds see guests, start and stop guests, and shut the host down. The installer asks Proxmox what the token may do and stops unless the answer is exactly those three. [Case study 56](case-studies.md#56-a-second-button-press-that-reset-a-windows-vm).

## Rules judge, a model only writes

The page of checks uses fixed rules to decide what is wrong. A local model turns the finished list into two or three sentences. A model that judged would sometimes miss a fault and sound sure about it. [Monitoring](monitoring-and-backups.md#a-page-of-checks).

## Outside services never page me

Fourteen providers' status pages are on a dashboard with no alert behind them. An alert should ask for something I can do. [Monitoring](monitoring-and-backups.md#gateway-exit-nodes-and-outside-services).

## One release script, not an installer per app

An installer per change left a chain of undo steps that had to run in one order, and older installers that would have put old versions back. One script now carries every app and puts back only the one that fails. [Case study 58](case-studies.md#58-fifteen-installers-replaced-by-one-script).

## The local model keeps Ollama's port

When a new engine took over on llm01, a small translator took Ollama's port and nothing else changed: no app, no firewall rule, no probe. It also keeps Ollama useful as the spare, because the callers cannot tell the two apart. The cost is one more small program to look after, and an alert to say which engine is running. [Case study 61](case-studies.md#61-a-new-engine-behind-the-old-port).

## Private notes go to the local model only

My notes app answers questions through llm01 and has no switch that would send them to a hosted model. Other apps have such a switch, because a line for the task list is a different matter. Leaving the switch out means no wrong press can send private notes away. The cost is that questions get no answer while the host is off.

## Khoj was replaced, not repaired

A repair would have meant finding out why its index had stopped, then trusting it again. An app that already read the vault could do the reading and the searching on the NAS, which does not sleep. It had to pass ten questions with known answers before Khoj went. [Case study 63](case-studies.md#63-a-forced-sync-that-emptied-the-index).

## The agent's filing tool stays closed until its approval is proved again

The approval worked under one runtime and did not exist under the next. The tool is useful and not needed, so it stays on the deny list until deny, no answer and allow once have each been seen on the real agent. [Case study 62](case-studies.md#62-an-approval-that-belonged-to-the-runtime).
