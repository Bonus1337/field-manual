---
id: osint-2026-lab
title: "OSINT Lab - Environment Isolation, OPSEC and Evidence Protection"
team: red-blue
domain: osint
section: fundamentals
type: knowledge
angle: mental-model
sourceTrack: narzedziownik-osint
tags:
  [
    "osint",
    "opsec",
    "fingerprinting",
    "browser-fingerprinting",
    "browser-profiles",
    "virtualization",
    "virtualbox",
    "vmware",
    "wsl",
    "network-isolation",
    "snapshots",
    "vm-cloning",
    "digital-evidence",
    "metadata",
    "metadata-removal",
    "exiftool",
    "mat2",
    "sha256",
    "hashing",
    "file-integrity",
    "keepassxc",
    "veracrypt",
    "encryption",
    "vpn",
    "tor",
    "canarytokens",
    "threat-modeling",
    "web-archiving",
    "singlefile",
    "archivebox",
    "wayback-machine",
    "sandboxing",
    "osint-lab",
  ]
difficulty: beginner
shortDescription: "How to build an isolated OSINT environment, limit information exposure, handle research materials safely and preserve evidence integrity."
updatedAt: "2026-12-04"
---

# OSINT Lab - Environment Isolation, OPSEC and Evidence Protection

## Why I write this note

Imagine I am investigating a suspicious email. I download its attachment, open the website linked in the message, inspect the document's metadata and save my findings. I do all of this on the same computer where I keep my personal email, saved passwords and access to work documents.

From an analyst's perspective, I have collected material. From a security perspective, I have just connected a potentially dangerous source to my entire working environment.

Even opening an ordinary website can expose information about my browser. A document may reference an external resource, and copying a file without recording its origin can make it difficult to reconstruct my findings later.

I want to build an environment where a mistake does not automatically expose my private data, and closing an investigation does not require cleaning up my entire computer.

**My mental model: an OSINT lab should protect the analyst, their environment and the evidence. It is not a tool that guarantees anonymity.**

---

# Threat modeling - before choosing tools

In this context, OPSEC (Operations Security) means consciously controlling the information exposed during my work. Before creating a virtual machine, I identify the data and resources I want to protect.

| Asset | Example threat | Protection mechanism |
| --- | --- | --- |
| Analyst's private identity | Correlation of sessions, accounts and browser data | Separation of working environments |
| Host and private files | Malware, access through shared folders | VM isolation, restricted integration |
| Evidence | Accidental modification or deletion | Original, working copy, SHA-256 |
| Case confidentiality | Metadata or query leakage | Data flow control, encryption |
| Information about document access | Canarytoken or external resource | Offline analysis |

A canarytoken is a marker whose use can trigger a notification. For example, a document referencing an external resource may reveal when it was opened. This does not necessarily mean malicious code was executed.

I therefore distinguish three problems: who can observe my actions, what the downloaded material can access, and whether I can later demonstrate the integrity of my findings.

---

# Fingerprinting - deleting cookies does not remove every trace

Browsers expose a variety of information that websites need to function properly. Combining these characteristics can make it possible to recognize an environment even without a logged-in account.

| Characteristic | What it describes |
| --- | --- |
| User-Agent | Browser family and system information |
| Language and time zone | Regional settings |
| Resolution and color depth | Display characteristics |
| Fonts | Resources available in the environment |
| Canvas and WebGL | Graphics rendering characteristics |
| Audio | Audio processing characteristics |
| Extensions | Potentially observable changes in browser behavior |
| IP address | Network exit point, separate from the browser fingerprint |

A fingerprint is not a definitive identifier of a particular person. It may change, and many people may have similar configurations. Nevertheless, correlating several characteristics can link sessions with a certain degree of probability.

Incognito mode limits the local persistence of some data, but it does not automatically hide my IP address or device characteristics from the website I visit. A VPN changes the network exit point, but does not remove the browser fingerprint by itself.

## Privacy protection mechanisms

Firefox provides the `privacy.resistFingerprinting` setting in `about:config`. Tor Browser uses mechanisms designed to reduce differences between users. Neither solution guarantees that an environment cannot be recognized.

