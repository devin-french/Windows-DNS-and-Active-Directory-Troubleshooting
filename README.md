# Windows 11 DNS and Active Directory Troubleshooting

## Project overview

This hands-on IT Help Desk homelab demonstrates how to isolate and resolve a DNS configuration issue affecting Active Directory domain connectivity. I established a working baseline, deliberately configured an external DNS resolver on a domain-joined Windows client, investigated failed domain service discovery, restored internal DNS, and verified domain connectivity and access to a Finance network share.

This project was completed in a personal Microsoft Azure lab, not a production environment. No ticketing system was required.

## Environment and tools

| Component | Purpose |
| --- | --- |
| Microsoft Azure | Hosts the virtual machines |
| DC-1 | Windows Server domain controller, AD DS, DNS and file sharing |
| Client-1 | Domain-joined Windows 11 workstation |
| Active Directory Users and Computers | Domain and user administration |
| PowerShell and Command Prompt | Network diagnostics and verification |
| File Explorer | SMB share and document access testing |

## Lab architecture

```mermaid
flowchart LR
    A[Client-1] -->|Internal DNS and AD discovery| B[DC-1]
    A -->|SMB TCP 445| C[Finance share on DC-1]
    A -.->|Simulated incorrect DNS| D[Public DNS resolver]
```

## Objectives

- Establish a healthy domain and network baseline.
- Diagnose failed DNS SRV record resolution.
- Distinguish DNS discovery problems from TCP connectivity failures.
- Restore the internal DNS configuration and verify the computer secure channel.
- Confirm end-user access to a shared document.

## Technical walkthrough

### 01. Verify domain controller baseline

On DC-1, I reviewed IP configuration and Active Directory domain information using `ipconfig /all` and `Get-ADDomain`.

![Verify domain controller baseline](screenshots/01-dc1-network-and-active-directory-baseline.png)

---

### 02. Verify DNS service

I used `Get-Service DNS` to confirm the DNS Server service was running.

![Verify DNS service](screenshots/02-dc1-dns-service-running.png)

---

### 03. Confirm baseline Finance access

On Client-1, I verified that the Finance share and its test document could be opened before introducing the fault.

![Confirm baseline Finance access](screenshots/03-client-finance-file-access-baseline.png)

---

### 04. Test the computer secure channel

`Test-ComputerSecureChannel -Verbose` returned `True`, establishing a healthy baseline.

![Test the computer secure channel](screenshots/04-client-domain-secure-channel-healthy.png)

---

### 05. Inspect domain controller IPv4 settings

I reviewed the IPv4 DNS configuration on DC-1, including its loopback DNS setting.

![Inspect domain controller IPv4 settings](screenshots/05-dc1-ipv4-dns-settings.png)

---

### 06. Recheck domain controller DNS settings

I captured a second view of the domain controller DNS configuration before changing the client.

![Recheck domain controller DNS settings](screenshots/06-dc1-ipv4-dns-settings-recheck.png)

---

### 07. Record client DNS configuration

I used `Get-DnsClientServerAddress -AddressFamily IPv4` to identify the internal DNS server configured on Client-1.

![Record client DNS configuration](screenshots/07-client-dns-server-baseline.png)

---

### 08. Simulate incorrect client DNS

I changed the client Ethernet adapter to a public DNS resolver using `Set-DnsClientServerAddress`. This simulated an incorrect DNS configuration on a domain-joined workstation.

![Simulate incorrect client DNS](screenshots/08-client-dns-changed-to-public-resolver.png)

---

### 09. Investigate failed domain discovery

After flushing the DNS cache, I used `nslookup` to query the domain and its LDAP SRV record. The public resolver did not return the internal AD service record. I also initiated an SMB connectivity test.

![Investigate failed domain discovery](screenshots/09-dns-srv-lookup-failure-and-smb-test.png)

---

### 10. Isolate TCP connectivity

`Test-NetConnection` to the domain controller on TCP port 445 returned `TcpTestSucceeded: True`. This showed that the SMB port was reachable despite the DNS discovery issue; it did not by itself prove that authentication or share permissions worked.

![Isolate TCP connectivity](screenshots/10-smb-port-445-connectivity-confirmed.png)

---

### 11. Restore internal DNS

I changed the client DNS server back to the domain controller address.

![Restore internal DNS](screenshots/11-restore-client-domain-controller-dns.png)

---

### 12. Retest DNS and secure channel

After flushing the DNS cache, the internal LDAP SRV lookup succeeded. However, the initial secure channel test still returned `False`, so further verification was necessary.

![Retest DNS and secure channel](screenshots/12-dns-srv-resolution-restored-secure-channel-fails.png)

---

### 13. Rediscover the domain controller

I forced domain controller rediscovery with `nltest`, restarted the Netlogon service, and repeated `Test-ComputerSecureChannel -Verbose`. The result returned `True`.

![Rediscover the domain controller](screenshots/13-domain-controller-rediscovery-and-secure-channel-verified.png)

---

### 14. Verify Finance share access

I checked the signed-in user, internal DNS resolution and SMB connectivity by hostname, then opened the Finance share in File Explorer.

![Verify Finance share access](screenshots/14-finance-share-access-restored.png)

---

### 15. Verify document access

I opened the Finance test document successfully, confirming read access from the client after remediation. This test does not establish write permissions.

![Verify document access](screenshots/15-finance-document-opened-successfully.png)

---

## Root cause and resolution

The simulated fault was the client using a public DNS resolver rather than the internal Active Directory DNS server. The external resolver could not locate the internal LDAP SRV record required for domain controller discovery. TCP port 445 remained reachable, narrowing the investigation away from a simple SMB transport failure.

Restoring internal DNS and flushing the resolver cache recovered SRV resolution. Domain controller rediscovery and a Netlogon restart were followed by a successful secure channel test. The Finance share and its test document were then accessible.

## Verification results

| Test | Observed result |
| --- | --- |
| DNS Server service | Running |
| LDAP SRV lookup with public DNS | Failed |
| TCP 445 connectivity by IP | Successful |
| LDAP SRV lookup after DNS restoration | Successful |
| Initial secure channel retest | False |
| Final secure channel retest | True |
| Finance share access | Successful |
| Finance test document read access | Successful |

## Diagnostic command reference

The following examples use placeholders for environment-specific values. Run configuration changes only in an authorized test environment.

```powershell
ipconfig /all
Get-ADDomain                       # On DC-1
Get-Service DNS                    # On DC-1
Get-DnsClientServerAddress -AddressFamily IPv4
nslookup <domain>
nslookup -type=SRV _ldap._tcp.dc._msdcs.<domain>
Test-NetConnection <dc-ip> -Port 445
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses "<internal-dns-ip>"
ipconfig /flushdns
Test-ComputerSecureChannel -Verbose
nltest /dsgetdc:<domain> /force
Restart-Service Netlogon
Test-ComputerSecureChannel -Verbose
whoami
Test-NetConnection <dc-hostname> -Port 445
```

## Skills demonstrated

Windows 11 desktop support · Active Directory · DNS troubleshooting · TCP/IP · PowerShell · SMB connectivity · Domain controller discovery · Secure channel verification · Root cause analysis · Technical documentation · Microsoft Azure

## Key takeaway

Successful TCP connectivity does not guarantee that Active Directory service discovery or authentication is healthy. A structured troubleshooting process should verify DNS, domain connectivity and actual end-user resource access separately.
