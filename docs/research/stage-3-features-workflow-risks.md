# Stage 3: Feature inventory, execution workflow, risk register

Date: 2026-12-08
Status: **draft for owner review** (brief sections 5, 6 and 7). Nothing in this file is accepted until the owner says "go"; accepted points will then be recorded in `docs/decisions/`.

Scope reminder: Windows 11 and Windows 10 22H2 client; Veeam Agent for Microsoft Windows, standalone and managed by Veeam Backup & Replication (VBR). Architecture (language, modules, exit-code numbers, report format) is Stage 4 and is only touched here where the workflow depends on it.

---

## 0. How to read this document

- Certainty labels are used exactly as the brief defines them: **Verified**, **Strongly supported**, **Conditional**, **Uncertain**. **[UNVERIFIED]** marks a claim from prior knowledge that I could not confirm on a page opened in this session.
- The Stage 2 evidence matrix was never committed (see `README.md` in this folder). The evidence rules allow citing only pages opened in this session, so every source below was re-opened on 2026-12-08. Evidence references point at the source IDs (S1, S2, ...) in section 1, not at Stage 2 row numbers.
- "Engineering choice" marks a value I propose (a threshold, a time budget) that no source dictates. Those values are owner decisions and are listed in section 7.

---

## 1. Sources opened for this stage

### Tier 1: Microsoft Learn / Microsoft Support

