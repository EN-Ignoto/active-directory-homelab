# Active Directory Homelab: Windows Server 2025 on Fedora/KVM

I built a Windows Server 2025 domain controller in a virtual lab, configured its network, DNS and time source, and checked each change with command-line tools.

This is guided, AI-assisted personal lab work for a fictional company, Northstar Medical Group. It is not production or employment experience. The scenario was inspired by the TotalThreat community challenge.

## Business purpose

Northstar Medical Group needs one place to manage staff accounts, computers and access. This project builds the base for that: a domain controller that provides sign-in and internal DNS.

## Status

| Part | Status |
| --- | --- |
| Domain controller, DNS and time source | Completed |
| Follow-up health checks and event log review | In Progress |
| Organizational units, users and security groups | Planned |
| Windows 11 client and domain join | Planned |
| Group Policy | Planned |

**Technologies:** Windows Server 2025, Active Directory Domain Services, DNS, PowerShell, Fedora Linux, KVM/QEMU, libvirt

## Architecture

```mermaid
flowchart TD
  Internet[Internet]
  Host["Fedora host, KVM/libvirt<br>NAT gateway and DNS forwarder<br>192.168.122.1"]
  DC["DC01, Windows Server 2025<br>AD DS and DNS<br>192.168.122.10"]
  Client["Windows 11 client<br>planned"]
  Internet --- Host
  Host --- DC
  Host -. planned .- Client
```

| Item | Value |
| --- | --- |
| Virtual machine | 4 vCPUs, 8 GiB RAM, 80 GiB disk, UEFI |
| Operating system | Windows Server 2025 Standard Evaluation (Desktop Experience) |
| Forest and domain | `nmg.test` (NetBIOS name `NMG`) |
| Server address | `192.168.122.10/24`, static |
| DHCP pool | `192.168.122.100` to `192.168.122.254`, served by libvirt |
| DNS forwarder | `192.168.122.1` |
| Time source | `time.windows.com` |

## What I configured

1. Installed Windows Server 2025 in a KVM virtual machine.
2. Backed up the virtual network definition, then reduced the DHCP pool to leave room for static addresses.
3. Gave DC01 a static IPv4 address.
4. Took a powered-off snapshot before installing Active Directory. I have not tested restoring it.
5. Installed AD DS and promoted DC01 as the first domain controller in a new forest.
6. Created a reverse lookup zone and a PTR record for DC01.
7. Set an external time source on DC01, which holds the PDC Emulator role.

### Why the server has a static address and its own DNS

DC01 has a static address because it also acts as the DNS server for domain computers on the network. Those computers use DNS to find services and servers on the domain, and they store the DNS server's IP address. If DC01's address changed, they would keep asking the old one and could fail to find the domain.

Active Directory needs DNS to find domain controllers and their services. DC01 runs its own DNS because it is the only server in this lab and it holds the SRV records for `nmg.test`. The Fedora host's DNS can find public names, but it does not hold those records.

### Why time synchronization matters in a domain

Time synchronization matters in a domain mainly for authentication. Kerberos, the authentication protocol, allows a time difference of 5 minutes by default. If a domain computer's clock is further off than that, Kerberos sign-in can fail even when the username and password are right.

This limit protects against replay attacks, where an attacker captures a valid sign-in message and sends it again later. An old timestamp helps the server reject the copy.

## Verification

| Check | Command | Result |
| --- | --- | --- |
| Domain exists | `Get-ADDomain` | Returned `nmg.test` with DC01 as PDC Emulator |
| Host lookup | `nslookup dc01.nmg.test` | `192.168.122.10` |
| LDAP service record | `nslookup -type=SRV _ldap._tcp.dc._msdcs.nmg.test` | `dc01.nmg.test`, port 389 |
| Reverse lookup | `nslookup 192.168.122.10 192.168.122.10` | `dc01.nmg.test` |
| External lookup | `nslookup microsoft.com 192.168.122.10` | Addresses returned |
| Basic DNS health | `dcdiag /test:DNS /DnsBasic` | Passed |
| General DC health | `dcdiag` | Displayed tests passed except SystemLog (see open issues) |
| Time source | `w32tm /query /status` | Synchronized with `time.windows.com` |

## Troubleshooting

### Virtual machine setup failed because libvirt sockets were missing

I diagnosed and fixed this one independently.

- **Symptom:** the setup wizard could not use storage, and later could not find a virtual network.
- **Evidence:** `systemctl status` showed `virtstoraged.socket` and `virtnetworkd.socket` enabled but inactive.
- **Fix:** started each socket with `sudo systemctl start`.
- **Verification:** each socket showed `active (listening)`, and retrying the setup got past each error.

**Enabled** means the unit is set to start automatically at boot. **Active** means it is running at that moment, so a unit can be enabled but not active. The error message named the missing socket, so I checked that unit with `systemctl status`. Once a socket is active, it listens and starts its service when something connects.

### DNS lookups showed an unknown server name

- **Before:** an external lookup through DC01 returned addresses, but showed `Server: Unknown` and a timeout.
- **Change:** created the reverse zone and DC01's PTR record.
- **After:** the server name appeared and the timeout did not.

The PTR record explains `Server: Unknown`. `nslookup` looks up the name of the DNS server it is using, and until I added the record, DNS had no name for `192.168.122.10`. It does not prove what caused the timeout. The timeout was gone in the later lookup, but I did not test it separately, so I list it as an open issue.

## Open issues

- **Disk retry warnings (Event 153):** Windows logged five disk retries. The SSD's SMART check passed and the host's current boot log showed no disk failure. The cause is unknown.
- **DNS timeout:** it did not appear in the later lookup. The cause was never established.
- **Other SystemLog warnings:** startup DNS timeouts, WinRM SPN registration and DCOM warnings have not been investigated.
- **Checks not yet recorded:** SYSVOL and NETLOGON shares, and Kerberos SRV records.
- **Recovery:** the snapshot is on the same physical disk as the server. An independent backup and a test restore are still to do.

## Lessons learned

- **Plan time for problems.** Setting up a server takes longer than the main steps suggest, because you run into problems you didn't know existed and have to solve them along the way.
- **Document while working.** Writing notes took a large share of the time, but it taught me what I had done. If a problem comes back, I can follow my own notes to solve it.
- **Commands take practice.** Learning what Linux and Windows commands do, not just typing them, took most of my time, and I'm still working on it.

## Skills practiced

- Deploying Windows Server, AD DS and DNS
- IPv4 addressing, DHCP ranges and name resolution
- Checking a server with PowerShell and command-line tools
- Troubleshooting Linux services with `systemctl`
- Backing up a configuration before changing it, and separating evidence from assumptions

## References

- [Install Active Directory Domain Services](https://learn.microsoft.com/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-)
- [DNS client settings for domain controllers](https://learn.microsoft.com/troubleshoot/windows-server/networking/best-practices-for-dns-client-settings)
- [DCDiag](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dcdiag)
- [Windows Time service tools](https://learn.microsoft.com/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings)
- [libvirt network configuration](https://libvirt.org/formatnetwork.html)