Cover Your Tracks, AmIUnique and BrowserLeaks can help me understand what information my own browser exposes. I use a test environment, remembering that the testing service also receives browser data. I do not install random extensions simply because they claim to protect privacy.

---

# Browser profiles - separating application data

| What a separate profile isolates | What a profile alone does not isolate |
| --- | --- |
| Cookies and sessions | IP address |
| Logged-in accounts | Hardware and operating system |
| History and bookmarks | Files accessible to the operating system |
| Settings and extensions | Other applications on the host |

In Firefox, I open `about:profiles`, create a new profile, for example `case-A`, and launch it in a separate window. A different theme helps me recognize which profile I am working in.

Example of launching a profile from the terminal, provided Firefox is available in PATH:

```bash
firefox -P case-A -no-remote
```

The Multi-Account Containers extension can further separate session contexts within a single profile. A browser container, however, is neither an operating system container nor a virtual machine.

**A profile organizes my work. A VM restricts access to the rest of my environment. These are two different layers of protection.**

---

# Virtualization - where the trust boundary lies

A virtual machine (VM) has its own operating system and virtual resources: CPU, memory, storage and network adapter. The hypervisor manages these resources and guest isolation.

| Hypervisor type | Characteristics | Examples |
| --- | --- | --- |
| Type 1 | Virtualization layer running directly on hardware or integrated into the kernel | ESXi, Hyper-V, KVM |
| Type 2 | Virtualization running within a host operating system environment | VirtualBox, VMware Workstation |

This classification is simplified, especially for KVM and solutions that use virtualization mechanisms provided by the host operating system. For my lab, configuring access boundaries matters more than the hypervisor type label itself.

## Windows and macOS

| Platform | Solution | Notes |
| --- | --- | --- |
| Windows | VMware Workstation | Traditional desktop VM environment |
| Windows | VirtualBox | Flexible network and snapshot configuration |
| Windows | Hyper-V | Available in eligible Windows editions |
| macOS | VMware Fusion | Virtualization with CPU architecture considerations |
| macOS | VirtualBox | Guest support depends on architecture and version |
| macOS | UTM | ARM virtualization and emulation of other architectures |
| macOS | Parallels Desktop | Commercial alternative |

On Apple Silicon, I choose ARM64 images, such as Debian or Ubuntu arm64. An x86-64 image requires emulation if the chosen tool supports it. Emulation can be considerably slower than native virtualization. On an Intel Mac, an x86-64 image remains the typical choice.

I do not tie my lab architecture to a particular product version or price. Licensing terms, features and cloning availability may change.

## What weakens isolation

| Integration | Risk |
| --- | --- |
| Shared Clipboard | Transfer of content between host and guest |
| Drag and Drop | Uncontrolled file transfers |
| Shared Folders | Guest access to host data |
| Guest Additions / VMware Tools | Additional components and attack surface |
| Network | Potential communication with the host, LAN or internet |
| VM escape | Exploitation of a vulnerability that allows crossing the VM boundary |

I disable unnecessary integrations and keep the hypervisor updated. Running a file inside a VM does not, by itself, guarantee host safety. Applications and malware may also recognize that they are running inside a virtual machine.

---

# WSL 2 - convenient Linux, but not an environment for risky files

WSL 2 allows me to run a Linux environment on Windows using virtualization. It is useful for local data processing, scripts and CLI tools.

```powershell
wsl --install
wsl --list --online
wsl --install -d Debian
wsl -l -v
wsl --update
```

Installation requires a compatible Windows version and enabled hardware virtualization. A restart may be necessary after the initial installation. The `wsl -l -v` command lets me verify whether a distribution uses WSL 2.

## Exporting and importing an environment

```powershell
wsl --export Debian base.tar
wsl --import case-A C:\wsl\case-A base.tar --version 2
```

An export gives me a copy of the distribution's filesystem that I can use as a starting point for another environment. It is not a snapshot of a running machine containing its complete memory state.

```powershell
wsl --unregister case-A
```

`--unregister` deletes the distribution along with its data. I preserve any required material before running this command.

