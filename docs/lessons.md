# Lessons

Operating principles from running this estate. Each one cost me time before I wrote it down.

## Method

- **Ground truth first.** Pull live state before acting. Documented state can be wrong, not only stale. My own notes recorded a working VM's passthrough as unverified, and a riser as the wrong length.
- **Resolve drives by serial and PCI devices with `lspci`.** Device names reshuffle between boots.
- **When two systems differ and one works, test the working one.** Vary the thing you have not varied yet.
- **A test that cannot fail proves nothing.** A clean result means little unless the old state is known to fail under the same conditions.
- **A failing test rig proves nothing until a known-good part passes it.** The twin of the rule above.
- **Change one variable at a time,** even when a second suspect is in the same settings screen.
- **A diagnosis is only as sound as the platform it was taken on.** Confirm the machine underneath is healthy before blaming the software on top.
- **Read the tool's own report before forming theories.** Intune's Linux agent logged expected and actual values for every setting. I made three changes before reading it.
- **Record hardware by part number from the order, not from memory.**
- **Convert time zones before correlating logs.** A guest logging UTC and a host logging BST put an effect before its cause.
- **Save incident logs somewhere other than the failing device, and record where.**

## Monitoring

- **Monitoring must not share a failure domain with what it monitors.**
- **Probe the dependency, not only the service.** A GPU fell off the bus and every probe stayed green, because the HTTP endpoint still answered.
- **Test a false-positive theory against the data before tuning an alert.** Doing so exposed a five-week outage.
- **A task that reports Success has proved only that it exited cleanly.** Verify the outcome.
- **A Prometheus `for` timer restarts at every reload.** Expect a fresh wait when testing a new rule.
- **A systemd timer's `Condition*=` gates only the timer.** Starting the service by hand bypasses it, so a manual run proves nothing about the schedule.
- **An Alertmanager silence is temporary.** Anything meant to stay off is commented out at the rule with a dated note on what re-arms it.
- **End every monitoring session with a dashboard check.** A real red alert once hid among test alerts for six days.
- **Zero AER counters can mean AER is not collected at all.** Check the root port advertises the capability before trusting a zero.

## Change safety

- **`sed` exits silently when nothing matches.** Grep the file after every edit.
- **`pvesh set` prints nothing on success.** Follow it with a `pvesh get`.
- **A VM's hardware config applies only on a full stop and start.** A guest reboot keeps the old QEMU process.
- **Package removal scripts stop services by unit name,** whatever binary the unit actually runs. Check service status after any package operation.
- **`purge` deletes modified config files without asking.** Back them up first.
- **Read the `apt autoremove` list before confirming it.**
- **Before decommissioning a host, check what calls into it,** not only what runs on it.
- **Delete a server's DNS records before deleting the server,** or the next holder of that IP inherits your name.
- **Run multi-line command blocks one command at a time** when a session crosses hosts. Buffered input can land on the wrong machine.
- **Never paste command output back into a shell.** Any line that is a valid command will run.
- **Compose stacks need an explicit restart policy.** Without one, a reboot leaves containers down.
- **Update a script's header comments in the same edit as its logic.** A wrong comment inside the file that enforces a rule is worse than none.

## Secrets

- **A secret is compromised the moment it is pasted into a chat or ticket.** Deleting the transcript reduces exposure. Rotation is the remedy.
- **Write secrets directly into the file on the target host and verify structurally:** line count, hash comparison, a redacted print. Never echo the value back.
- **Placeholder discipline and secret discipline are the same habit.** Literal placeholder text in live config and a pasted real value both come from copying a code block wholesale instead of editing on the host.
- **A secret scanner on the repo does not cover the channel the repo was built in.** The commit hook blocks secrets in git. Nothing blocks a paste.
- **A redaction filter must match the file's syntax.** A `key=value` filter does nothing to YAML.
- **The SHA-256 of empty input starts `e3b0c44298fc`.** If two "secrets" hash to that, the grep matched nothing.

## Virtualisation and hardware

