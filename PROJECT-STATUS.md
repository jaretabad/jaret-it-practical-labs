# Jaret IT Practical Labs — Current Project Status

Last updated: 2026-12-29

## Purpose and authority

This file is the **sole repository authority for detailed current operational state** across Jaret's IT, Cloud, Systems Administration, Identity, SaaS, Support Operations, and Cybersecurity learning portfolio.

Use the Source-of-Truth order defined in `docs/PROJECT-CONTINUITY-PROTOCOL.md`. Directly verifiable system state takes precedence when available. This file summarizes the current checkpoint after that verification.

Do **not** duplicate module-by-module current progress in `README.md` or `ROADMAP.md`. Those documents should reference this file instead.

## Canonical repository

- Repository: `jaretabad/jaret-it-practical-labs`
- Default branch: `main`
- Visibility: public
- `PROJECT-CONTEXT.md` may exist locally and is intentionally excluded from Git.
- Directly verified Git/system/platform state overrides this summary if they conflict.

## Professional direction

Primary journey:

**Jaret Cloud & Systems Administration Journey — Microsoft 365, Azure, Identity & SaaS**

Current progression remains:

IT Support foundations → Windows troubleshooting → Networking → Operating Systems → Enterprise Identity → Microsoft 365 / Entra ID → Endpoint Management → Azure → SaaS Administration → Security / Cybersecurity.

All portfolio work must remain clearly represented as hands-on learning, self-directed labs, or simulated enterprise work rather than production employment experience.

## Current learning checkpoint

### Completed

- Lab 01 — Windows Diagnostic Toolkit
- Lab 02 — Network Troubleshooting Casebook
- Google IT Support Professional Certificate — Course 1: Technical Support Fundamentals
- Google IT Support Professional Certificate — Course 2: The Bits and Bytes of Computer Networking
- Google IT Support Professional Certificate — Course 3: Operating Systems and You: Becoming a Power User
  - Module 1 — Basic Commands: **Completed**
  - Module 2 — Users and Permissions: **Completed**
  - Module 3 — Package and Software Management: **Completed**

### Active

- Module 01 — Enterprise Identity & Microsoft Cloud Foundations
  - **Current temporary priority while Coursera subscription access is unavailable.**
  - Continue toward Lab 03 using the owner-approved immersion pilot: introduce an identity lifecycle scenario with fictional data, then teach the concepts and safe local practice needed for each step.
  - No Microsoft 365 tenant, Azure subscription, paid license, or cloud resource is authorized by this change.

### Paused / awaiting Coursera access

- Google IT Support Professional Certificate — **In Progress / Temporarily Paused**
- Course 3 — Operating Systems and You: Becoming a Power User
  - Modules 1–3 remain **Completed**.
  - Module 4 remains the next Coursera module and should resume from that checkpoint when access is restored.
  - Do **not** restart Modules 1–3.

### Planned / not started

- Lab 03 — Enterprise Identity Lifecycle & Access Control Simulation
- Mini-Module S1 — Microsoft Excel for IT Support Operations
- Lab S1 — Help Desk Ticket Lifecycle Simulation

## Course 3 checkpoint detail

### Module 1 — Basic Commands — Completed

Completion included:

- coursework / lesson study;
- graded review;
- Qwiklabs practical activities;
- glossary review; and
- final Module 1 study PDF, reviewed as a private study artifact.

Routine guided Qwiklabs were intentionally not promoted into standalone public portfolio projects.

### Module 2 — Users and Permissions — Completed

User-confirmed closeout includes:

- Windows users, administrators, groups, passwords, account lifecycle, and file permissions;
- Linux users, `root` / `sudo`, passwords, account lifecycle, file permissions, `chmod`, `chown`, and `chgrp`;
- SetUID, SetGID, and Sticky Bit;
- Mobile Users and Accounts;
- Windows ACL / DACL / SACL concepts;
- `ICACLS` practical work in Qwiklabs;
- Module 2 glossary review;
- module review / quiz work; and
- final Module 2 Study PDF created and reviewed as a private study artifact.

### Module 3 — Package and Software Management — Completed

