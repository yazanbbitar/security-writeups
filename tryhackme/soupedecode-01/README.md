# SoupeDeCode 01 — TryHackMe

A boot-to-root Active Directory machine: go from zero access to full control of a domain controller using only normal Windows and Kerberos features. No exploit or CVE is used — every step abuses a feature or a weak setting, which is what makes it worth studying.

| | |
|---|---|
| **Platform** | TryHackMe |
| **Target** | `DC01.SOUPEDECODE.LOCAL` |
| **Type** | Boot-to-root, Active Directory |
| **Skills** | SMB enum, RID brute force, password spraying, Kerberoasting, Pass-the-Hash |

> Flags, cracked passwords and NTLM hashes are redacted in the screenshots. The commands and method are all here — the answers are not.

## Attack chain

```
Anonymous SMB → guest login → RID brute force (usernames)
   → password spray → valid domain user
   → Kerberoast → crack service account
   → loot backup share (computer-account hashes)
   → Pass-the-Hash → Domain Admin
```

Each stage is only possible because of the one before it. That progression is the real lesson of the box.

## 1. Recon

![Nmap scan](01-nmap-scan.png)

A full port scan shows Kerberos (88), LDAP (389), DNS (53) and SMB (445) — together these mean the host is a **domain controller**, not just a server. The scan also gives up the domain name `SOUPEDECODE.LOCAL` and hostname `DC01`. A DC holds the password hashes for every account in the domain, so owning it owns everything.

## 2. Anonymous SMB enumeration

![Anonymous SMB share listing](02-smb-shares-anonymous.png)

Before trying any login, I check what the server gives a stranger. SMB lists its shares with no password. Two stand out: a **backup** share and the **Users** share. A "backup" share on a DC often holds something it shouldn't.

## 3. Guest account is enabled

![enum4linux showing guest enabled](03-enum4linux-guest-enabled.png)

`enum4linux` confirms the **Guest account is enabled**. Guest is off by default in modern Windows, so this is a deliberate misconfiguration — and it's the one that unlocks the rest.

## 4. Logging in as guest

![SMB guest login](04-smb-guest-login.png)

Guest logs into SMB with no password. Low access on its own, but enough to talk to the domain and ask it questions — which is the next step.

## 5. RID brute force — building a user list

![RID brute force](05-rid-brute-force-users.png)

Every AD account has a RID (a sequential ID number). Using the guest session I walk the RIDs and pull back **1069 real usernames**. I now know *who* exists in the domain, without any password yet.

## 6. Password spraying

![Kerbrute password spray](06-kerbrute-password-spray.png)

Instead of guessing many passwords against one user (which locks accounts), spraying tries **one weak password against all 1069 users**. Here the username-as-password guess lands a valid account. One real foothold in the domain.

## 7. User flag

![User flag](07-user-flag.png)

With valid credentials I read the Users share and grab the user flag. (Value redacted.)

## 8. Kerberoasting

![Kerberoast TGS hashes](08-kerberoast-tgs-hashes.png)

Any authenticated user can request Kerberos service tickets for service accounts, and those tickets are encrypted with the service account's password hash. I request tickets for 5 service accounts — now I can try to crack them offline, with no noise on the network.

## 9. Cracking the service account

![Hashcat crack](09-hashcat-crack.png)

Hashcat breaks one of the service-account passwords against a wordlist. (Value redacted.) Service accounts often have old, weak passwords that never expire — exactly why Kerberoasting works so well.

## 10. Looting the backup share

![NTLM hash dump](10-ntlm-hash-dump.png)

The cracked account can reach the **backup** share from step 2. Inside is a file holding **NTLM hashes of computer accounts**. (Blurred.) This is the payoff for noticing that share early.

## 11. Pass-the-Hash

![Pass-the-Hash spray](11-pass-the-hash-spray.png)

With NTLM hashes you don't need the plaintext — Windows auth accepts the hash itself. I spray the computer-account hashes until one authenticates to the DC.

## 12. Domain controller access

![Evil-WinRM root flag](12-evilwinrm-root-flag.png)

`evil-winrm` logs in with the working hash and drops a shell on the DC, where I read the root flag. (Hash and flag redacted.) Full domain compromise.

## How a defender would catch this

The same chain leaves a clear trail in Windows logs — this is the SOC side of the box:

- **RID brute force / enumeration** → floods of logon events from the guest account
- **Password spray** → many `4625` (failed logon) across many users, then one `4624` (success) — a classic spray signature
- **Kerberoasting** → event `4769` (Kerberos service ticket requested), especially with weak RC4 encryption, for many service accounts in a short window
- **Pass-the-Hash** → `4624` logon **type 3** with NTLM where Kerberos is expected

**Fixes:** disable the Guest account, give service accounts long random passwords (or use managed service accounts), and never store credential files on a readable share.

---

*Practice machine on TryHackMe. Posted for learning; sensitive values redacted.*
