# PsExec 2.44 Download for Windows 11 (x64)

![version](https://img.shields.io/badge/version-2.44-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20%7C%20Server-0078D4) ![installer](https://img.shields.io/badge/installer-4.9_MB-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## Overview

PsExec is a Sysinternals command-line tool that runs processes on remote Windows machines over SMB, without installing an agent on the target.

<p align="center">
  <a href="https://download.sysinternals.com/files/PSTools.zip" rel="nofollow">
    <img src="https://img.shields.io/badge/DOWNLOAD-PsExec_2.44_%C2%B7_4.9_MB-00C853?style=for-the-badge&logo=windows&logoColor=white" alt="Download PsExec">
  </a>
</p>

| | |
|---|---|
| **Version** | 2.44 |
| **OS** | Windows 11, Windows 10, Windows Server 2016+ |
| **License** | Free (Microsoft Sysinternals EULA) |
| **Size** | 4.9 MB |
| **SHA-256** | published in the release assets (`SHA256SUMS.txt`) |

## Key Features

PsExec opens a temporary service on the remote machine, starts the requested program inside it, and removes the service when the command finishes. The target needs file and printer sharing, an administrative share, and an account with local administrator rights. Nothing is preinstalled.

The basic form is short:

```cmd
psexec \\workstation01 cmd.exe
```

That opens an interactive shell on the remote host. Add `-s` to run as the local SYSTEM account, `-i` to show the window on a user's desktop, `-d` to return immediately without waiting, and `-c` to copy the program to the target before it runs. `-u` and `-p` supply alternate credentials, while `@file` reads a machine list from disk.

`PsExec64.exe` is the 64-bit build; `PsExec.exe` remains for 32-bit systems. Both ship inside the PsTools archive together with the rest of the suite. The archive is signed, and Windows shows the publisher on the properties page.

Two limits matter in practice. First, the tool talks SMB, so port 445 and the ADMIN$ share must be reachable; a host firewall that blocks either stops the connection before PsExec reports anything useful. Second, remote UAC filtering strips the token of a local account over the network, which produces "Access is denied" even when the account is in the Administrators group. A domain account or the `LocalAccountTokenFilterPolicy` registry value changes that behaviour.

The temporary service is why the tool leaves traces. Windows records service creation in the System log, and some endpoint agents alert on the service name itself. A run that ends cleanly removes the service; a run that is interrupted can leave `PSEXESVC` behind, which is the first thing to check when a later connection fails with a service conflict.

For repeatable administration, PsExec is a blunt instrument compared with WinRM or an SSH server. It earns its place in mixed estates where older systems have no WinRM listener, and in one-off recovery work where installing an agent is not an option.

## Works with

| | |
|---|---|
| OS | Windows 11, Windows 10, Windows Server 2016 and newer |
| Architecture | x64 and x86 binaries in one archive |
| Disk | under 10 MB unpacked |
| Network | TCP 445 to the target, ADMIN$ share enabled |
| Rights | Local administrator on the target; domain credentials for a domain |
| Dependencies | None; the archive is portable |

## Install

There is nothing to install. The archive holds standalone executables:

1. Download `PSTools.zip`.
2. Extract it to a folder that is on `PATH`, for example `C:\Tools\PsTools`.
3. Open a new command prompt and run `psexec` to print the usage block.

The first run asks for the licence acceptance. Add `-accepteula` to record it without a prompt, which is what deployment scripts do.

## Silent install

Deployment is a file copy, so the silent route is a script rather than an installer:

```powershell
Expand-Archive .\PSTools.zip -DestinationPath C:\Tools\PsTools -Force
$env:Path += ";C:\Tools\PsTools"
psexec -accepteula \\workstation01 hostname
```

For a domain rollout, distribute the extracted folder with a Group Policy file preference or an Intune Win32 package. Keep the archive version pinned: replacing binaries under a running script produces version skew that is hard to diagnose later.

## Verify the download

`SHA256SUMS.txt` sits next to the archive in the release. Compare it before extracting:

```powershell
Get-FileHash .\PSTools.zip -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

The hash must match the published line. The executables inside are signed by Microsoft; after extraction, `Get-AuthenticodeSignature .\PsExec64.exe` should return `Valid`. A mismatch on either check means the file should be discarded.

## Troubleshooting

**"Couldn't access workstation01".** SMB is blocked or the ADMIN$ share is missing. Test with `net use \\workstation01\ADMIN$` from the same account.

**"Access is denied" with a local admin account.** Remote UAC filtering is active. Use a domain account, or set `LocalAccountTokenFilterPolicy` to 1 on the target and reboot.

**The window does not appear on the remote desktop.** Add `-i` and, on multi-session systems, the session number: `-i 2`.

**Antivirus quarantines the file.** PsExec creates a service and executes code remotely, which matches the behaviour of several attack tools. Restore it from quarantine through policy and keep the archive on a management share.

**A service named PSEXESVC remains on the target.** The remote service did not unload cleanly. Delete it with `sc delete PSEXESVC` on the target after confirming no session is active.

## FAQ

**Is PsExec free?** Yes. The Sysinternals licence covers personal and internal business use at no cost.

**Does it need an agent on the remote machine?** No. A temporary service is created and removed for each run.

**Why do security tools flag it?** The same mechanism that makes it useful for administration is used by attackers, so signatures treat it as a remote execution tool.

**Can it run as SYSTEM?** Yes, with `-s`. The process then runs under the local system account on the target.

Extract the archive, run `psexec -accepteula \\host cmd`, and the remote prompt appears in the current window.