## Restricting Windows integration

In its default configuration, WSL may expose Windows drives through `/mnt/c`, execute host programs and use network and GUI integration.

Example `/etc/wsl.conf` file:

```ini
[automount]
enabled=false

[interop]
enabled=false
appendWindowsPath=false
```

Then, in PowerShell:

```powershell
wsl --shutdown
```

These settings restrict some integrations, but they do not turn WSL into an independent malware analysis lab. I analyze unknown, potentially dangerous files in a dedicated VM with appropriately restricted communication.

---

# Lab architecture

```text
HOST - private environment
  |
  +-- HYPERVISOR
       |
       +-- Base VM
       |    clean system, tools, snapshot
       |    no work on case materials
       |
       +-- Working VM (clone)
       |    open-source research and documentation
       |    controlled network connection
       |
       +-- VM for risky materials
            no shared folders or clipboard
            network disconnected by default
            disposable environment
```

The base VM is my reference point. I update the system, install trusted tools and save a clean state. I do not store case materials or active user sessions inside it.

The working clone is used for ordinary research. Risky materials go into a separate environment. I do not transfer a suspicious file directly from the VM into my private documents folder.

## Snapshots, clones and backups

| Mechanism | Purpose | Limitation |
| --- | --- | --- |
| Snapshot | Restore a saved VM state | Depends on VM files and does not replace a backup |
| Full clone | Independent copy of a VM | Requires more disk space |
| Linked clone | Copy that uses the base disk | Depends on the original environment |
| Backup | Recover data after losing the environment | Requires separate storage and verification |

If I revert a snapshot after completing an investigation, I may also lose my findings. I preserve the necessary evidence and notes first. For longer investigations, I prefer full clones.

---

# VM networking - NAT does not mean complete isolation

| Mode | Communication | Use case |
| --- | --- | --- |
| NAT | Guest accesses the network through address translation | Ordinary web browsing |
| Bridged | Guest operates as a device on the LAN | Tasks requiring direct local communication |
| Host-only | Guest communicates with the host and potentially other VMs on that network | Controlled local communication |
| Internal | Communication between VMs on a dedicated network | Closed multi-machine exercises |
| Disconnected adapter | No communication through that adapter | Local analysis of unknown files |

Mode names and implementation details depend on the hypervisor. NAT typically restricts unsolicited inbound connections, but it does not prevent the guest from initiating connections to the local network. Host-only networking does not completely separate the guest from the host.

A VPN running on the host and a VPN running inside the guest have different scopes. Routing, DNS and client configuration determine which traffic actually passes through the tunnel. I do not assume that an active VPN icon proves that all traffic is tunneled.

For file analysis exercises that do not require internet access, the simplest boundary is to disconnect all VM network adapters and disable other integration channels.

---

# Building my own lab

## VirtualBox

1. I create a VM using a Linux installation image appropriate for the CPU architecture. As a starting point, I allocate 4 GB of RAM and 40 GB of disk space.
2. I configure NAT for system updates and tool installation.
3. In General / Advanced settings, I disable Shared Clipboard and Drag and Drop.
4. In Shared Folders, I remove unnecessary shares.
5. I update the system and restrict unnecessary services.
6. I create a snapshot named `clean`.
7. I create a full clone and verify integration and network settings before starting work.

## VMware Workstation / Fusion

I create a VM from an ISO image, allocate resources, configure the Network Adapter and disable copying, dragging and shared folders in the guest isolation options. I then save a clean snapshot and prepare an independent working copy if the version I use supports full cloning.

Option names and availability may differ between products and releases. I do not treat menu paths as universal.

---

# Tools - each one has a specific role

| Task | Tools |
| --- | --- |
| Reading metadata | ExifTool |
| Cleaning copies | MAT2 |
| Integrity verification | sha256sum, hashdeep, Get-FileHash |
| Web archiving | SingleFile, ArchiveBox, Wayback Machine |
| Notes | Obsidian, CherryTree, Joplin |
| Screenshots | Flameshot, Greenshot, built-in system tools |
| Password storage | KeePassXC |
| Material encryption | VeraCrypt, Cryptomator |
| Connection control | WireGuard, OpenVPN, Tor Browser |