Completion was recovered and reconciled after the final portion was accidentally finished in a separate ChatGPT conversation.

Verified study coverage includes:

- Windows software packages: EXE, MSI, APPX, Windows Installer, installer switches, Process Monitor / Sysinternals, Orca, Registry/files/process behavior, PowerShell PackageManagement, and archives/compression;
- Windows package dependencies: DLLs/shared libraries, DLL conflicts, private DLLs, .NET assemblies/GAC, manifests, side-by-side assemblies, and WinSxS concepts;
- Linux package management: `.deb`, `dpkg`, APT, repositories, dependency handling, install/remove/purge/query concepts, and Debian vs Red Hat package families;
- Linux archives: `tar`, `gzip`, `.tar`, `.tar.gz`, create/extract/list workflows, and core `tar` flag recognition;
- mobile software distribution: APK, AAB, IPA, app stores, sideloading, sandboxing, Apple/Android managed distribution, MDM/UEM, and mobile storage troubleshooting;
- Windows devices/drivers: Hardware IDs, Plug and Play, Device Manager, driver sources, update/rollback, and driver trust/signature concepts;
- Linux devices/drivers: `/dev`, character vs block devices, `udev`, `lspci`, `lsusb`, `lsscsi`, `lsmod`, `modprobe`, `dmesg`, CUPS, `lpadmin`, and PPD recognition;
- Windows operating-system updates: Windows Update Client service, update categories, security severity framing, automatic/manual updates, and cumulative updates;
- Linux operating-system updates: kernel responsibilities, Ubuntu Update Manager, `apt-get update` / `apt-get upgrade`, `apt update` / `apt upgrade`, kernel updates, and reboot/verification concepts;
- glossary review for Module 3 terminology; and
- final review / quiz concepts including APPX, `dpkg -i`, app stores, `Compress-Archive`, `Install-Package`, APT, Chocolatey source syntax, Hardware IDs, Windows device detection, Linux `/dev` character/block devices, security patches, the Linux kernel, cumulative updates, and `sudo apt update`.

Practical-reinforcement integrity:

- the APT / Suricata / tcpdump workflow is preserved only as a **course exemplar / optional practice reference**;
- it is **not** claimed as a personally executed hands-on or portfolio lab without separate execution evidence;
- no filler standalone portfolio project was created merely to satisfy a lab count.

Final Study PDF closeout:

- the initially generated Module 3 Study Guide was audited against the real completed Module 3 work;
- omissions and inconsistencies were corrected, including operating-system updates, Linux archives, package-dependency detail, Linux device/driver tooling, mobile storage, quiz anchors, glossary coverage, and the practical-lab labeling issue;
- the corrected PDF was rendered and visually QA-reviewed across all 17 pages;
- no clipped text, broken glyphs, overlap, or unresolved pagination defect remained in the final review;
- the corrected Module 3 Study Guide is a **private study artifact**, not public portfolio evidence.

Module 3 is therefore **Completed**.

## Instruction architecture checkpoint

The project uses a two-layer ChatGPT instruction model:

- **Local ChatGPT Project Instructions** — compact always-loaded bootstrap only;
- **`docs/CHATGPT-PROJECT-INSTRUCTIONS.md`** — extended version-controlled canonical ChatGPT operating policy.

The extended policy contains durable teaching, practical-reinforcement, troubleshooting, PDF, privacy, Git, device, career, and paid/cloud-resource rules so future improvements no longer need to consume the limited local Project Instruction space.

Progressive context loading is the default for meaningful ChatGPT work:

`Local bootstrap → verify current state → PROJECT-STATUS.md → extended ChatGPT policy → relevant canonical documents only`

## Current operating priority

Coursera Course 3 is temporarily paused because paid platform access is currently unavailable. This is an access blocker, not a course reset or abandonment.

The immediate learning priority is now:

**Module 01 — Enterprise Identity & Microsoft Cloud Foundations**

Temporary operating sequence:

`Course 3 Modules 1–3 completed → Course 3 Module 4 paused for access → Module 01 active → Lab 03 planned`

When Coursera access is restored, resume Course 3 from Module 4 without repeating completed modules. Re-evaluate the exact interleaving with Module 01 at that checkpoint rather than discarding completed Module 01 progress.

