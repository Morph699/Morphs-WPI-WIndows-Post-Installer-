<img width="1672" height="941" alt="acf9941b-5a79-4ca7-93ff-198830934b64" src="https://github.com/user-attachments/assets/1082b1ed-bb66-4d6c-b997-a814889b6033" />
---

### **Morphs Post-Installer (MorphsWPI v1.10)**
**Portable Windows 10 & Windows 11 (x64) Post-Install, Software Deployment & System Tweak Suite — 100% Free & Donation-Supported**

Morphs Post-Installer (**MorphsWPI**) is a lightweight, standalone post-setup deployment utility built for clean Windows installations, NTLite/custom ISOs, USB repair toolkits, and multi-PC provisioning. Drop your installers, portable archives, and scripts alongside the executable—MorphsWPI auto-discovers everything, detects what is already installed, and deploys your entire software stack in your exact custom order with zero unattended hassles.

---

### **Key Features & Capabilities**

#### **1. Dual-Mode Workflow (Builder Mode & Locked User Mode)**
* **Builder Mode:** Full configuration suite to scan folders, customize display names, silent switches, detection rules, execution priority (`1–N`), multi-line post-install commands, profiles, and custom tinted wallpapers.
* **User Deployment Mode:** Clean, locked-down interface driven by `MasterConfig.json` with an optional auto-install countdown (`Off`, `10s`, `15s`, `30s`, `60s`), background `music.mp3` playback (via NAudio with mute toggle), and password-protected Builder unlock inside *Support & About*.

#### **2. Smart Multi-Source Scanner & Dual-Architecture Detection**
* Scans `.exe`, `.msi`, portable archives (`.zip`, `.7z`, `.rar`), scripts (`.cmd`, `.bat`, `.ps1`), and **60+ built-in Windows tweaks**.
* Automatically fingerprints installer engines (**Inno Setup, NSIS, WiX Burn, InstallShield, Squirrel, 7z SFX, MSI**) and prefills silent switches.
* Scans both **64-bit & 32-bit** registry uninstall hives plus deep runtime probes (7-Zip, DirectX 9, .NET Framework 4.8.1, .NET Desktop Runtimes, Visual C++, Java, Microsoft Office, Chrome, WebView2, WinRAR, StartAllBack/StartIsBack, and more) to flag items that are already installed.

#### **3. Exact `1–N` Execution Ordering & Checked-First Grouping**
* Arrange your checked deployment items in any sequence using **Move to Top (`Ctrl+Home`), Move Up (`Alt+Up`), Move Down (`Alt+Down`), Move to Bottom (`Ctrl+End`),** or **Set Priority Number**.
* Checked deployment queues stay cleanly grouped together at the top (`1..N`) without unchecked items mixing in between.

#### **4. Multi-Line Extra Commands & Zero-Popup Execution**
* **Edit Item** includes a multi-line **Extra Commands** `.cmd` editor—run `taskkill`, `Reg.exe` customizations, `for %%i` loops, or secondary theme installers silently inside the package's own folder immediately after installation.
* Silent `.exe` installers launch via Windows `ShellExecute` (`Hidden`), while `.msi`, `.cmd`/`.bat`, and `.ps1` execute completely hidden with zero flashing console windows.

#### **5. Live Autoscroll Queue & Desktop Manual Recovery Log**
* Multi-threaded background deployment engine keeps the UI responsive with a live progress bar, elapsed timer, **Simulation Mode**, and **live autoscroll** that tracks and highlights each package as it moves from `Running...` to `Installed` / `Applied`.
* If any package fails during a live run, MorphsWPI automatically saves a ready-to-use **`MorphsWPI_Failed_Installs_<timestamp>.txt`** log directly on the user's **Desktop** containing the exact file path, switches, extra commands, and copy-paste manual run line.

#### **6. Portable JSON Profiles, `MasterConfig` Sync & AppData Auto-Backup**
* **Export JSON / Open JSON:** Export your checked items along with their exact `1–N` order, silent switches, and extra commands into a portable `.json` profile backup—and restore them anytime across drives or PCs.
* **Self-Contained `MasterConfig.json`:** *Save Master Default* embeds your checked items, `1–N` order, switches, theme, font scale, wallpaper, and reboot setting directly into `MasterConfig.json` so fresh Windows/VM/ISO installs boot directly into your exact setup.
* **Automatic AppData Mirroring:** All configuration files (`settings.json`, `catalog.json`, `profiles.json`, `MasterConfig.json`) automatically mirror to `%LOCALAPPDATA%\MorphsCreations\EngineMorphsWPI\` as a fallback backup.

#### **7. Portable App Extraction & First-Boot / ISO Automation**
* Extracts `.zip`, `.7z`, and `.rar` archives into `C:\PortableApps\<Category>\<AppName>` (flattening nested folders and creating Start Menu shortcuts).
* Built-in **First-Boot Setup** assistant generates `Run_FirstBoot.cmd` and schedules `HKLM\...\RunOnce` entries, with full CLI support (`-AutoRun`, `-Profile`, `-Countdown`, `-Reboot`, `-Missing`, `-Builder`, `-User`).
* Automatically saves paths inside the application folder portably (`.\`) for USB drives and slipstreamed NTLite ISOs.

#### **8. Built-In 5-Tier Windows Tweaks & Maintenance Suite**
* Over 60 zero-conflict tweaks categorized by safety tier: **Safe UI**, **Speed**, **Privacy**, **Medium**, and **Maintenance** (plus *Auto-Select Safe Tweaks* filtering).

#### **9. 10 WCAG AAA Themes, Dynamic Font Scaling & Custom Wallpapers**
* All **10 high-contrast themes** (*Nordic Frost, Soft Slate Light, Dark Stealth OLED, Matrix Green, Cyber Yellow, Cyberpunk Pink, Dracula Purple, Blood Matrix, Solarized Ocean, Sunset Amber*) and **3 typography scales** (*Small, Medium, Large*) are 100% unlocked out of the box, with support for custom theme-tinted wallpapers.

---

### **Licensing & Support**
* **100% Free & Donation-Supported** — No paywalls, no license keys, no locked features.
* Storefront: https://payhip.com/morphscreations * in progress 
* Support / Tips: https://paypal.me/morph699 | https://ko-fi.com/morph699
* Follow me on FB for more info: https://www.facebook.com/people/Morphs-Creations/61586286377805/