| ID | Page | What it establishes |
|---|---|---|
| S1 | [Repair a Windows Image](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/repair-a-windows-image) | `/CheckHealth` reports whether the image is "healthy, repairable, or non-repairable"; `/ScanHealth` "will take several minutes"; `/RestoreHealth` repairs; `/LimitAccess` stops DISM using Windows Update as a repair source. Silent on reboots. |
| S2 | [sfc](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sfc) | `/scannow` scans and repairs protected system files; `/verifyonly` scans "without performing repairs". Needs Administrators. Silent on reboots. |
| S3 | [Use the System File Checker tool](https://support.microsoft.com/en-us/topic/use-the-system-file-checker-tool-to-repair-missing-or-corrupted-system-files-79aa86cb-ca52-166a-92a3-966e85d4094e) | "You should run DISM prior to running the System File Checker." Order: `DISM /Online /Cleanup-image /Restorehealth`, then `sfc /scannow`. |
| S4 | [chkdsk](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/chkdsk) | `/scan` = online scan, `/spotfix` = spot fixing (both NTFS only); `/f` and `/r` need the disk locked, otherwise chkdsk offers to run at next restart; `/r` includes `/f` and on large HDDs "reads every sector"; `/f` on large volumes "might take a long time". Exit codes 0 to 3 documented. |
| S5 | [fsutil dirty](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/fsutil-dirty) | `fsutil dirty query` reports the dirty bit; when set, "the file system may be in an inconsistent state" and autochk checks the volume at next restart. |
| S6 | [Clean Up the WinSxS Folder](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/clean-up-the-winsxs-folder) | Windows' own StartComponentCleanup task cleans automatically, waiting "at least 30 days" after an update. `DISM /StartComponentCleanup` skips the grace period. With `/ResetBase`, "All existing update packages can't be uninstalled". Deleting WinSxS files "may severely damage your system". "Microsoft strongly recommends not disabling component cleanup." |
| S7 | [Determine the Actual Size of the WinSxS Folder](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/determine-the-actual-size-of-the-winsxs-folder) | `DISM /Online /Cleanup-Image /AnalyzeComponentStore` reports reclaimable packages and "Component Store Cleanup Recommended". |
| S8 | [Delete-DeliveryOptimizationCache](https://learn.microsoft.com/en-us/powershell/module/deliveryoptimization/delete-deliveryoptimizationcache) | Deletes cached Delivery Optimization files (pinned files only with `-IncludePinnedFiles`); "Deletion can't be undone"; needs elevation. The page's only version moniker is Windows Server 2025, so client availability is not stated. |
| S9 | [cleanmgr](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cleanmgr) | Documents `/sageset`, `/sagerun`, `/autoclean`, `/lowdisk`, `/verylowdisk`. No deprecation note. |
| S10 | [Configure Storage Sense](https://learn.microsoft.com/en-us/windows/configuration/storage/storage-sense) | Storage Sense deletes temp files, Recycle Bin items and OneDrive offline content. It is "enabled and set to run automatically when disk space is running low" by default and can be set by Intune, CSP or Group Policy. |
| S11 | [Additional resources for Windows Update](https://learn.microsoft.com/en-us/troubleshoot/windows-client/installing-updates-features-roles/additional-resources-for-windows-update) | Deleting `SoftwareDistribution` appears only as a last resort ("If all else fails..."). The full manual reset "will overwrite your existing security ACLs on the BITS and Windows Update service". |
| S12 | [vssadmin](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/vssadmin), [list writers](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/vssadmin-list-writers), [list shadowstorage](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/vssadmin-list-shadowstorage) | All subcommands are available on client and server, including the destructive `delete shadows` and `resize shadowstorage`. `list writers` and `list shadowstorage` are read-only listings. |
| S13 | [Get-StorageReliabilityCounter](https://learn.microsoft.com/en-us/powershell/module/storage/get-storagereliabilitycounter) | Returns temperature, errors, wear and power-on hours. In the page's own example `Wear` is blank, so counters can be missing. |
| S14 | [Get-PhysicalDisk](https://learn.microsoft.com/en-us/powershell/module/storage/get-physicaldisk) | HealthStatus values Healthy / Warning / Unhealthy / Unknown; "A storage management provider is required". |
| S15 | [Get-BitLockerVolume](https://learn.microsoft.com/en-us/powershell/module/bitlocker/get-bitlockervolume), [BitLocker overview](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/) | Volume status, protection status and key protectors. BitLocker enablement is listed for Pro, Enterprise and Education, not Home. "Device encryption is available on all Windows versions". Neither page says whether the cmdlet exists on Home. |
| S16 | [Get-MpComputerStatus](https://learn.microsoft.com/en-us/powershell/module/defender/get-mpcomputerstatus) | Defender status properties (AMServiceEnabled, AntivirusEnabled, RealTimeProtectionEnabled, signature age). Silent on third-party antivirus and passive mode. |
| S17 | [Windows Time Service Tools and Settings](https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings) | `w32tm /query /status` shows the source, last successful sync and last sync error; it needs local Administrators. |
| S18 | [PendMoves (Sysinternals)](https://learn.microsoft.com/en-us/sysinternals/downloads/pendmoves) | Pending file renames live in `HKLM\System\CurrentControlSet\Control\Session Manager\PendingFileRenameOperations`. |
| S19 | [Microsoft.Windows/RebootPending (DSC)](https://learn.microsoft.com/en-us/powershell/dsc/reference/resources/microsoft/windows/rebootpending/) | Reboot-pending sources: Windows Updates, Component-Based Servicing, pending file renames, pending computer rename, pending domain join. Names no registry keys, and says it is "a proof-of-concept example ... Don't use it in production." |

| S20 | [Troubleshoot data corruption and disk errors](https://learn.microsoft.com/en-us/troubleshoot/windows-server/backup-and-storage/troubleshoot-data-corruption-and-disk-errors) | Storport 129 and 153 are request time-outs. "NTFS events such as Event ID 55, 50, 140, and 98 indicate file system corruption." |
| S21 | [Event ID 51](https://learn.microsoft.com/en-us/troubleshoot/windows-server/backup-and-storage/event-id-51-information) | Disk 51 = error during a paging operation. Disk 7 mentioned only in passing. |
| S22 | [No VSS writers listed](https://learn.microsoft.com/en-us/troubleshoot/windows-server/backup-and-storage/no-vss-writers-listed-run-vssadmin-list-writers) | VSS 8193 example text (CoCreateInstance failure). |
| S23 | [VSS error 8193](https://learn.microsoft.com/en-us/troubleshoot/windows-server/backup-and-storage/vss-error-8193-restart-cryptographic-services) | In that scenario 8193 "should not be considered a critical failure". |
| S24 | [Event ID 41 restart](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/event-id-41-restart) | Kernel-Power 41 = rebooted without clean shutdown; 6008 = improper or dirty shutdown. |
| S25 | [Volume Shadow Copy Service](https://learn.microsoft.com/en-us/windows-server/storage/file-server/volume-shadow-copy-service) | When shadow storage runs out, shadow copies "are deleted, beginning with the oldest". The system provider (swprv.dll, volsnap.sys) ships with Windows. |
| S26 | [vssadmin resize shadowstorage](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/vssadmin-resize-shadowstorage) | "Resizing the storage association may cause shadow copies to disappear." |

### Tier 2: Veeam Help Center (Veeam Agent for Windows build 13.2.0.151; VBR 13 build 13.2.0.193)

| ID | Page | What it establishes |
|---|---|---|
| V1 | [Product Editions](https://helpcenter.veeam.com/docs/agentforwindows/userguide/license_editions.html) | "Guest processing" is listed under "Backup options available in the Server edition only". The Veeam CBT driver is Server and Workstation only. Free allows one backup job. Under VBR, the edition "is managed by Veeam Backup & Replication". |
| V2 | [Pre-Freeze and Post-Thaw Scripts (Agent)](https://helpcenter.veeam.com/docs/agentforwindows/userguide/pre_post_scripts.html) | Formats .EXE, .BAT, .CMD, .PS1. Scripts must be on a local drive. "A script is considered to be executed successfully if "0" is returned." "The default time period for script execution is 10 minutes." "You cannot stop a job when the pre-freeze or post-thaw script is executed." |
| V3 | [Guest processing scripts step (Agent)](https://helpcenter.veeam.com/docs/agentforwindows/userguide/backup_job_vss_scripts.html) | Modes: "Require successful script execution" (stops the backup if the script fails), "Ignore script execution failures", "Disable script execution". Runs under Local System by default. |
| V4 | [Application-Aware Processing (Agent)](https://helpcenter.veeam.com/docs/agentforwindows/userguide/application_aware_processing.html) | Application-aware processing is "based on Microsoft VSS". With it disabled, the Server edition requests a copy-only VSS snapshot. |
| V5 | [Advanced Backup Settings (Agent)](https://helpcenter.veeam.com/docs/agentforwindows/userguide/backup_job_advanced_backup.html) | The standalone job wizard has no pre-job or post-job script option. |
| V6 | [Installing Veeam CBT Driver](https://helpcenter.veeam.com/docs/agentforwindows/userguide/cbt_install.html) | Workstation or Server edition only. "Veeam Agent for Microsoft Windows needs to reboot the computer"; without the reboot it uses the default CBT mechanism. Lists supported OS versions: Windows 11 22H2 to 26H2, Windows 10 22H2. |
| V7 | [Backup Job and Snapshot Scripts (VBR 13)](https://helpcenter.veeam.com/docs/vbr/userguide/agents_backup_windows_scripts.html?ver=13) | Pre-freeze and post-thaw scripts run "on the Veeam Agent computer". Pre-job and post-job scripts run "on the Veeam backup server". Uploaded pre-freeze scripts "run in the same way as in the standalone version". Order: pre-job, pre-freeze, post-thaw, post-job. Formats .EXE, .BAT, .CMD, .PS1, with CRLF line endings. |
| V8 | [Script Settings (VBR 13 agent job)](https://helpcenter.veeam.com/docs/vbr/userguide/agent_job_advanced_scripts.html?ver=13) | Job scripts apply only to jobs managed by the backup server. "The scripts are executed on the backup server." |
| V9 | [Pre-Freeze and Post-Thaw Script Settings (VBR 13 policy)](https://helpcenter.veeam.com/docs/vbr/userguide/agent_policy_win_vss_scripts.html?ver=13) and [(VBR 13 job)](https://helpcenter.veeam.com/docs/vbr/userguide/agent_job_vss_scripts.html?ver=13) | Needs application-aware processing. Same three processing modes. VBR uploads scripts to `C:\ProgramData\Veeam\ScriptFiles\...` on each agent computer and runs them there. Applies to both backup jobs (managed by the server) and backup policies (managed by the agent). |

Not opened, so not relied on: Veeam KB articles on VSS failure causes (Help Center search returned 404). Veeam service names, edition detection and job-target discovery are therefore **[UNVERIFIED]** below.

---

## 2. Findings that change or sharpen earlier decisions

These come from V1 to V9 and refine decision 0001 point 4. None of them contradicts it.

1. **The only hook that runs on the protected computer is the pre-freeze script.** It needs guest processing, which the standalone agent offers only in the Server edition (V1, V3) and which VBR offers through application-aware processing (V9). A VBR "pre-job script" runs on the backup server, not on the computer being backed up (V7, V8), so it cannot run this tool locally. **Verified.**
2. **The hook's contract is binary and short.** Exit 0 means success; anything else means failure (V2). Veeam waits up to 10 minutes and the job cannot be stopped meanwhile (V2). The setting is "Require successful script execution" (block) or "Ignore script execution failures" (continue) (V3, V9). **Verified.** Consequence: the four readiness statuses cannot pass through the hook unchanged. A wrapper has to map them to 0 or non-zero according to a policy (see D1).
3. **The hook runs immediately before Veeam requests the VSS snapshot** (V2, V7). Anything the check does at that moment (heavy I/O, VSS queries, a repair) lands right in front of the snapshot. That supports decision 0001 (no repairs before backup) and limits what the check may do inside the hook. **Verified** (timing); the effect of VSS queries during that window is **Uncertain** (see R11).
4. **The hook runs as Local System by default** (V3). Whatever script the hook points at runs with SYSTEM rights, so the tool's files must not be writable by standard users (see R12). **Verified.**
5. **Installing Veeam's own CBT driver needs a reboot** (V6). A pending reboot on a Veeam computer may therefore come from Veeam itself. The report should say so where it can tell. **Verified** (reboot). Telling that the pending reboot came from the CBT driver is **[UNVERIFIED]**.

---

## 3. Feature inventory

Categories (from the brief): **read-only**, **safe-auto**, **conditional**, **approval-required**, **never-automate**. "Mode" says where the feature runs: C = check, M = maintenance.

### 3A. Assessment (read-only, check mode unless noted)

| ID | Feature | Purpose | Category | Trigger | Evidence | Conditions | Priority | Certainty |
|---|---|---|---|---|---|---|---|---|
| A1 | OS identity | Version, build, edition, architecture, install type. Gates every other check and the "unsupported OS" outcome. | read-only | Always | [UNVERIFIED] mechanism (CIM `Win32_OperatingSystem`); supported versions per V6 | All | MVP | Strongly supported (standard CIM class; not opened this session) |
| A2 | Hardware inventory | Manufacturer, model, firmware mode, CPU, RAM, disks. Report context only; no verdict impact. | read-only | Always | [UNVERIFIED] | All | MVP | Uncertain (exact classes chosen in Stage 4) |
| A3 | Elevation and context | Admin rights, interactive or unattended, hook or scheduled task, PowerShell version. Critical prerequisite. | read-only | Always | S2, S17 (several checks need Administrators) | All | MVP | Verified (admin needed for sfc, w32tm) |
| A4 | Volumes and free space | Per volume: filesystem, size, free space, % free. Flag volumes under the policy thresholds. | read-only | Always | [UNVERIFIED] mechanism; threshold = engineering choice | All | MVP | Verified (Get-Volume is standard); thresholds are policy |
| A5 | Filesystem dirty bit | `fsutil dirty query <vol>` per local NTFS volume. If dirty, the filesystem "may be in an inconsistent state". | read-only | Always | S5 | NTFS volumes | MVP | Verified |
| A6 | Physical disk health | `Get-PhysicalDisk` HealthStatus / OperationalStatus. | read-only | Always | S14 | Needs a storage management provider (S14); USB and RAID controllers may report Unknown [UNVERIFIED] | MVP | Conditional (provider must be present) |
| A7 | Storage reliability counters | Uncorrected read errors, wear, temperature (trend over runs, later). | read-only | Always; trend comparison later | S13 | Counters can be blank (S13 example); depends on drive and driver | MVP (raw values), later (trend) | Conditional |
| A8 | BitLocker / device encryption state | Encryption and protection status per volume, and whether key protectors exist. Report only; never change it. | read-only | Always | S15 | Cmdlet availability on Home unknown; device encryption exists on Home (S15) | MVP | Uncertain on Home (resolve: run `Get-BitLockerVolume` and `manage-bde -status` on a Home VM) |
| A9 | Pending reboot | Every documented source: pending file renames (S18), CBS, Windows Update, computer rename, domain join (S19). | read-only | Always | S18, S19 | All | MVP | Verified for PendingFileRenameOperations (S18). Source categories Strongly supported (S19 is proof-of-concept). The CBS `RebootPending` and WU `Auto Update\RebootRequired` keys are **[UNVERIFIED]**. |
| A10 | Servicing activity in progress | Windows Update installing or TrustedInstaller active right now. | read-only | Always | [UNVERIFIED] | All | MVP | Uncertain (no Microsoft page opened that defines a detection method; resolve with a documented Windows Update Agent API or by testing during an update) |
| A11 | Component store health (quick) | `DISM /Online /Cleanup-Image /CheckHealth`: healthy, repairable or non-repairable. Reports only. | read-only | Always in check mode, **if** its measured runtime fits the check budget | S1 | All | MVP | Verified (behaviour). Runtime **Uncertain**: S1 gives no duration for CheckHealth; measure on test VMs. |
| A12 | Critical event log entries | Disk, NTFS, VSS and unexpected-shutdown events in a look-back window (default: since the last successful check, max 7 days; engineering choice). | read-only | Always | See section 3F | All | MVP | See 3F |
| A13 | VSS writers | `vssadmin list writers`: any writer not "Stable" or with a last error. | read-only | Always (outside the hook; see D1) | S12 | All | MVP | Verified (command). Parsing on French Windows is **Uncertain**: vssadmin output is localized [UNVERIFIED]. Resolve with an FR test VM, or by using a non-localized interface in Stage 4. |
| A14 | VSS shadow storage | `vssadmin list shadowstorage`: association, used / allocated / maximum per volume. Report only. **Never resize or delete** (R1). | read-only | Always | S12 | All | MVP | Verified (command); same localization caveat as A13 |
| A15 | Relevant services | Status and start type of VSS, the Microsoft Software Shadow Copy Provider service, Windows Update, BITS and the Veeam agent service. Report only in check mode. | read-only | Always | V4 (Veeam uses VSS); service names **[UNVERIFIED]** | All | MVP | Strongly supported (relevance); service names to verify in Stage 4 |
| A16 | Defender / security status | Antivirus present and on, real-time protection on, signature age. Report only; never change it. | read-only | Always | S16 | Third-party antivirus: S16 is silent; Security Center provider **[UNVERIFIED]** | MVP | Conditional (Defender as primary AV); Uncertain with third-party AV |
| A17 | Time sync | `w32tm /query /status`: last successful sync, last error. Warning only. | read-only | Domain-joined, or the target is an SMB/VBR repository | S17 | Needs admin (S17) | Later | Verified (command). Relevance to backup (Kerberos to the repository) is **[UNVERIFIED]**. |
| A18 | Join state | Workgroup, AD, Entra ID or hybrid. Report context, and selects the A17 trigger. | read-only | Always | [UNVERIFIED] (`dsregcmd /status`) | All | MVP | Uncertain (mechanism to verify in Stage 4) |
| A19 | Power state | On battery, battery level, power plan. A laptop on battery may sleep or throttle during the backup. | read-only | Portable devices | [UNVERIFIED] | Laptops | Later | Uncertain |

### 3D. Veeam-specific readiness (read-only)

| ID | Feature | Purpose | Category | Trigger | Evidence | Conditions | Priority | Certainty |
|---|---|---|---|---|---|---|---|---|
| D-1 | Veeam Agent present, version, edition, mode | Decides whether the verdict can block (Server edition or VBR-managed with application-aware processing) or is advisory. | read-only | Always | V1, V7, V9 (behaviour per edition/mode). Detection method **[UNVERIFIED]** | All | MVP | Verified (edition rules); detection Uncertain (resolve on VMs with each edition) |
| D-2 | Veeam agent service running | A stopped service means no backup. | read-only | Always | Service name **[UNVERIFIED]** | All | MVP | Uncertain until the service name is confirmed from Veeam docs |
| D-3 | Backup target reachable, free space at target | Local drive, SMB share or repository reachable; free space where it can be measured (local, SMB). | read-only | Target known | Discovering the job's target automatically is **[UNVERIFIED]**; fallback: target path in the policy file | Local/SMB targets measurable; VBR repositories and Cloud Connect only reachability | MVP (from policy), later (auto-discovery) | Uncertain |
| D-4 | CBT driver state | Installed or not; pending reboot after install (V6). Information only. | read-only | Workstation/Server | V1, V6 | Not in Free | Later | Verified (reboot need); detection [UNVERIFIED] |
| D-5 | Hook configuration sanity | If the tool runs as a pre-freeze script: its file location is admin-only, and the processing mode is known. | read-only | Hook mode | V2, V3, V9 | Server edition or VBR | MVP | Verified (requirements); reading the mode from Veeam config is [UNVERIFIED] |

### 3B. Repairs (conditional, maintenance mode only)

| ID | Feature | Category | Trigger | Evidence | Priority | Certainty |
|---|---|---|---|---|---|---|
| B1 | `DISM /ScanHealth` | conditional (read-only, but heavy I/O) | A11 says "repairable" or "non-repairable", **or** A12 shows servicing errors **[UNVERIFIED] event list**, **or** the technician asks | S1 ("several minutes") | MVP | Verified |
| B2 | `DISM /RestoreHealth` | conditional; approval-required when interactive; unattended only if policy allows (default **off**, see Q3) | B1 or A11 reports corruption | S1, S3 | MVP | Verified (behaviour). Reboot need **[UNVERIFIED]**: S1 is silent, so treat the outcome as "may need reboot" and re-check A9. |
| B3 | `sfc /verifyonly`, then `sfc /scannow` | conditional; same approval rule as B2 | After B2 succeeds (S3 order), or `/verifyonly` reports violations | S2, S3 | MVP | Verified (order and switches). Reboot need: S2 is silent, so re-check A9. |
| B4 | `chkdsk /scan` (online) | conditional | A5 dirty bit set, NTFS corruption events (3F), or B-series unexplained failures | S4 | MVP | Verified (online, NTFS only). Whether `/scan` alone changes anything on disk is **[UNVERIFIED]**, so it is kept out of check mode. |
| B5 | `chkdsk /spotfix` | approval-required; **never unattended** | B4 found errors | S4 | Later | Verified that it exists. Its lock and downtime behaviour is not described in S4 → Uncertain (resolve on a test VM with a checkpoint). |
| B6 | `chkdsk /f` (scheduled at restart for the system volume) | approval-required; never unattended; **reboot flagged; tool never reboots** | B4 or B5 cannot fix; dirty bit persists | S4, S5 | MVP (schedule + flag only) | Verified (needs lock, otherwise scheduled at restart) |
| B7 | `chkdsk /r` | **never-automate**; documented only as a manual technician action | Not triggered by the tool. If A6/A7 suggest failing media, the correct response is "replace or image the disk", not a surface scan. | S4 ("reads every sector" on HDDs) | Excluded | Verified (cost); SSD benefit or harm **[UNVERIFIED]** |
| B8 | Service recovery | conditional: start a stopped service that should be running (VSS, Veeam agent) **only if** its start type is not Disabled. Never change a start type. | A15 / D-2 finds it stopped | [UNVERIFIED] | MVP | Strongly supported as safe (start only, no configuration change); verify the service list in Stage 4 |

### 3C. Cleanup (maintenance mode only; **never on by default**)

| ID | Item | Category | Rationale | Evidence | Priority |
|---|---|---|---|---|---|
| C1 | Report Storage Sense state and recommend enabling it by policy | read-only (report) | Windows already cleans temp files and the Recycle Bin, and can be managed centrally (S10). Re-implementing it adds risk for little gain. | S10 | MVP |
| C2 | Temp files older than N days (system temp, and user temp of the running account only) | approval-required (interactive); safe-auto in unattended maintenance **only if** policy enables it and free space is below threshold | Age gate (PreFlightCheck pattern, decision 0001). Never other users' profiles. | S10 (temp files are a Storage Sense target) | Later |
| C3 | Delivery Optimization cache via `Delete-DeliveryOptimizationCache` (no `-IncludePinnedFiles`) | approval-required | Supported cmdlet, irreversible but only a cache (S8). Client availability unconfirmed. | S8 | Later; Conditional (cmdlet present on Win10/11 to be confirmed on VMs) |
| C4 | Component store: `DISM /StartComponentCleanup` (without `/ResetBase`) | approval-required; only if A4 is low **and** S7 says "Component Store Cleanup Recommended: Yes" | Windows does this automatically after 30 days (S6). Manual run only skips the grace period. | S6, S7 | Later |
| C5 | `/ResetBase` | **never-automate** (excluded) | Irreversible: installed updates can't be uninstalled (S6) | S6 | Excluded |
| C6 | `SoftwareDistribution` deletion or rename | **never-automate** (excluded) | Microsoft lists it as a last resort for Windows Update faults, and the full reset rewrites BITS/WU service ACLs (S11). It is a Windows Update repair, not backup preparation. | S11 | Excluded |
| C7 | WER report queue and old logs | approval-required | Purpose of each folder must be established file-by-file before deletion (hard rule) | [UNVERIFIED] folder semantics | Later (needs its own evidence row) |
| C8 | Recycle Bin | **never-automate** by the tool | Contents are user files. Storage Sense can do it under user/admin policy (S10). | S10, hard rule | Excluded |
| C9 | Shadow copies, restore points, shadow storage resize | **never-automate** (excluded, hard rule) | Destructive subcommands exist on client Windows (S12). Resizing "may cause shadow copies to disappear" (S26). Veeam relies on VSS (V4). | S12, S26, V4 | Excluded |
| C10 | cleanmgr `/sagerun` / `/verylowdisk` | **never-automate** | Category list is opaque per run (S9) and overlaps C1 to C9, including excluded items | S9 | Excluded |

### 3E. Platform features (needed by everything above; designed in Stage 4)

| ID | Feature | Priority | Note |
|---|---|---|---|
| P1 | Verdict engine (4 statuses, rules in section 4.4) | MVP | A failed or skipped critical check can never produce "Ready". |
| P2 | Command journal: every command, parameters, exit code, stdout/stderr, duration | MVP | Hard rule |
| P3 | Reports: human-readable + JSON, EN/FR | MVP | Format in Stage 4 |
| P4 | Process exit codes, one per status, plus a hook wrapper mapping to 0 / non-zero | MVP | Numbers in Stage 4; mapping policy in D1 |
| P5 | Policy file (thresholds, allowed operations per mode, block behaviour) | MVP | Schema in Stage 4 |
| P6 | Previous-run state (last verdict, counters for trends) | Later | Needed for A7 trends and A12 look-back |
| P7 | Before/after comparison in maintenance mode | MVP | Brief section 8 report contents |

### 3F. Event log entries (A12)

Most of these pages are Windows Server troubleshooting articles. The providers (Storport, Ntfs, Disk, VSS, Kernel-Power) are shared Windows components, so applying them to Windows 10/11 is **Strongly supported**, not Verified.

| Event (log: System unless noted) | Meaning (Microsoft wording) | Severity in verdict | Source | Certainty |
|---|---|---|---|---|
| Ntfs 55, 98 (also 50, 140) | 55: "The file system structure on the disk is corrupt and unusable." 98: volume "needs to be taken offline to perform a Full Chkdsk." | **Critical** if on a backed-up volume within the look-back window; triggers B4 | S20 | Strongly supported |
| Disk 51 | "An error was detected on device ... during a paging operation." | Advisory; critical if repeated (threshold = engineering choice) | S21 | Strongly supported |
| Disk 7 | Mentioned only in passing ("DISK error (Event ID 7, 9, 11, 51...)") | Advisory | S21 (passing mention only) | Uncertain (no Microsoft definition opened) |
| Storport 129, 153 | 129: Storport "times out a request to the disk" and issues a reset; 153: miniport "times out a request" | Advisory; critical if repeated | S20 | Strongly supported. stornvme 129 not documented: Uncertain. |
| VSS 8193 | "Unexpected error calling routine ..." Microsoft also says it "should not be considered a critical failure" in at least one case | Advisory (the writer state from A13 is the authoritative signal) | S22, S23 | Strongly supported (sources disagree on severity; this is why it stays advisory) |
| VSS 8194, 12289, 12292, 12293, 13; volsnap 25, 36 | No Microsoft page opened that defines them | Not used in MVP | none | **[UNVERIFIED]**; excluded until a Microsoft page is found |
| Kernel-Power 41 | "The system has rebooted without cleanly shutting down first." | Advisory; a reason to look at A5 | S24 | Strongly supported |
| 6008 | "an improper or dirty shutdown" | Advisory | S24 (provider name "EventLog" not stated on the page: [UNVERIFIED]) | Strongly supported |

Why VSS shadow storage matters, even though the tool never touches it: when shadow storage runs out, "Shadow copies for the volume are deleted, beginning with the oldest shadow copy" (S25). Microsoft also notes that resizing the storage association "may cause shadow copies to disappear" (S26). That is evidence for keeping `resize shadowstorage` out of the tool (C9, R1) and for reporting low shadow-storage headroom (A14) as advisory.

---

## 4. Major decisions: primary recommendation and alternatives

### D1. Veeam integration (how the verdict reaches the backup)

**Primary: two-step check.**
1. A **full check** runs as a scheduled task 30 to 60 minutes before the backup window (engineering choice). It writes the verdict and JSON report to an admin-only folder.
2. Where a hook exists (Server edition, or VBR with application-aware processing), a **fast gate** runs as the pre-freeze script. It re-checks only volatile items: pending reboot (A9), servicing in progress (A10), free space (A4), dirty bit (A5). It reads the full check's verdict and accepts it only if it is fresh (default ≤ 2 hours; engineering choice). It finishes well inside Veeam's 10-minute limit; target ≤ 60 s.
3. On Free and Workstation, step 2 does not exist and the verdict is advisory (decision 0001).

- *Why:* Veeam allows 10 minutes, the job can't be stopped while the script runs, and the script runs right before the snapshot (V2, V7). A full check with event-log queries, DISM CheckHealth and VSS listings adds risk and time exactly there. Splitting keeps the heavy reads away from the snapshot.
- *Pros:* fast hook; the full report is ready before the job starts; same full check on every edition.
- *Cons:* two moving parts. The verdict can go stale (mitigated by the freshness limit, and by re-checking volatile items).
- *Risks:* a stale or tampered verdict file (R12); clock skew between the two steps.
- *Verify:* a test job with "Require successful script execution", where a forced "Not recommended" verdict must stop the job and a fresh "Ready" must let it run (Hyper-V checkpointed VM, Server edition trial).

**Hook exit mapping (policy, default recommended):** exit 0 for Ready and Ready with warnings; for **Not recommended** and **Assessment incomplete**, exit 0 by default as well (log and report, do not block). Non-zero only if the owner's policy sets `block-on: NotRecommended` (and optionally `AssessmentIncomplete`).
I am challenging an implicit assumption here: that a bad verdict should stop the backup. A skipped backup is itself a data-protection failure, and Veeam already fails the job on real VSS or snapshot errors. Blocking should be an explicit per-environment choice. This is open question Q1.

**Alternative 1: the full check inside the pre-freeze hook.** Simpler, with one source of truth and no staleness. It would be better if the full check reliably runs in under about 2 minutes on the slowest supported hardware. Not primary: the 10-minute ceiling, no cancellation, and VSS queries right before the snapshot (R11) are all unmeasured.

**Alternative 2: scheduled task only, advisory everywhere.** It works on all editions, and the tool can never block a backup. It would be better if the owner never wants blocking. Not primary because it throws away the one real enforcement point that Server and VBR offer.

**Alternative 3: RMM-driven** (the RMM runs the check and reads the exit code). Better for fleets that already have an RMM policy engine. It is a deployment option on top of the primary, not a replacement, because the RMM's timing relative to the Veeam job is not controlled.

### D2. DISM (B1, B2)

**Primary:** check mode runs only `/CheckHealth` (A11), and only if its measured runtime fits the budget. Maintenance runs `/ScanHealth` when CheckHealth is not "healthy" or when the technician asks. It runs `/RestoreHealth` only when ScanHealth reports corruption, with interactive approval, or unattended only when policy allows. Then A9 is re-checked and any reboot need is flagged.
- *Source:* use the default (Windows Update / Features on Demand) unless policy sets a `/Source` path with `/LimitAccess` (S1), for networks without Windows Update access.
- *Verify:* CheckHealth reports healthy afterwards, and the DISM exit code and log are captured.
- *Cost:* several minutes of heavy I/O for ScanHealth (S1); RestoreHealth may download content.

**Alternative:** always run `/RestoreHealth` in maintenance ("it does nothing if healthy"). Rejected: it adds I/O and possible downloads with no detected trigger, which contradicts decision 0001 (repairs only on a detected condition).

### D3. SFC (B3)

**Primary:** `sfc /verifyonly` first, as a diagnostic. `sfc /scannow` only after DISM has repaired the store (S3 order), or when `/verifyonly` finds violations. Then re-check A9.
**Alternative:** `/scannow` directly. That is fewer steps, but it changes files without first showing what is wrong, and the brief requires a preview before each change. No other real alternative.

### D4. CHKDSK (B4 to B7)

**Primary:** check mode uses only the dirty bit (A5) and NTFS events (3F), with no chkdsk run. Maintenance runs `chkdsk /scan` when A5 or 3F triggers it. If errors are found, it offers `/spotfix` (interactive only) or schedules `/f` at the next restart (interactive only), and flags the reboot. It never runs `/r`.
- *Why:* `/f` and `/r` need a lock and become a restart-time operation on the system volume (S4). `/r` reads every sector (S4). A failing disk needs replacement, not a scan.
- *Verify:* the dirty bit clears after the restart; chkdsk exit code 0 or 1 (S4); events after the restart.

**Alternative:** `chkdsk /scan` in check mode as an extra signal. Not primary until it is proven not to modify anything and to fit the budget (B4 certainty).

### D5. Component store cleanup (C4, C5)

**Primary:** report only (S7 fields), and rely on Windows' automatic task (S6). Offer `StartComponentCleanup` without `/ResetBase` only when free space is low **and** S7 recommends cleanup, with approval. Never `/ResetBase`.
**Alternative:** run StartComponentCleanup routinely in maintenance. Rejected: it duplicates a task Windows already runs, and it shrinks rollback options for 30 days for little space (S6).

### D6. Windows Update cache (C6)

**Primary:** excluded. Report Windows Update health signals (A9, A10) and point the technician to Microsoft's procedure (S11).
**Alternatives:** none worth listing. Every variant is either the last-resort reset in S11 or an undocumented partial deletion.

### D7. Temp, Delivery Optimization, WER (C2, C3, C7)

**Primary:** not in MVP. C1 (report Storage Sense) covers the need with a Microsoft-managed mechanism. Add C2 and C3 later behind approval, after their own evidence rows. Decision 0001 already found that cleanup before backup mostly just shrinks the backup.
**Alternative:** age-gated temp cleanup in MVP (ported from PreFlightCheck). Better if free-space failures are common in the owner's fleet; the owner should say so (Q5).

### D8. Service recovery (B8)

**Primary:** start a stopped critical service only if its start type is Manual or Automatic. Never change a start type or any service configuration. Re-query the status afterwards and report the result.
**Alternative:** also set Automatic start for services found Disabled. Rejected: a Disabled service is an administrator's decision, and changing it is configuration drift.

---

## 5. Execution workflow

### 5.1 Changes from the owner's 8-step draft

Draft: Review → Assessment → Repair Preview → Repair → Cleanup Preview → Cleanup → Final Review → Readiness.

1. **Split into two modes** (decision 0001). Check mode = Assessment → Readiness. Maintenance mode holds the Repair and Cleanup steps.
2. **Add a Reboot step** between changes and the final check, performed by a human or the owner's existing patch tooling, never by this tool.
3. **Final Review becomes a full fresh check**, not a re-read of earlier results. The verdict comes only from that check.
4. **Add the hook gate** (D1) as a separate, minimal step at backup time.

### 5.2 Check mode (read-only; the default)

1. **Preflight (critical):** OS supported (A1), elevated (A3), log and report folders writable, policy file valid. Any failure → **Assessment incomplete**; stop the checks that depend on it, but still write whatever report can be written.
2. **Collect:** A1 to A19 and D-1 to D-5, each with its own timeout. A check that times out or errors is recorded as **skipped** with the reason.
3. **Evaluate:** apply the verdict rules (5.4).
4. **Report:** human-readable + JSON + process exit code (P3, P4).

No step changes anything. Repairs are only **recommended** in the report, with the trigger that justified each.

### 5.3 Maintenance mode (opt-in)

1. **Full check** (5.2), to establish triggers and a "before" snapshot.
2. **Plan:** build the list of triggered operations (section 3B/3C) allowed by the policy and the mode (interactive / unattended).
3. **Preview:** show or log each planned operation: command, reason (trigger and evidence ID), expected duration, reboot risk. In interactive mode, ask for confirmation of each approval-required item. In unattended mode, skip and report every item not on the allow-list (5.6).
4. **Execute one at a time**, in this order: B8 → B1 → B2 → B3 → B4 → (B5/B6) → cleanup. After each operation, **verify** (the re-check named in the feature row). If verification fails or is inconclusive, stop the dependent operations and record the failure.
5. **Reboot gate:** if any operation flagged a reboot, or A9 is now true, end with status "reboot required". **The tool does not reboot.**
6. **After the reboot** (by a human or patch tooling): run a fresh full check. Only that check produces the verdict used for the backup.

### 5.4 Verdict rules (draft; exact mapping fixed in Stage 4)

Each check has a severity: **critical** or **advisory**.

| Status | Rule |
|---|---|
| **Assessment incomplete** | Any critical check failed to run, timed out or was skipped; or preflight failed. Overrides everything except "Not recommended" (below). |
| **Not recommended for backup** | Any critical check ran and found a blocking condition. If critical checks were also skipped, the report shows both, and the status is "Not recommended" because a known blocking condition is the stronger signal. |
| **Ready with warnings** | All critical checks ran and passed, and at least one advisory check found an issue or was skipped. |
| **Ready for backup** | All critical checks ran and passed; no advisory issues. |

Proposed **critical** checks, each with its blocking condition:

- A1: unsupported OS.
- A3: not elevated (preflight).
- A4: system volume or a backed-up volume below the hard free-space threshold.
- A5: dirty bit set on a backed-up volume.
- A6: disk Unhealthy.
- A9: pending reboot.
- A10: servicing in progress.
- A11: CheckHealth says non-repairable.
- A13: a VSS writer in a failed state.
- D-1: Veeam not installed.
- D-2: Veeam service not running.
- D-3: target unreachable, when the target is known.

Everything else is advisory. Each assignment is open to owner review (Q2). In particular, I propose pending reboot as critical: changes waiting for a reboot (S18, S19) mean the on-disk state is not what will be running after restart. That is **Strongly supported** reasoning, not a documented Veeam requirement.

### 5.5 Critical prerequisites (stop conditions)

| Prerequisite | If it fails |
|---|---|
| Supported OS (A1) | Stop; Assessment incomplete; report says "unsupported OS". |
| Elevated (A3) | Stop; Assessment incomplete. |
| Log/report folder writable | Try a fallback folder; if that also fails, write to stdout and return Assessment incomplete. |
| Policy file valid | Stop; Assessment incomplete (never fall back to permissive defaults). |
| Maintenance only: a fresh full check succeeded | No repairs. |
| Maintenance only: no backup job running | No repairs. Detection method **[UNVERIFIED]**. |

### 5.6 Unattended mode allow-list (default policy)

| Operation | Unattended default |
|---|---|
| All read-only checks (3A, 3D) | Allowed |
| B1 DISM ScanHealth | Allowed (read-only, I/O heavy) |
| B2 DISM RestoreHealth, B3 SFC scannow | **Not allowed** unless the policy enables them (Q3) |
| B4 chkdsk /scan | Allowed in maintenance only |
| B5 /spotfix, B6 /f, B7 /r | Never |
| B8 service start | Allowed (start only) |
| C1 report | Allowed |
| C2, C3, C4 | Not allowed unless the policy enables them, and never in MVP |
| C5 to C10 | Never (excluded) |
| Reboot | Never |

### 5.7 Safe cancellation

"Safe" = after cancellation the system is in a state Windows itself supports, and the report states exactly what ran, what completed and what was interrupted.

| Operation | On cancel |
|---|---|
| Read-only checks | Stop at once; mark the remaining checks skipped → Assessment incomplete. |
| DISM ScanHealth / CheckHealth | Read-only; may be stopped. |
| DISM RestoreHealth | **Do not kill.** Let it finish or reach its own timeout; record "cancel requested". Whether interrupting it is harmful is **[UNVERIFIED]**; until tested, assume it is. |
| SFC scannow | Do not kill. S3: "Do not close this Command Prompt window until the verification is 100% complete." |
| chkdsk /scan | Online; stopping it is assumed safe **[UNVERIFIED]**; test on a checkpointed VM. |
| chkdsk scheduled /f | Scheduling can be undone before the restart **[UNVERIFIED]** (`chkntfs /x` is the usual method); otherwise it runs at boot. |
| Service start | Atomic; nothing to cancel. |
| Hook gate | Cannot be cancelled once Veeam started it (V2); hence the ≤ 60 s design target. |

### 5.8 Time budgets (engineering choices; owner to confirm)

| Run | Target | Hard cap | Basis |
|---|---|---|---|
| Hook gate | ≤ 60 s | 3 min | Veeam waits 10 min and the job can't be stopped (V2); keep a large margin |
| Full check | ≤ 3 min | 10 min | Must finish before the backup window; CheckHealth runtime to be measured (A11) |
| Maintenance | ≤ 60 min, excluding reboot | 120 min | ScanHealth takes "several minutes" (S1); finish at least 2 h before the backup window to allow the reboot and the fresh check |

A run that hits its hard cap stops starting new operations, lets running non-cancellable ones finish (5.7), and reports Assessment incomplete or "maintenance incomplete".

### 5.9 Logging and verification

- Every external command: full command line, start time, duration, exit code, stdout and stderr (raw, plus the parsed result), and the account it ran under.
- Every change operation has a named verification step (see the feature rows). A verification that cannot run is **inconclusive**, and "inconclusive" is never reported as success.
- Raw outputs are kept with the report as diagnostic evidence; retention is set by the policy file (Stage 4).

---

## 6. Risk register

Likelihood and impact: L = low, M = medium, H = high. Residual = risk after mitigation.

| # | Risk | Likelihood | Impact | Mitigation | Residual |
|---|---|---|---|---|---|
| R1 | **Data loss** through cleanup (user files, shadow copies, restore points, recovery partitions) | L | H | Cleanup off by default; excluded items C5 to C10; no deletion without an established purpose; never `vssadmin delete`/`resize`; user profiles other than the running account untouched; preview + journal | L |
| R2 | **Unbootable system** (component store, chkdsk, interrupted repair) | L | H | No `/ResetBase`; never delete WinSxS files (S6); no `/r`; repairs only on a trigger, in maintenance, not before a backup; non-cancellable operations left to finish (5.7); destructive tests only on checkpointed VMs | L |
| R3 | **Failed or inconsistent backup caused by the tool** (I/O or repairs right before the snapshot; hook delays) | M | H | Check mode is read-only; repairs only in maintenance hours ahead; hook gate ≤ 60 s; heavy reads moved out of the hook (D1) | L |
| R4 | **SSD wear** from repeated runs | L | M | No `/r`, no routine ScanHealth or RestoreHealth, no routine cleanup; check mode only reads; ~3 runs/week × read-only checks. Actual wear impact **[UNVERIFIED]**; A7 reports wear where available. | L |
| R5 | **Reboot during the backup window** | L | H | Tool never reboots; reboot-needing operations are flagged and only scheduled with interactive consent (B6); maintenance must end ≥ 2 h before the window | L (depends on the human or patch tooling respecting the flag) |
| R6 | **Security features weakened** | L | H | No operation changes Defender, BitLocker, firewall, UAC or policies; A8 and A16 are read-only; B8 never changes a start type; code review rule: any write outside the tool's own folders needs an evidence row | L |
| R7 | **Running unattended without consent** | M | M | Default = check mode only; maintenance and every non-read-only operation need an explicit policy setting; the unattended allow-list (5.6) is enforced in code and reported | L |
| R8 | **Unsupported hardware or OS** | M | M | A1 gates everything; unsupported → Assessment incomplete, no repairs; storage checks tolerate missing providers and blank counters (S13, S14) and report "unknown" instead of guessing | L |
| R9 | **False "Ready" verdict** | M | H | Skipped or failed critical check can never give Ready (5.4); parse failures count as failures, not passes; the report always states that a healthy system is not proof of a restorable backup; test cases with every critical check forced to fail or skip | M (the tool cannot see everything that can fail a backup, e.g. repository-side faults) |
| R10 | **Localized command output misparsed** (French vssadmin, chkdsk, DISM text) | H (FR is in scope) | H (feeds R9) | Prefer exit codes and non-localized interfaces; where text must be parsed, a parse failure → check failed, not passed; FR test VM required | M until tested |
| R11 | **VSS queries interfere with the job's own snapshot** | Uncertain | M | Keep `vssadmin list writers` out of the hook gate (D1); test on a VM: hook + job with application-aware processing | Uncertain (resolve by test) |
| R12 | **Privilege escalation through the hook or a tampered verdict file**: the pre-freeze script runs as Local System (V3) | M if installed in a user-writable folder | H | Install under an admin-only folder; the tool checks its own folder ACLs and the verdict-file ACLs at start, and refuses to run otherwise (D-5); code signing (Stage 4) | L |
| R13 | **Stale verdict** used by the hook | M | M | Freshness limit; volatile items re-checked in the gate; the report shows the full check's age | L |
| R14 | **Sensitive data in reports** (user names, paths, device names) | M | L to M | Document what is collected; no file contents; reports stored with admin-only ACLs; the policy can redact user names | L |
| R15 | **Tool hang or timeout** blocks the job (hook) or overruns the window | M | M | Per-check timeouts; hard caps (5.8); hook gate runs only fast checks | L |

---

## 7. Open questions for the owner

| # | Question | My recommendation |
|---|---|---|
| Q1 | Should "Not recommended" (or "Assessment incomplete") **block** the Veeam job by default, where a hook exists? | No. Default: never block; blocking is a policy setting per environment (D1). |
| Q2 | Do you accept the critical/advisory split in 5.4, especially "pending reboot = critical"? | Yes as listed; revisit after the first VM tests. |
| Q3 | May unattended maintenance run DISM RestoreHealth and SFC scannow when triggered? | Default off; allow per policy for fleets without on-site technicians. |
| Q4 | Time budgets in 5.8 (hook ≤ 60 s, check ≤ 3 min, maintenance ≤ 60 min, ending ≥ 2 h before the window): acceptable? | Yes, as starting values to measure against. |
| Q5 | Are free-space failures common enough in your fleet to put age-gated temp cleanup (C2) in MVP? | No, unless you have evidence they are; rely on Storage Sense (C1). |
| Q6 | Backup target: is it acceptable that MVP reads the target path from the policy file instead of discovering it from Veeam's configuration? | Yes; auto-discovery later, once a documented method is found. |
| Q7 | Default free-space thresholds (e.g. warn < 15 %, block < 5 % or < 10 GB on the system volume)? | Owner decision; no source sets them. I will label them as engineering choices. |
| Q8 | Test lab: can you provide or approve Hyper-V VMs for Win10 22H2 and Win11 (Home, Pro, Enterprise, EN and FR), plus a Veeam Agent Server-edition trial and a VBR instance? | Needed to resolve most Uncertain items above. |

## 8. Uncertain items and what resolves them

| Item | Resolution |
|---|---|
| CheckHealth runtime (A11) | Measure on each test VM; keep it in check mode only if it is well inside the budget |
| BitLocker cmdlet on Home (A8) | Run `Get-BitLockerVolume` and `manage-bde -status` on a Home VM |
| Servicing-in-progress detection (A10) | Find a documented Windows Update Agent interface, or test during an update |
| Localized output (A13, A14, R10) | FR VM; prefer non-localized interfaces in Stage 4 |
| Veeam edition, service name, job target, hook mode detection (D-1 to D-5) | Veeam Help Center pages on the agent's configuration and CLI, plus VMs with each edition |
| Pending-reboot registry keys for CBS and Windows Update (A9) | A Microsoft page naming them; until then they are labelled [UNVERIFIED] in code and report |
| Reboot need after RestoreHealth / SFC (B2, B3) | Re-check A9 after each run; test on VMs |
| chkdsk `/scan` side effects, `/spotfix` downtime (B4, B5) | Checkpointed VM tests |
| VSS queries during the pre-freeze window (R11) | VM test with a Server-edition job |
| Third-party antivirus status (A16) | Find a documented Security Center interface; test with one third-party product |

## 9. Decisions to record on approval

On "go", I will add `docs/decisions/0002-stage-3-...md` with: the D1 integration model and hook mapping (per Q1), the critical-check list (Q2), the unattended allow-list (Q3), the time budgets (Q4), and the exclusions C5 to C10 and B7.