Complementary track:

`Mini-Module S1 → Lab S1`

The Support Operations Track may receive limited parallel study time, but it should not displace Module 01 or the eventual continuation of Course 3 unless the roadmap is intentionally changed.

## Learning-method pilot checkpoint

- **AI-Assisted Technology Immersion — four-week pilot:** owner approved on 2026-12-29; Ready to Start, not yet evaluated or permanently adopted. Start the four-week clock at the first actual learning session; record the start and review checkpoint then.
- Keep Module 01 / Lab 03 as the main learning priority and retain the Coursera pause. The complementary AI & Intelligent Automation track remains planned; begin its foundational learning only when recorded as started. Use the flexible allocation in `ROADMAP.md` and the teaching method in `docs/CHATGPT-PROJECT-INSTRUCTIONS.md`.
- Owner-identified learning gap: familiar with terms from AI-assisted product work, but wants to understand and independently apply HTTP requests/responses, APIs, JSON payloads, webhooks, authentication, error handling and related integration fundamentals. Do not infer implementation competence from familiarity or product milestones.
- Initial complementary exercise: map a fictional service-request event and inspect a sample HTTP request/response and JSON payload; progress to a reversible local/mock integration only when prerequisites are verified. No external service activation, production connection, API keys, client data or paid consumption.
- Review observable competence during the pilot: explain the data flow and risks, predict outcomes, troubleshoot a changed/failing scenario, verify results, and repeat with fewer hints. Record meaningful progress and gaps here without marking unperformed work completed. Review at the end of four weeks before deciding whether to adopt or adjust the method.

## Cloud and paid-resource status

At this checkpoint:

- No Microsoft 365 tenant has been created for Module 01.
- No Azure subscription or paid Azure resource has been intentionally created for Module 01.
- No paid cloud licensing decision should be made without evaluating current price, recurring charges, practical learning value, portfolio value, safer alternatives, monitoring, and cleanup / deletion plan.

Update this section when the real account/resource state changes.

## Portfolio evidence standards

- Never publish passwords, tokens, API keys, tenant IDs, subscription IDs, personal identifiers, private network values, raw sensitive logs, or secrets.
- Keep private/raw evidence separate from reviewed public artifacts.
- Claim only skills and results that were actually performed, validated, documented, and can be explained.
- Do not present labs, Qwiklabs, simulations, or self-directed projects as production employment experience.
- Preserve completed labs and study artifacts; do not redo them unless a later task genuinely requires a targeted refresh or extension.

## Complementary portfolio checkpoint — Real-World IT Case Studies

- Owner-approved complementary category: [Real-World IT Case Studies](case-studies/README.md).
- [RW-01 — Windows Endpoint Security & Browser Redirection](case-studies/01-endpoint-security-browser-redirection.md): real personal endpoint case; operational remediation completed and targeted final audit passed 10/10 checks on 2026-12-27. Root cause remains unproven; private raw evidence stays outside Git.
- This milestone does not mark any course, module, lab or enterprise security technology completed. The immediate learning priority and paused Coursera checkpoint below are unchanged.

## Immediate next action

Continue **Module 01 — Enterprise Identity & Microsoft Cloud Foundations** in its dedicated operational conversation using a fictional employee identity lifecycle scenario. Start with the conceptual prerequisites required for the first safe practice; prepare toward the existing Lab 03 without starting or renumbering it prematurely.

**Next safe complementary step:** begin with a short, guided HTTP/API/JSON and webhook example using fictional data only, checking comprehension before introducing local implementation or authentication. No paid/cloud resources. Keep Course 3 Module 4 paused at its existing checkpoint until access is restored.

## Documentation update rule

Update this file when a material current-state change occurs, including:

- a course, module, lab, or meaningful study block starts or completes;
- the immediate next action changes;
- a roadmap priority materially changes;
- a paid/cloud resource is created, removed, or becomes financially relevant;
- a meaningful repository milestone is published;
- a new track is activated or retired; or
- a current safety/privacy constraint changes.

Do not update `README.md`, `ROADMAP.md`, or durable governance files merely to mirror routine current progress.