I do not install every tool on the list. I choose the smallest set that allows me to collect material, document its origin, analyze it and preserve the results.

---

# Metadata - inspection and preparing copies for sharing

## ExifTool

```bash
exiftool photo.jpg
exiftool -gps:all photo.jpg
exiftool -r -csv directory > meta.csv
```

The first command reads metadata, the second restricts the output to the GPS group, and the third exports metadata from a directory to CSV. Metadata may contain dates, device information, coordinates or application data. The presence of these fields does not automatically prove that their values are accurate.

If I prepare a JPEG copy for publication:

```bash
cp photo.jpg copy.jpg
exiftool -all= copy.jpg
exiftool copy.jpg
```

ExifTool may retain a backup named `copy.jpg_original`. I do not share it alongside the cleaned file. Removing tags does not remove information visible in the image itself or every possible trace in other file formats.

## MAT2

```bash
mat2 --show file.pdf
mat2 file.pdf
mat2 --show file.cleaned.pdf
```

MAT2 creates a cleaned version of a supported file. I compare its appearance and metadata with the original. The cleaned copy is a derivative of the material, not a replacement for the original evidence.

**The original preserves the evidence. The working copy is used for analysis. The cleaned copy is used for sharing.**

---

# Hashing - what SHA-256 actually proves

A hash is a digest calculated from the contents of a file. It allows me to verify whether a later copy has the same byte content as the previously hashed material, provided I can trust the recorded digest.

Linux:

```bash
sha256sum file.pdf > file.pdf.sha256
sha256sum -c file.pdf.sha256
```

macOS:

```bash
shasum -a 256 file.pdf > file.pdf.sha256
shasum -a 256 -c file.pdf.sha256
```

PowerShell:

```powershell
Get-FileHash file.pdf -Algorithm SHA256
```

Multiple files using hashdeep:

```bash
hashdeep -r -c sha256 directory > hashes.txt
```

A hash does not prove who created a document, when it was actually created or whether its content is true. It does not replace a record of the material's provenance either. If someone can replace both the file and its recorded digest, a matching hash alone is insufficient.

Example evidence record (values to be filled in):

```yaml
case_id: ZORZA-02
evidence_id: E001
source: "https://example.org/notice.pdf"
acquired_at_utc: "YYYY-MM-DDTHH:MM:SSZ"
filename: notice.pdf
sha256: "<calculated_digest>"
method: browser_download
notes: "Original preserved, analysis performed on a working copy."
```

After modifying a copy, I calculate a new hash. Different digests after metadata removal are an expected result, not evidence that the original has been compromised.

---

# Web archiving - a link is not evidence of a page's state

A website may change between the start of an investigation and the preparation of a report. That is why I preserve a local copy, the acquisition date and the source URL.

| Tool | Purpose |
| --- | --- |
| SingleFile | Saves a web page as a local HTML file |
| ArchiveBox | Organizes a local archive of web pages |
| Wayback Machine | Accesses external archives and saves public web pages |

```bash
archivebox add 'https://example.org'
```

Saving a public page on demand:

```text
https://web.archive.org/save/https://example.org
```

An external archive receives the URL of the page being saved. I do not submit private dashboards, links containing access tokens or confidential material. A local HTML capture may not preserve every dynamic element and may not be safe to reopen online.

I supplement screenshots with the source URL and UTC timestamp. Hashing the saved copy helps detect later modifications, but does not establish the authenticity of the content on the server.

---

# Storing passwords and research materials

## KeePassXC

I create a local encrypted `.kdbx` database dedicated to the investigation. I choose a long passphrase and use the password generator to create unique passwords. If I use an optional key file, I store it separately and account for it in my access recovery plan.

I store only the account information I need. I do not put passwords in ordinary notes, scripts or public repositories.

## VeraCrypt

A VeraCrypt container stores encrypted data and behaves like a disk accessible to the operating system when mounted.

