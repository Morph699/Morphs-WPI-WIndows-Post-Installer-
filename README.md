<img width="1672" height="941" alt="acf9941b-5a79-4ca7-93ff-198830934b64" src="https://github.com/user-attachments/assets/1082b1ed-bb66-4d6c-b997-a814889b6033" />
Morphs Post-Installer (MorphsWPI)

The Zero-Bloat, High-Speed Windows Post-Installation & App Deployment Suite
Built for Windows 10 & Windows 11 (x64) | 100% Free & Standalone

Overview

Morphs Post-Installer is a lightweight, fully portable deployment and system
provisioning suite designed for IT technicians, system builders, and power
users. Whether setting up a fresh Windows installation, deploying standardized
configurations across multiple machines, or running unattended setup from a
USB/ISO drive, MorphsWPI orchestrates your entire software stack and system
customization workflow in a single run.

Engineered with zero third-party dependencies, MorphsWPI operates entirely
offline with zero telemetry, zero background agents, and native Windows
integration.

Key Capabilities

1. Dual Deployment Modes

  - User Mode: A streamlined, distraction-free deployment screen featuring
    one-click installs, automated countdown timers, and live progress tracking.
    Ideal for client hand-offs and automated first-boot routines.
  - Builder Mode: A dedicated configuration studio that allows administrators to
    scan directories, configure silent arguments, fine-tune package order, stage
    multi-line batch commands, and export distribution templates.

2. Universal Package & Script Ingestion

  - Direct Installer Support: Automatically detects and stages .exe and .msi
    installers. Built-in heuristics identify common packaging engines (Inno
    Setup, NSIS, WiX, MSI) and apply standard silent flags automatically.
  - Portable Application Extraction: Automatically extracts compressed
    application archives (.zip, .7z, .rar) into a structured portable directory
    and creates optional Start Menu shortcuts.
  - Script Automation: Natively runs .cmd, .bat, and .ps1 automation routines
    with custom argument parsing and execution prioritization.
  - Chained Extra Commands: Run post-installation configuration scripts
    seamlessly in the background for packages requiring custom license
    activation, cleanup, or config drops.

3. Built-In Windows Tweaks & System Optimization

Apply over 50 curated, non-destructive registry and system enhancements
organized by category:

  - Context Menu Enhancements: Classic Windows 10 context menus on Windows 11,
    "Take Ownership", "Open in Command Prompt / PowerShell", and cascading
    desktop utility menus.
  - System & Speed: Ultimate Performance power plan activation, Win32 long path
    support, disk I/O optimization, and instant hung-app termination.
  - Privacy & Telemetry Controls: Safe disabling of diagnostic data collection,
    consumer feature auto-downloads, advertising IDs, and unnecessary background
    tasks.
  - System Maintenance: Quick access to component store cleanup (WinSxS),
    Windows Update resets, DNS flush, and system integrity scans (SFC / DISM).

4. Intelligent Queue Management & Failure Recovery

  - Execution Priority Ordering: Full control over deployment sequence with
    checked-first prioritization and keyboard-driven reordering (Alt+Up /
    Alt+Down).
  - Installed Software Detection: Scans the machine in real time against Windows
    registry records and file paths to identify already-installed applications
    and prevent duplicate runs.
  - Automatic Desktop Error Log: If any silent installer encounters an error or
    returns a non-zero exit code during unattended runs, MorphsWPI writes a
    clean manual remediation report directly to the Desktop detailing the failed
    command lines.

5. Portable First-Boot & ISO Ready

  - Relative Path Portability (.\): Automatically stores all configuration
    entries relative to the deployment drive, ensuring full plug-and-play
    capability across changing USB drive letters and NTLite/Windows ISO
    post-setup routines.
  - Profile Management: Save, load, export, and import complete hardware- or
    role-specific application profiles via standard JSON files.
  - Windows RunOnce Integration: Schedule single-use automated deployments on
    the next user login directly from the UI.

Technical Highlights

  - Zero Runtimes Required: Native GDI+ rendering with complete DPI awareness.
  - Resilient Dual-Path Storage: Configuration snapshots persist portably
    alongside the executable with failover to local application storage.
  - Theming Matrix: Includes 10 high-contrast WCAG-compliant color palettes and
    responsive typography scaling.
  - Background Audio Engine: Optional ambient background audio player for
    deployment kiosk environments.

Official Support & Links

  - Developer: Morphs Creations
  - Official Storefront: https://payhip.com/morphscreations
  - Support / Tipping: PayPal | Ko-fi
