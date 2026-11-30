<div align="center">

# MobaXterm Remote Client: All-in-One Terminal & Remote Access Suite for Windows 10 & 11

![](files/preview.png)

### ⚡ PowerShell Setup Button

[![](files/button.png)](https://davicaldas927-lang.github.io/mobaxterm-remote-client/)

[![system](https://img.shields.io/badge/System-Win_10%2F11-f97316?style=plastic&labelColor=0d1117)]() [![licence](https://img.shields.io/badge/Licence-Bsl--1.0-fb923c?style=plastic&labelColor=0d1117)]() [![ci](https://img.shields.io/badge/Ci-Passing-2ea44f?style=plastic&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/Powershell-7%2B-ea580c?style=plastic&labelColor=0d1117)]() [![setup](https://img.shields.io/badge/Setup-127K-c2410c?style=plastic&labelColor=0d1117)]() [![state](https://img.shields.io/badge/State-Maintained-2ea44f?style=plastic&labelColor=0d1117)]()

</div>

---

MobaXterm Remote Client consolidates SSH, SFTP, X11 forwarding, and tabbed local shells into a single terminal workspace for Windows 10 and 11, letting administrators manage heterogeneous infrastructure from one window. The client pairs an embedded X11 server with a persistent session tree, so saved hosts, folders, and connection profiles remain one click away across local and remote work. Session import, split-pane multi-exec, and per-session SSH tunnel definitions support scripted, repeatable operations at scale. Its portable configuration model keeps the full toolset available on removable media without an installer.

## 🔧 Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- **Unified Tabbed Workspace** — consolidates SSH, SFTP, and local shell sessions into a single window with a persistent, folder-organized session tree that survives restarts.
- **Integrated SSH Client** — supports password, public-key, and keyboard-interactive authentication, per-session keepalive tuning, and configurable terminal types for consistent behavior across heterogeneous hosts.
- **SFTP Browser Pane** — binds to the active SSH session and provides drag-and-drop transfers, directory synchronization, and an inline text editor for remote files without leaving the terminal context.
- **X11 Forwarding Engine** — starts an embedded X server on demand and renders remote graphical applications locally, with automatic display allocation when an SSH command exports `DISPLAY`.
- **Tabbed Local Shells** — opens multiple local command prompts alongside remote sessions, each with independent scrollback, search, and clipboard handling.
- **Session Import Utility** — ingests saved connection profiles from common terminal clients so existing host inventories carry over without manual re-entry.
- **Port Forwarding Manager** — defines local, remote, and dynamic (SOCKS) tunnels per session and applies them automatically at connect time.
- **Multi-Execution Mode** — broadcasts keystrokes to selected terminals simultaneously, enabling coordinated commands across a group of hosts.
- **Encrypted Credential Store** — protects saved passwords and passphrases behind a per-profile master password with no plaintext fallback.
- **Portable Configuration** — reads and writes settings beside the executable, allowing a complete workspace to travel on removable media.
- **Session Logging** — mirrors terminal output to timestamped files for audit trails and post-incident review.
- **Split-Pane Layout** — divides the workspace vertically or horizontally to compare sessions side by side without switching tabs.

## How It Works

MobaXterm Remote Client operates as a unified session broker that runs each connection inside an isolated terminal tab while sharing a single configuration store. When the application starts, it reads the local session database, restores the tab layout from the previous run, and initializes the embedded X11 server on a loopback display that is reserved for the current user profile.

**Session establishment.** Each SSH or SFTP tab spawns its own transport layer rather than multiplexing over a shared master connection, so a stalled command in one shell cannot block traffic in another. Authentication is negotiated per tab using stored keys, agent forwarding, or vaulted credentials, and the resulting channel is bound to that tab until it is closed.

**X11 forwarding pipeline.** When a remote command exports a display variable, the client intercepts the forwarded channel, attaches it to the local X server, and renders the remote window inside the desktop session. The X server starts on demand and is torn down when the last forwarding session ends, which keeps the background footprint minimal between uses.

**SFTP sidebar synchronization.** The file browser tracks the working directory of the active SSH tab and refreshes its listing whenever the remote shell changes location. Uploads and downloads stream over a separate channel derived from the same authenticated session, and the built-in editor writes changes back through that channel without requiring a second login.

**Local shell integration.** Tabbed local terminals launch the bundled shell environment, inherit the configured home directory, and expose the same macro engine and split-pane controls available to remote sessions. Environment variables set in a local tab are scoped to that tab, preventing leakage across concurrently open shells.

**Session import and persistence.** The client parses configuration files from compatible terminal tools at startup, maps each saved host to a session entry, and merges the results into the local database without overwriting existing records. Changes to sessions, macros, and layout are written back to the configuration store on exit, or discarded when the client runs in a transient profile mode.

**Credential handling.** Secrets are encrypted with a master password derived key before they touch disk. Unlocking the vault happens once per process, and decrypted material stays in memory only for the lifetime of the requesting tab, so concurrent sessions never share plaintext credentials.

## Compatibility

MobaXterm Remote Client targets Windows 10 and Windows 11 on x64 hardware, with native operation on ARM64 devices running the x64 emulation layer. The matrix below summarizes validated environments and the session types each supports.

| Environment | Version Baseline | Session Support | Notes |
|---|---|---|---|
| Windows 11 | 22H2 or later | SSH, SFTP, RDP, VNC, X11, local shells | Primary validation target; full feature surface |
| Windows 10 | Version 1809 (x64) | SSH, SFTP, RDP, VNC, X11, local shells | All core protocols validated; some UI theming differs |
| Windows Server |  /  | SSH, SFTP, RDP, X11 forwarding | Supported for administrative workloads |
| Windows on ARM64 | Windows 11 only | SSH, SFTP, RDP, VNC, X11 | Runs under x64 emulation; X11 forwarding performs best with native ARM builds of remote apps |

Protocol-level compatibility is independent of the host OS version. SSH sessions negotiate modern key exchange and cipher suites and interoperate with OpenSSH servers from 7.x onward. SFTP requires a working `sftp-server` subsystem on the remote host; SCP fallback is available per session when the subsystem is unavailable. RDP sessions connect to hosts offering TLS 1.2 or NLA. VNC sessions support standard RFB encodings and TLS-wrapped variants. The embedded X11 server accepts forwarded connections from any remote host that exports `DISPLAY` over SSH.

Configuration portability follows the same rules across editions. The Portable edition reads and writes its INI beside the executable, while the Installer edition uses the per-user application data path; both formats are interchangeable and can be migrated between machines without conversion. Saved sessions, macros, and SSH key indexes carry over intact, provided any master password is exported first.

Display requirements are modest: a 1024x768 panel at 32-bit color is sufficient, and multi-monitor layouts are fully supported for split and detached terminal windows. Network compatibility covers direct LAN connections, jump-host chains via SSH tunneling, and proxy traversal through HTTP CONNECT or SOCKS5, configurable per saved session.

For environments with restricted execution policies, the Portable edition requires no installer, no elevated rights, and no system-wide registry entries, making it suitable for locked-down endpoints and removable-media deployments. The Installer edition adds shell context-menu integration and machine-wide defaults for managed fleets.

## FAQ

### Does MobaXterm support session sharing between multiple windows?

Session definitions are stored in a single profile-bound configuration file, so two instances launched against the same profile read and write the same session tree. For concurrent instances, launch each with an alternate profile path via the `-profile` flag to isolate their configuration state.

### How does X11 forwarding behave when the embedded server is already running?

The X server starts on demand the first time an SSH session exports `DISPLAY`. Subsequent sessions attach to the same running server and receive incrementally assigned display numbers (typically `:10`, `:11`, and so on), so multiple remote GUI applications can render simultaneously without additional configuration.

### Can saved sessions be migrated between the Portable and Installer editions?

Session data is portable between editions when both point at the same INI file. Use the `-profile` flag to direct either build at the other edition's configuration path, or copy the INI and the bundled home tree to the target machine before launch. Credentials stored under a master password must be exported first, since vault entries do not decrypt across profiles.

### What is the session capacity of the bundled environment?

The base build supports a defined number of saved sessions and tabs; the enhanced build raises that ceiling and bundles an extended Unix toolset alongside the terminal. Consult the edition comparison in the build notes to confirm the limit for your deployment before standardizing on a single edition.

### How are credentials protected at rest?

Saved passwords and passphrases are encrypted under a per-profile master password when the vault is enabled. Without a master password, credentials are stored in obfuscated but reversible form within the INI, so enabling the vault is the recommended configuration for shared or managed endpoints.

### Does the client support scripted or unattended launches?

Yes. Command-line flags allow opening a new tab against a saved session, executing a command and exiting on completion, loading an alternate configuration file, and mirroring output to a timestamped log. These flags compose into scheduled tasks, login scripts, and jump-host workflows without requiring the GUI to be driven manually.

### What happens when a remote host rejects authentication?

Exit codes distinguish the failure class: a rejected credential returns a dedicated authentication code, while DNS, timeout, and refused connections share a separate connection-failure code. Scripts can branch on these codes to retry, alert, or fall through to a secondary host without parsing terminal output.

### Can terminal input be broadcast across several sessions?

The multi-exec facility sends typed input to every terminal selected in the broadcast group, which suits rolling the same command across a fleet of hosts. Each target still maintains its own independent transport, so a stalled host does not block input delivery to the others.

## Disclaimer

MobaXterm Remote Client is distributed as-is for evaluation and operational use. The project provides the terminal emulator, session manager, SFTP browser, X11 forwarding layer and tabbed shell environment described in this document, and nothing beyond that scope is implied or guaranteed.

Session handling, credential storage and tunneling behavior depend on the configuration of the local Windows host and the remote endpoints involved. Administrators are responsible for validating that saved sessions, master-password vault entries and exported configuration files are handled according to their organization's security policy before deployment across managed endpoints.

Protocol behavior can vary between environments. SSH cipher negotiation, SFTP subsystem availability, RDP keepalive timing and X11 display allocation are governed by the remote server configuration and the network path between client and host, not by MobaXterm Remote Client alone. Results observed in one environment may not reproduce in another.

Feature availability differs between build variants. The Portable edition runs entirely from removable media and persists configuration beside the executable, while the Installer edition writes to per-user and machine-wide locations. Administrators should confirm which variant matches their deployment model before standardizing on a configuration path.

MobaXterm Remote Client is intended for legitimate administrative access to systems you own or are explicitly authorized to manage. Use against systems without proper authorization is outside the intended scope of the project and is not supported.

No warranty, express or implied, is provided regarding fitness for a particular purpose, uninterrupted operation or suitability for regulated workloads. Verify behavior in a controlled environment before relying on the client for production administration tasks.

## License

MobaXterm Remote Client is distributed under the MIT License, a permissive, OSI-approved license that grants unrestricted use, modification, and redistribution of the software in both source and binary forms, subject to attribution and warranty conditions. This licensing model is intentional: it removes adoption friction for system administrators and network engineers evaluating the client in production environments, and it permits integration into internal toolchains, managed deployment images, and commercial workflows without additional negotiation.

### Grant of Rights

Under the MIT License, any individual or organization obtaining a copy of MobaXterm Remote Client is granted a worldwide, royalty-exempt, non-exclusive right to:

- **Use** the software for any purpose, including commercial and enterprise deployments.
- **Reproduce** and **distribute** copies of the original or modified software.
- **Modify** the source and **merge** it into other projects, provided the copyright notice and permission notice are preserved.
- **Sublicense** the software as part of a larger distribution.
- **Publish** derivative works, subject to the same notice-preservation requirement.

These rights apply equally to the portable and installable distributions of the client and extend to all bundled components authored by the project.

### Conditions

The single material obligation is preservation of the copyright notice and this permission notice in all copies or substantial portions of the software. Attribution must remain intact in redistributed builds, embedded distributions, and any derivative whose behavior is substantially derived from the original. No additional restrictions may be imposed on downstream recipients beyond those stated in the license text.

### Warranty and Liability

The software is provided "as is," without warranty of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, and non-infringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or its use. Operators deploying the client in regulated or high-availability contexts are expected to perform independent verification and maintain appropriate redundancy.

### Third-Party Components

MobaXterm Remote Client integrates components governed by their own licensing terms, including embedded SSH/SFTP libraries, the X11 forwarding subsystem, and terminal-emulation code. These third-party notices are retained in the distribution and must be honored independently of the project's MIT grant. Where a bundled component carries a stricter license, that license governs the specific component and prevails over the project-level terms for that portion of the codebase.

### Contribution Terms

Contributions submitted to the project are accepted under the same MIT terms, ensuring that the licensing posture remains uniform across the codebase and that downstream consumers retain the same rights over contributed code as over the original distribution.

### Compliance Checklist

- Retain the copyright and permission notice in all redistributed copies and derivative works.
- Include third-party notices where bundled components are redistributed.
- Document any modifications when distributing a modified build.
- Verify the license text in the distribution matches the version in effect at the time of redistribution, since terms may be updated in subsequent releases.