1. I select Create Volume and choose to create an encrypted file container.
2. I select a standard volume and a location, for example `case-A.hc`.
3. I configure the size, encryption parameters (such as AES) and a long passphrase.
4. I finish creating the container by following the wizard's required steps.
5. I mount the container while working and dismount it when finished.

Encryption protects data while the container is closed. A mounted container may be accessible to processes with sufficient permissions. I do not mount the evidence storage for all my investigations inside a VM dedicated to risky files. I keep an encrypted storage backup separately.

---

# Practice - two controlled exercises

## Exercise 1: does my lab actually separate environments?

I create a base VM, install the operating system, apply updates and configure a full clone. On the host and guest, I inspect interface addresses and routing configuration. Example Linux commands:

```bash
ip addr
ip route
```

I compare private and public IP addresses, using a trusted IP-checking service if necessary. With NAT, different private addresses can still lead to the same public exit IP address.

Using harmless text and a test file, I check whether the clipboard, drag and drop, and shared folders are disabled. I then disconnect the network adapter and verify that there is no active route to the internet. I do not use actual malware to test the basic configuration.

## Exercise 2: can I preserve the original?

Using my own test photograph, I run:

```bash
mkdir -p evidence working
cp photo.jpg evidence/photo.jpg
sha256sum evidence/photo.jpg > evidence.sha256
cp evidence/photo.jpg working/photo.jpg
exiftool working/photo.jpg
mat2 working/photo.jpg
sha256sum working/photo.cleaned.jpg
sha256sum -c evidence.sha256
```

Expected result: the original passes integrity verification, and the cleaned copy exists as a separate artifact. I inspect the metadata and appearance of both versions. On macOS, I replace `sha256sum` with `shasum -a 256`.

This exercise allows me to validate the process without exposing data from an actual investigation. The commands are examples for independent practice, not a record of an executed test.

---

# Matching the environment to the risk

| Scenario | Suggested setup |
| --- | --- |
| Quick check of a public source | Working VM with NAT and a clean restore point |
| Longer investigation | Dedicated full clone, notes and separate browser profile |
| Suspicious document | Separate VM without network access or unnecessary integrations |
| Multi-VM communication exercise | Dedicated Internal network without production connectivity |
| Sharing research materials | Verified derivative copy, metadata and content review |

Not every investigation requires a complex environment. I choose the level of isolation based on the possible consequences of a mistake, not the number of tools installed.

# Common mistakes

- Treating incognito mode, a VPN or a browser profile as complete anonymity.
- Leaving shared clipboard and folders enabled in a VM used for file analysis.
- Treating NAT as a firewall that prevents access to the LAN.
- Using WSL as a complete sandbox for unknown code.
- Working directly inside the base VM.
- Reverting a snapshot before preserving results.
- Removing metadata from original evidence.
- Submitting confidential URLs and documents to public services.
- Treating a matching hash as proof that information is true.
- Storing evidence exclusively inside a disposable environment.

# Mini-checklist

## Before starting

- [ ] I have identified the risks, assets and required isolation level.
- [ ] I use an up-to-date hypervisor and guest operating system.
- [ ] I work on a clone, not the base VM.
- [ ] I have checked networking, clipboard and shared folders.
- [ ] I have a secure place to store evidence.

## During analysis

- [ ] I record the source, acquisition time and SHA-256 of the material.
- [ ] I analyze a copy instead of modifying the original.
- [ ] I do not open risky files on the host.
- [ ] I control what information I submit to external services.

## After finishing

- [ ] I verify the integrity of the originals.
- [ ] I review copies intended for sharing.
- [ ] I preserve notes, evidence and backups securely.
- [ ] I dismount encrypted containers.
- [ ] Only then do I delete or restore the working environment.

# My mental shortcut

```text
WHAT AM I PROTECTING?
  -> What could my environment expose?
  -> Where is the trust boundary?
  -> Does the material need network access?
  -> Have I preserved the original and its provenance?
  -> Can I reproduce the result after deleting the VM?
```

# One sentence I want to remember

**A well-prepared OSINT lab allows me to investigate material without unnecessarily exposing my own environment and to finish the investigation without losing evidence.**