- **A passive riser caps the link at its own rating, and Auto does not know it.** Set the slot's link speed in BIOS to the cable's rating.
- **An idle PCIe link reading is not evidence of degradation.** NVIDIA cards drop to Gen1 at idle. Measure under load.
- **Map slots to root ports with `dmidecode -t 9` before changing a per-slot BIOS setting.**
- **`qm showcmd --pretty` shows what QEMU is actually told.** `qm config` is the abstraction.
- **Under Ollama, a model must fit fully in VRAM with its context to be usable for interactive work.** Benchmarks of models that spill to system RAM do not transfer. This was a limit of the engine, not of the card. Another engine runs a 40 GB model on the same 16 GB card at a usable speed ([case study 61](case-studies.md#61-a-new-engine-behind-the-old-port)).
- **Keep Ollama's local settings in a systemd drop-in.** The installer rewrites the main unit on every upgrade.
- **On CachyOS, prefer AUR source packages over `-bin` packages** for anything linking system libraries.

## Networking

- **Change a guest's LAN IP over its tailnet address.** The SSH session survives the renumbering.
- **Tailscale ping bypasses ACL grants.**
- **A guest firewall rule does not open a port on the tailnet.** Check the grant.
- **Tagging a Tailscale device removes its member status.** Check what it currently gets as a member before tagging it.
- **Windows Firewall's `LocalSubnet` scope means the physical NIC's subnet,** not an overlay network. Scoping RDP to it to mean "Tailscale only" locked me out of a VPS.
- **An active exit node is a silent DNS variable.**
- **Recreate every DNS record before switching nameservers.**

## Microsoft 365, Intune and Entra

- **"Compliant" means something only if a policy was evaluated.** Set the no-policy default to Not compliant before building compliance-based Conditional Access.
- **Read the per-setting view, not the badge.** Policy delivery and compliance evaluation are separate steps, and the device header updates last.
- **Error and Noncompliant are different results.** Error means the device could not evaluate the setting. Fix the reporting, never by removing the setting.
- **Intune status lags the device.** Read the registry or the app's own policy page first.
- **Succeeded means the setting was accepted, not that the device matches it.**
- **A Conditional Access policy with no target resources evaluates nothing** and looks healthy in the portal.
- **An unassigned profile also looks healthy.** Check assignments first when a profile seems to do nothing.
- **Report-only results are on their own tab** in a sign-in's details, not in the list view's Conditional Access column.
- **Break-glass accounts need a registered MFA method** whatever the Conditional Access exclusions say.
- **Consent and token issuance are separate.** Conditional Access can refuse the token. It cannot stop a Global Administrator consenting for the whole organisation.
- **Global Administrator does not include eDiscovery.**
- **Autopilot name templates support `%SERIAL%` and `%RAND:x%` only,** 15 characters. Apple and Android profiles use a different syntax that looks similar enough to copy by mistake.
- **An Autopilot hardware hash comes from the SMBIOS serial.** Set it before first boot.
- **Each Shift+F10 session at OOBE starts from scratch.** Execution policy and loaded modules do not carry over.
- **A Windows console in QuickEdit selection pauses the process writing to it.** Check for `Select` in the title bar before calling a job hung.
- **Never deploy one app through both LOB and Win32 channels.**
- **The Apple MDM push certificate is renewed, never recreated.**
- **Editing an iOS app protection policy can reset its device-type targeting.** Scope with an assignment filter.
- **Firefox on macOS never presents a device identity to Conditional Access.**
- **Read admin-only state on a standard-user device with a SYSTEM platform script** that writes to a public folder. Never write secrets to it.
- **Check SharePoint and OneDrive sharing defaults on any tenant you touch.**
- **Quote the customer-managed Compliance Manager score,** not the overall figure.

## Gateway, renumber and power

- **Confirm who owns the edge device before designing around it.** My first gateway plan assumed modem mode on an ISP router that was not mine.
- **Sweep the live estate for the old subnet before a renumber, then list by name what grep cannot see.** The sweep found an NFS export that would have broken every backup, and an export that had silently broken a mount for two months. Database rows, appliance schedulers and DNS services need a check by hand.
- **Keep the old address as a second address until cleanup.** ifupdown2 takes two `address` lines and netplan takes a list. A session over the old address survives the change.
- **Statics on one switch keep working through a renumber.** Only traffic leaving the subnet stops.
- **Restart `pvestatd` along with the cluster services after a Proxmox network change.** Without it, every guest reads as unknown in the API and every guest-down alert fires.
- **A DNS rewrite can outlive the address it points at.** After the old host address was removed, the UI looked dead because a rewrite still pointed there.
- **Read the routing table before writing an "allow internet" rule behind another router.** The upstream router's subnet sits in the same zone as the internet.
- **When you stop a guest to keep it as a rollback, set it not to start at boot in the same step.** Otherwise it comes back after the next reboot.
- **A probe that cannot read a certificate is invisible to an expiry alert.** Pair every expiry rule with a probe-failure rule, and after adding a probe, check that every expected instance reports.
- **A host rebuild loses whatever certificate setup lived on the old host.** Check what each service actually serves after a rebuild.
- **A scrape job that is always down hides the next real one.** Build its exporter or delete the job.
- **Unprivileged ICMP needs `ping_group_range` or `CAP_NET_RAW`.** A systemd drop-in scopes the capability to one service.
- **Alertmanager's `group_wait` sets a floor on what ever notifies.** A test outage must outlast the rule's `for`, the group wait and a scrape interval, or it fires and resolves without sending.
- **Prove an alert by inverting it, then revert in the same sitting.**
- **A USB device plugged in before its package's udev rule existed keeps the wrong permissions.** Reload the rules and replay the add events.
- **Put a token on a host without it reaching the screen.** `read -rs` into a variable, check its length, write it with a restrictive umask, unset it, and shred the file once the tool has stored it.

## Lab VLAN

- **Never put a rollback command in the same run of commands as the checks.** A rollback pasted along with the verification steps undid a change that had passed every check. Give the rollback only when a check fails.
- **Check the prompt before pasting a test that must run on a specific machine.** A firewall test from the trusted side proves nothing.
- **Show a deny rule per protocol, not only per address.** Ping allowed and TCP blocked to the same address separates a policy decision from a routing fault.
- **A VLAN-aware Proxmox host can capture any VLAN on its trunk.** `tcpdump -nn -e -i <nic> vlan <id>` shows every sender's MAC when the gateway UI cannot.
- **`bridge vlan show` prints one line per VLAN on a full-range trunk.** Use `bridge -c vlan show dev <port>` and cap the output.
- **Firewall policy controls connections, not what the gateway announces.** An mDNS proxy on Auto reflects every network's services into every other network.
- **An empty flow view is not proof of no traffic.** Read the policy counter and capture on the wire.
- **Test an explanation one variable at a time and keep only what changes the result.** Turning the proxy off removed the reflected records but not the counter, so the proxy was a finding, not the cause.

## Untrusted zone

- **Take a fresh gateway backup at the end of any day that changes the gateway.** A backup from before a change is a rollback point, not a backup of the result.
- **Moving a Tailscale node behind a firewall zone can break its direct LAN paths, and Tailscale hides it by relaying.** Take `tailscale ping` before and after any segmentation change.
- **An allow policy into a zone whose reverse direction is blocked needs return traffic allowed.** For SMB, the mount hangs rather than failing, which is harder to read.
- **Prove an application block by its policy counter.** A spinning page looks the same as a network fault.
- **Include an allowed port in every set of deny tests,** run the same way. Without it, "blocked" could mean the test method does not work.
- **fish has no `/dev/tcp`.** Wrap TCP probes in `bash -c '...'`.
- **A catch-up backup can lock a VM you have just shut down.** Check the backup task list, wait for the job, then retry the config change.
- **Read the config of every guest a change touches, not only the one being tested.** The second desktop VM's config held several things my notes did not.

## IoT zone

- **Find out what a client actually does before writing cross-VLAN rules.** Capture its discovery on the trunk while relaunching the app, then design from that.
- **Ask an mDNS device directly when a capture comes up empty.** `dig @<device> -p 5353 -t PTR <service>.local` returns the full record, including the port the app connects to.
- **A capture on the hypervisor's uplink sees multicast, broadcast and its own traffic, nothing else.** Unicast between two other switch ports never reaches it.
- **Prove a proxy's scope both ways.** A capture on the target network for the forwarded query, and captures on every other network for anything beyond their baseline.
- **Record each network's mDNS baseline before turning a proxy on.** The gateway queries every network itself once a minute.
- **A custom block to the gateway shadows the built-in mDNS allow.** Put an explicit allow above it on the zone the proxy serves.
- **Check DHCP guarding's trusted server on every new network.** The form can pre-fill a factory address.
- **Move both halves of a paired device in one step,** and power-cycle them after changing the switch port's native network.
- **Prove a cross-zone allow with a counter the gateway cannot generate.**
- **Test a feature from a path that cannot borrow another feature's route.** AirPlay looked fine until it was tested from an app other than the speaker's own.
- **Turn Tailscale off on a test phone that accepts the LAN subnet route.** Otherwise the test may measure the tunnel, not the LAN.
- **A cold boot can be checked after the fact from the guest's persistent journal.** Match the guest's boot list to the host's, then count Xid lines per boot.

## Backups and the NAS

- **Plan a VM's backup space from the guest's used space when its filesystem already compresses.** vzdump's zstd barely shrinks data that Btrfs has already compressed.
- **A storage total in Proxmox may be a share quota, not the volume.** Read the volume's free space on the NAS itself before predicting a shortfall.
- **Mount a secondary disk by UUID with `nofail`,** so a missing disk does not stop the guest booting.
- **On DSM, a listener on port 22 with SFTP off can be the rsync service.** Its SSH transport defaults to 22. Check File Services before assuming, and prove the result from a client, since DSM ships no `nc`.
- **A Synology volume's lock icon means encryption. Check where the key vault lives.** A Local vault unlocks at boot unattended, so it protects drives that leave the box, not a stolen running unit. Keep the recovery file off the encrypted volume.
- **Check a NAS for data scrubbing on day one, not after a failure.**
- **Check Hyper Backup vault integrity only through DSM's own restore wizard.** A vault can look corrupt to third-party tools while intact.
- **UniFi's device fingerprint is a guess.** It labelled a MacBook on a private MAC as an iPhone. Identify a client by its MAC against the device's own network settings.

## Guest network

- **A UniFi zone may get its built-in rules only when a network joins it.** Read the zone again after creating the network, and plan custom rules against what appears.
- **Read the built-in rules before writing a custom one.** A planned block on the ISP router's LAN was already covered.
- **Reread the whole form when a UniFi form changes mode.** Switching an SSID off captive portal reset its security protocol.
- **Read the live port list before changing a switch port.** My notes had two ports swapped.
- **Strip the test client before testing isolation.** Quit Tailscale, and test the gateway's resolver with `dig @<gateway>` when the client has its own DNS profile.
- **An isolation test needs a positive control.** Zero replies between two guests prove nothing until the same pair answers on a network without isolation.
- **A UniFi hit counter shows where the gateway counted a packet, not which rule blocked it.** Prove a deny from the client.
- **Give a real example value in a command, never a placeholder.** A placeholder address was run as typed.

## GPU closure, updates and edit01

- **Check the kernel command line before choosing a log line as a verify gate.** With `initcall_blacklist=sysfb_init`, the `vgaarb` boot VGA line ignores the firmware's primary display setting.
- **Holding kernel meta-packages does not freeze a kernel that is already installed.** Read `uname -r` and the dpkg log before recording which kernel a test ran on.
- **A record kept across several chats can miss entries.** Gather every reading before closing a count.
- **A transitional metapackage can be the only thing keeping the real driver installed.** Mark the real package manual before removing the transitional one.
- **Audit a hypervisor's package sources before upgrading it.**
- **On Proxmox, upgrade with `apt full-upgrade`,** and confirm the old kernel stays in the boot menu as the fallback.
- **Install out-of-tree drivers with DKMS.** A `.run` install without it breaks on the next kernel update.
- **Ask the guest agent before debugging a black screen.** It separates a failed display stack from a stuck boot.
- **"Login incorrect" can mean the wrong user name.**
- **A command-not-found prompt can install packages.** Read it before answering.

## Remediations

- **Read the device log before rerunning a test whose result was never captured.** The log may still hold it.
- **Intune Remediations Device status shows only the latest uploaded result.** Screenshot within the hour after the fixing run.
- **Time a drift test from the last logged run, not the clock.** The hourly schedule slides later.
- **Prove a licence change from `licenseAssignmentStates`, not the admin centre panel.** The panel can show a change that never landed.
- **Make the change that grants before removing the one that conflicts.** Prove it, then remove.

## Separate admin account

- **Prove the new admin account in every portal before removing roles from the old one.** The other order leaves nobody to fix a mistake.
- **Read a consent grant's type on the app's Permissions blade.** A grant recorded as one user's consent was admin consent for the organisation.
- **List a user's assigned roles before removing the one you know about.** An unrecorded Security Administrator role was still there.
- **Check which domain each break-glass account is on.** One was on the custom domain, contrary to my notes.
- **Test break-glass access from a private window.** It presents no device identity, which is the case the exclusion exists for.
- **Read the sign-in log per resource.** One portal session produced one resource outside the policy and another inside it.

## Platform SSO

- **Platform SSO is assigned to users, not devices.** A design that waits on an empty device group does not work. Assign the user group and pilot on an existing Mac.
- **Under Platform SSO, the device identity goes only to the Entra account registered in that macOS user.** Give each Entra account its own macOS user.
- **A second macOS user registers through the Platform SSO prompt at login.** Company Portal sign-in there is device enrolment, and fails on a Mac that is already enrolled.
- **Platform SSO replaces the Mac's Entra registered object with a joined one.** Apps on old tokens fail until they sign in again. Wait for Intune's next check-in before treating it as a fault.
- **Intune's device page carries two IDs.** Match an Entra object only against the field labelled Microsoft Entra device ID.
- **An Office 365 compliant-device policy reaches the admin portals.** The break-glass accounts are the recovery path, not the policy's scope.
- **Export interactive and non-interactive sign-ins together.**
- **Crop the Activation Lock bypass code** from every Intune device screenshot.

## Exit nodes

- **An exit node's value is where traffic leaves, not the route to it.**
- **Prove an exit node's purpose against the service itself** before building it out.
- **Buy from the datacentre operator, not a country-named reseller.**
- **A Tailscale `ssh` rule needs a network grant to the same destination.** A timeout with the node online points at the ACL first.
- **Close public SSH at the provider's firewall,** and keep the provider's console as the way back in.
- **Check that `unattended-upgrades` is actually switched on** by reading the APT setting back.
- **A port that times out while the provider panel reads "installing" is not yet a fault.** Wait, and run a positive control on the same port elsewhere.

## The replacement Mac

- **Narrowing who may join devices to Entra can break Platform SSO for the daily account.** Scope joins to a named group.
- **Read the Device Registration Service audit log when Platform SSO fails.** The Mac's dialog gives no reason.
- **Add a Platform SSO Mac to a device group only after it has joined.** Registration replaces the device object.
- **The Intune policy summary lists only configured settings.** Read it against the list you intended before assigning.
- **Decline FileVault in Setup Assistant on a Mac Intune will manage.** On an already encrypted Mac, rotate the key so Intune holds it.
- **Check a new Mac's OS version against the compliance minimum before enrolling.**
- **Inventory local-only data before replacing a machine,** by checking what each sync tool covers.
- **Prove a pre-commit hook with a file name the repo tracks.** A gitignored test file is never staged, so no hook runs and it looks like a pass.
- **Guard every append to an `authorized_keys` file.** Test the source exists, back up the target, and check the line count after.
- **Write config files with `printf` one-liners, not heredocs pasted from a chat.** An indented closing marker is never seen.
- **Include the prompt line when pasting output from a machine with a twin.**

## Synced vaults and secrets

- **Prove where an app stores a secret before entering it on a synced device.** Test with a dummy value and grep for its length, never the value.
- **Plugin settings in a synced Obsidian vault are shared state.**
- **Set Syncthing ignore patterns before the app that writes into the folder first runs.** Ignore files do not sync between devices.
- **In a hub-and-spoke setup, add the ignore pattern on the hub and every spoke.**
- **Contain first, then rotate.** Rotating while the file still syncs spreads the new key too.
- **Syncthing conflict copies sync like any other file.** Diff each before deleting it.
- **Check a vault for executables before a new device pulls it.**

## Conditional Access and connectors

- **Conditional Access targets the resource, not the client.** Excluding a client app from a resource-scoped policy changes nothing for its sign-ins.
- **A server-side connector can never satisfy a device grant.** Read the sign-in's device detail and user agent before designing around it.
- **Move a privileged account to its own policy, and prove it, before carving an exclusion into the policy it shares.**
- **Conditional Access is evaluated only when a token is issued.** An idle connector on a cached token shows nothing. Force a fresh token to prove enforcement.

## Wake-on-LAN and power

- **Read the firmware setting itself.** A note saying "WoL on" survived for weeks with Power On By PCI-E disabled.
- **Capture on the wire to split sender from receiver.** A 102-byte UDP payload on port 9 is a magic packet.
- **Check what the board does when power returns before a power-cut test.** With Restore on AC Power Loss set to Power On, cutting and restoring power boots the host and proves nothing.
- **A test shutdown can cut catch-up backups short.** Check for locks and partial archives, then rerun.

## Replacing a managed device

- **User-targeted assignments follow the user to a new device. Device-group memberships do not.** Add every device-group membership by hand as a build step.

## Testing controls

- **A deny test only counts if the test account is subject to the control.** Check the control's exemptions before choosing the account.
- **Assignment required does not apply to Global Administrators.** Use Conditional Access to restrict an admin account from an app.
- **Device claims travel with the session.** Tokens a server redeems on a session started on a compliant device carry that device's claims.
- **An expected failure that succeeds is the finding.** Contain first, then read the logs.
- **The audit log's portal view can show nothing where the export holds the record.** Export before concluding an event is absent.
- **A first sign-in date is not a consent date.**

## Decommissioning

- **Search every machine's schedulers when retiring a server.** A dead job on the NAS kept a retired mailbox's token in use.
- **Check an object's ID before deleting it, not its name.**
- **Check a node's live peers before retiring it.** An exit node with no active peers but your own session is safe to remove.
- **Read a device's automatic settings.** Automatic exit-node selection was on without being chosen.

## SSH on macOS and the gateway IPS

- **A fresh macOS Remote Login has no host keys.** `sshd -t` fails with `no hostkeys available` until `sudo ssh-keygen -A` makes them.
- **In `sshd_config.d` the first value wins.** Name a local file to sort before Apple's, and prove the result with `sudo sshd -T`, not by reading the file.
- **Never paste comments, config or terminal output into an interactive zsh on macOS.** `#` is not a comment there, and command lookup ignores case, so `HostName` runs `/bin/hostname`. Write config with a heredoc.
- **Check the prompt names the right machine before pasting.**
- **A non-interactive SSH command gets a bare PATH.** A deploy script run over SSH sets its own.
- **When a server offers a newer host key type, force the one you recorded** on the first connection, so the fingerprint shown is the one you checked on the server.
- **A working connection that starts timing out points at the IPS.** Read the gateway's security events before touching keys or config.
- **A cached `docker compose up -d --build` can leave the old container running.** Add `--force-recreate` when a deploy must restart, and check the created time.

## Patching remote hosts

- **Judge a host's patch level by the running kernel, not by apt.** Compare `uname -r` with `/var/run/reboot-required.pkgs`, and set automatic reboots with a time, staggered across hosts that share a role.
- **Third-party repositories sit outside unattended-upgrades.** Use the vendor's own updater, or add the origin on purpose.
- **Run an upgrade that restarts your access path as its own systemd unit,** with a log. It finishes after the session drops, and its status is there when you reconnect.
- **Open the out-of-band console before rebooting a remote host,** and know what it depends on. A console that runs through an agent on the host needs the host's network.
- **Read a host's time zone before setting a clock time on it.**

## RADIUS and 802.1X

- **RADIUS-assigned VLANs need a setting on each side.** The server needs VLAN assignment on for the network type, and each user needs the VLAN with tunnel type 13 and medium type 6. A user with no VLAN falls back to the SSID's network, which makes a good positive control.
- **Turn the client's VPN off before testing a VLAN.** With Tailscale on, a subnet route reaches the main LAN and a deny test passes the wrong way.
- **A phone uses a different private MAC per SSID.** Identify a test client by the MAC on the phone's own WiFi page, not by the gateway's model guess.
- **Any answer from the target proves reachability.** An error page from the NAS shows the path is open. Only a timeout or a reset from elsewhere shows a block.

## Containers and updates

- **Check whether a SQLite database runs in WAL mode before copying it.** The newest writes can sit in the `-wal` file after a clean stop. Copy and restore all three files together, with the container stopped.
- **Pull the new image before stopping the old container.** Over a slow link the pull is the long part. Done first, the outage is about a minute.
- **Grep the whole container log for migrations.** By the time a container reads healthy, a short tail shows only page loads.
- **A compose service with no `ports:` entry is reachable only by its neighbours.** Test it from inside a neighbour's container, which proves the path the application uses.
- **`docker compose config` without `--services` prints the interpolated secrets.** Validate with `--services` or `--quiet` in any shared session.
- **Check a project is still maintained before building on documentation that names it.** The speech server the front end's docs describe had been archived for ten months.

## Services bound to an address

- **A Synology Tailscale package update can leave Tailscale in userspace mode.** Everything listening on all interfaces keeps working. Only a service bound to the tailnet address stops. After every update, read `ip -br addr show tailscale0` and the service itself, not `tailscale ping`.
- **A listener count does not prove anything reaches the listener.** Sockets opened before an address went away still count. Outbound errors such as "network is unreachable" to the service's own LAN are the tell.
- **When every peer of a hub fails at once, start at the hub, and date the fault from the peers' last-seen times.** Then match the date to the change log.
- **A boot task that restarts a service bound to an address must wait for the address, not the interface.**
- **Read the records for an existing fix before building one.**

## Client-side faults on macOS

- **Capture on the server before blaming the network.** Zero packets during a connect attempt means the client never sent, which clears the server, the certificate and the path at once.
- **A Mac app's self-update can leave its Local Network permission off.** Terminal holds its own grant, so tests from Terminal pass while the app fails. Check the app's grant after any update.
- **A Local Network switch that reads on is not proof the grant works.** Switch it off, quit the app, switch it on.
- **An app's error dialog can name the wrong layer.** Two certificate and network messages both pointed away from the cause.
- **Test a theory with a reversible change before a permanent one.** A temporary certificate disproved a key-type theory in minutes, and the real certificate's renewal path stayed untouched.

## Patch passes

- **Read every appliance's version at the start of a pass.** Devices on auto-update move major versions overnight, and may already be past the fix.
- **Check an advisory's fixed versions against the upgrade simulation** before running it.
- **Read an upgrade's new dependencies, not only its removals.** A Proxmox minor release installed a multipath daemon enabled at boot. `multipath -ll` printing nothing afterwards is the check.
- **needrestart ignores `apt-get -y`.** Set `NEEDRESTART_MODE=l` for unattended runs.
- **Keep the package that carries your session out of the main transaction.** Upgrade everything else in the foreground, then replace Tailscale in its own systemd unit.
- **Read the running kernel at the start of a session, not the notes.** Unattended kernel installs plus a nightly power cycle change it with no record.
- **DKMS builds an out-of-tree driver only for kernels installed after it.** Record which fallback kernel actually carries the driver.
- **Tailscale auto-update is eventual, not prompt.** After a bulletin, push the update by hand and read `tailscale version`.

## Agents, alert rules and passthrough

- **Under a provider runtime, an agent's tool list is not its control surface.** Read the framework's own policy docs for that runtime before judging the list.
- **A refusal counts when the docs or the code tie it to a policy, and a canary checked on disk confirms it.** I first called a documented refusal luck.
- **A setting named after a tool may not reach the runtime that owns the tool.** Prove a disable by reading the tool list afterwards.
- **A log can only audit what it records.** Make one call that should appear, and find it, before using the log as evidence.
- **`launchctl bootout` stops a launch agent until the next login only.** `launchctl disable` survives logins, and `launchctl print-disabled` reads it back.
- **Unit-test an alert rule with data that should and should not fire it.** Run the old rule through the test first. A failure there proves the test can see the fault.
- **A parallel run of a new monitoring system is a free test of every rule.** Treat any difference in firing alerts as a finding, not noise.
- **A UPS's runtime estimate depends on load.** Gate battery alerts on the on-battery flag.
- **Pass a USB device to a VM by its ID, not by host port.** A port line hands the VM whatever is in that socket.
- **Retiring a device includes deleting its passthrough lines from every VM.** Grep every VM's config for its ID.
- **Prove a token revocation by using the token.** A token gone from the list is not proof. A failed call is.
- **A thin disk keeps freed blocks until a trim reaches the host, and vzdump copies them.** Compare the host's allocation with `df` in the guest before reading archive growth as data growth.
- **An offsite folder picker can show a parent ticked with a subfolder excluded.** Read what a backup version actually holds.
- **A new Synology user's file share mount fails until the user signs in once.** "Disallow the user to change account password" does not clear the first-login flag, and the mount fails with `STATUS_PASSWORD_MUST_CHANGE`.

## Monitoring on the NAS, guest updates and share permissions

- **A parallel run across a planned power-off differs by design.** Match each extra alert to the boot list before calling the gate. Alerts that stayed silent through the same window are evidence too.
- **A DSM firewall that reads enabled can filter nothing.** Read each interface's rules and its no-match action.
- **An unauthenticated Alertmanager lets anyone who can reach it mute every alert.** Bind what you can to loopback and allow the rest from named sources only.
- **An in-place edit of a single-file bind mount leaves the container on the old file.** `sed -i` writes a new file. Restart the container and read the file inside it.
- **A successful reload proves the parse, not the change.** Read the change back: the new label in a query, the new rule in the API.
- **An alert expression that aggregates drops the labels a silence matches on.** `absent()` and `count by` keep only what they name. Give those rules the label as a rule label, and unit-test it.
- **Order a shutdown hook against what it guards.** systemd stops units in the reverse of start order, so a unit ordered after the guest service runs its stop step before any guest stops.
- **Copy a secrets file over an existing one with its permissions kept.** A plain copy keeps the destination's mode.
- **Retire a service on a guest that boots daily with `disable --now`, never `stop`.** A stopped service comes back at the next boot.
- **Query a metric before trusting the rule that names it.** A rule over a missing metric never fires and never errors.
- **Read a share's effective permissions per user, not the ticked boxes.** Group grants apply silently. In DSM, set No Access per user, never on a group that holds an admin.
- **A service account outlives the machine it served.** When retiring a machine, list the accounts it used on other systems.
- **A tool that runs commands through a service it may upgrade must run them outside that service.** An upgrade started by the QEMU guest agent died when it restarted the agent. Run each transaction as its own systemd unit and poll it.
- **Gate a reboot on `dpkg --audit` printing nothing.** An interrupted upgrade can leave a kernel installed with no initramfs and no driver build.
- **A mock tests your assumptions, not the platform.** Run a dry run against the real system before first use, and read what it exercised.
- **An SELinux boolean's name is not its scope.** Read which types it covers, then prove it with the call that failed.
- **Give a confined agent one labelled wrapper with fixed actions, not a wider policy.** Keep it out of folders the agent runs at every freeze.
- **A guest agent that answers ping is not a guest that is ready.** Retry the first real command after a start, and wait for what the job needs inside the guest.
- **A file descriptor held for a lock passes to every process started while it is open.** Close it for anything long-lived the script starts. `fuser -v` names the holder.
- **Keep the platform's error text in the log.** Two failures logged only an exit code because my own wrapper threw the message away.
- **LVM sizes a large thin pool's chunk to keep its metadata small.** High metadata use on a nearly empty pool can be fixed overhead. Read the chunk size and run `thin_metadata_size` before reading it as a pool near its limit.
- **Under a mutex, cutting several VMs' RAM lowers peak use by one VM's cut, not the sum.**
- **Intune's Linux encryption check counts dm-crypt only.** On Ubuntu, pick LVM with encryption, not ZFS with encryption.
- **Never put a shell prompt inside a command block.** In PowerShell, `PS C:\>` runs `Get-Process` and redirects to a file named after the next word.

## Host mail and backup filters

- **When mail goes silent, read the MTA log first.** Postfix logged the cause of every bounce in one line. Check the unit name before reading the journal.
- **Compare the resolver you use with a public one.** An empty answer through the gateway and a full one from a public resolver put the fault in the filter, not the domain.
- **A beta security filter can break one record type for some domains.** Test a new filtering setting against MX, TXT and HTTPS records before relying on it. An allowlist may not override it.
- **A home IP cannot deliver mail directly.** Residential ranges sit on a policy blocklist that does not expire. Use a provider's submission service.
- **Proxmox's Postfix has no SASL modules until `libsasl2-modules` is installed.**
- **A submission token belongs to one address.** Rewrite every sender on the host to it, not only Proxmox's own.
- **Tie the delivered copy to the log line.** A queue ID that matches a header in the received message proves which message arrived.
- **Prove a backup filter by what the next version holds.** The dialog and the saved setting both looked right while the filter matched nothing.

## Scheduled jobs, retirements and resolvers

- **A scheduled job needs a report it cannot skip.** Send it from an exit trap set before the lock and the first check.
- **A missed systemd timer fires straight after boot.** Put any delay in the service, and in a unit file write each `$` as `$$`. Prove the quoting with a throwaway unit that echoes the values.
- **Start a scheduled job's service by hand before enabling its timer.**
- **Let an automatic job delete only what it made, after it has succeeded.**
- **Lift a maintenance silence when the alerts it covers have cleared, not when the host is back.**
- **`ALERTS` holds pending alerts as well as firing ones.** Filter on `alertstate="firing"`.
- **Read the receiver's history for what was sent.** A subquery with a one-minute step missed most of it.
- **Before destroying a guest, grep every script for its ID.** Purge cleans pools and jobs, not scripts.
- **Build a one-off command from the job that already works.**
- **Stop a dead-man's switch's sender before pausing its check.** A ping resumes a paused check.
- **Read the host's resolver, not the setting you recorded.** After any renumber, read `/etc/resolv.conf` on every static host.
- **A second per-container DNS workaround means the host is wrong.**
- **After changing a probe's target, read `probe_success` for the new target.**
- **A container keeps the `resolv.conf` it started with.** Restart it after a host DNS change and read the file inside.
- **Ask for the NS records before querying a nameserver.** An empty answer from a server that is not authoritative proves nothing.
- **A test in the first second after a container starts proves nothing.** Wait for the service before reading a failure.
- **Treat a date-only value as a calendar day.** Read as UTC midnight, it lands a day early west of UTC.

## Teardowns, boot silences and DNS filters

- **At teardown, grep every script and job for the VMID.** Steps written before a new script existed will miss it.
- **Read a VM's disks on the day you archive it.** A two-week-old reading put an archive at a third of its real size.
- **Ask what lives on an unbacked disk that cannot be downloaded again.** Local game saves sat inside a 566G library.
- **Hold the destroy until the archive is read back.** Archive protected, read the log, destroy, test the archive, then free older copies.
- **Remove a tailnet alias and every grant that uses it in one save, and keep the other grants' numbers.**
- **Probe before and after deleting a firewall rule, with a control.**
- **Treat an unanswered query as unknown, never as zero.** A wait that reads a failed request as zero ends at the worst moment.
- **A unit that waits at boot needs a start timeout longer than its longest wait.** systemd runs the stop action only after a start that succeeded.
- **Keep a rollback away from the test it belongs to.** Hand it over under its own heading, only if needed.
- **After an interrupted test, read what it left behind.** One interrupted test left a seven-day silence over every host alert.
- **A device's compliance can depend on its DNS filter.** A security agent that cannot report leaves Intune nothing to read.
- **Read a filter log's colours from the vendor's legend.** In NextDNS green means allowed by the allowlist.
- **When a fix works, test the fix before crediting something else.** Remove the change, watch the fault return, put it back.

## GPUs, waits, test rigs and undos

- **Put the NVIDIA driver into a Linux guest before attaching the card.** The package installs without the hardware.
- **When a GPU does not come back from a reset, stop and power-cycle.** `setpci` reads `ffff` for a lost card and `10de` for a healthy NVIDIA one. Then test a shutdown, not only a start.
- **Check the distribution's packaged GPU driver before choosing the distribution.**
- **Name the event that ends a wait, and check that it can happen.** A DMARC move waited eleven weeks for reports that nothing could trigger.
- **Prove the disguise before trusting a negative test.** A user agent override that Entra ignores proves nothing.
- **A connector's cached token hides a new policy.** Reconnect to force a sign-in.
- **An undo must check its backup before it opens the live file.** `cat backup > live` truncates first, even when the backup is missing.
- **Never print an undo beside the commands to run.**
- **Missing rules look like good news.** With no rules, every alert resolves. After a Resolved, read the probe.
- **Record a file's hash before changing it.** It let a lost file be rebuilt exactly.
- **Drill an alert by breaking what the probe expects, with a timer that puts it back.**
- **Check where a listing ends before reading absence from it.**
- **Ping an address from the container before adding a ping tile.** A provider firewall can drop ICMP from a healthy node.

## Dead rules, empty tiles and restore tests

- **Run a new check over everything it applies to, on the day you learn it.** Fixing three dead rules and not checking the rest left seven more dead for sixteen days.
- **Compare every rule's metric names with the metrics Prometheus holds.** A rule that reads a missing metric never fires and never complains.
- **`for:` measures time only on a live reading.** A metric from a file rewritten now and then repeats its last value.
- **Prometheus prints label matchers in alphabetical order.** Compare parsed expressions, not text.
- **A Grafana tile with no data takes its lowest threshold's colour.** Map no data to grey with its own text.
- **`or vector(0)` invents a reading.** Use an expression that is empty when the source is gone.
- **Alertmanager sorts an alert into active or silenced only when it next handles its group.** Count the unsorted ones too.
- **A test on a copy beside a live app must allow for the time between them.**
- **A looser check needs cases that should fail.**
- **A backup is proved by an app that serves it, not by a file that opens.**

## Sign-in, secrets and rights

- **To learn who someone is, an ID token is enough.** It needs no client secret, so there is nothing to store or renew.
- **One sign-in does not need one cookie for the whole domain.** A ticket that is good once lets each app keep its own.
- **Test a new sign-in in a private window.** An old cookie still opens the page and proves nothing.
- **A page that sends no referrer sends `Origin: null` on its own forms.** An origin check refused the page's own sign-out button. A scripted test passed, and a real browser did not.
- **Before closing a way in, search your own scripts for it.** A script of mine still used two of the passwords I had just switched off.
- **Hide every box that stands beside a secret,** not only the secret's own.
- **Replace a secret that was seen.** New one first, test it, then delete the old one.
- **Prove a token's rights as an exact set.** A test that the allowed calls work says nothing about the rest.
- **Read the list of rights before calling one too wide.**

## Building and releasing small apps

- **A stand-in must refuse what the real system refuses.** Mine kept a search path and a home folder that the real `sudo` drops, and hid two faults.
- **Do not ship a fix on a cause that is not proved.** Read the guest's own log before the fix, not after it.
- **A feed that is connected may carry nothing.** Count at the place where the data is used.
- **Give every cache a limit in bytes on the day it is written.**
- **Slow the first time and quick the second: look at the swap file before the code.**
- **A queue for a slow service must not hold the app's workers.** Look at who waits, not only at what is slow.
- **Count what is kept, not what is going on.** A test that counted work in progress put a good version back.
- **A check that says no must say what it saw.**
- **An older installer that still works is the dangerous one.** It puts back what it carries.
- **Tests written from a spec cannot see the spec's mistake.** Run the build on real data.
- **An unknown device in a reading is a question, not a bug.**

## Messages, logs and what a test asks

- **Read the program's log before believing its message.** A sign-in page blamed the address, and the log named a missing signature.
- **A SAML answer can be signed in two places.** Compare the signing option on both sides.
- **Test what the consumer asks, not a question of your own.** A check by name passed while Prometheus asked by address and got nothing.
- **Compare what could be read before a change with what can be read after it.** That finds a silent source whatever caused it.
- **An alert on a metric is blind when the metric goes.** Give each source its own alert for no reading.
- **Two settings that only work together are one change,** forward and back.
- **An alert that lasts for days must outlive a restart.** `keep_firing_for` bridges the gap.
- **Name what a number counts.** "One message failed" sent me looking for a Telegram message that had never failed.
- **"Not read" is not "off".** A check has three answers: yes, no and not read.
- **Read the kernel's source before planning around netconsole.** It cannot use a card that belongs to a bridge.
- **Print the reason for a failed bind, and ask who holds the port.**
- **Read the machine beside the notes now and then.** One `uname -r` showed an upgrade I had not written down.

## Models, agents and force buttons

- **Answer on the old address before changing every caller.** One small translator took the place of several changes.
- **Set the bar before the second model runs.** Questions, marks and the pass rule come first.
- **Ask a model for something that is not there.** Only that question showed which one makes things up.
- **A fallback that hides the fault needs another proof.** Read the log of the part that should have answered.
- **An approval can belong to the runtime and not to the tool.** After a change of runtime, call every gated tool again and see it stopped.
- **Ask the program what a model may call, not the model.**
- **Ask what happens when the guard itself is missing.** The tool should need something that only the guard can give.
- **Read what a force button deletes before pressing it.** One emptied an index and then failed to fill it.
- **An answer from notes is as old as the index.**
- **Let plain code hold a model to its text.** A number or a quote that is not in the document is thrown away before I see it.
- **Give an app the right to write only where it must.** A read-only mount is a fact. A rule in the code is a promise.
- **Read a last archive to its end before destroying what it came from.**
