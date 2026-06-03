# Inside the Claude Sandbox: A Complete Technical Reference

*A ground-up look at the compute environment Claude uses when building code and files for you.*

---

## Overview

Every time Claude builds code, generates a document, runs a script, or processes a file, it does so inside a temporary Linux virtual machine. This machine spins up at the start of your conversation and is permanently destroyed when it ends. Nothing persists on the local filesystem between sessions. The environment is purpose-built to be capable, isolated, and reproducible.

This document covers that environment in full: what hardware it runs on, how its filesystem is organized, what languages and tools are pre-installed, how security is enforced, and how networking is controlled.

---

## Part 1: Conceptual Overview

### What the sandbox is

The Claude sandbox is an **ephemeral, per-conversation compute environment**. Think of it as a disposable computer that exists purely to serve one conversation. At session start it is freshly provisioned. At session end it is gone.

Key properties:

- **Isolated.** Outbound network access is restricted to a specific allowlist. There is no inbound network surface at all.
- **Stateless by default.** The local filesystem resets between conversations. The only durable I/O flows through cloud-backed mount points.
- **Root-privileged inside the VM.** Claude runs as `uid=0` (root) within the virtual machine, but this is bounded by the hypervisor layer below, not by Linux user permissions.
- **Skill-augmented.** Anthropic pre-mounts read-only "skill" guides that give Claude curated best practices for building specific file types.

### Why it is designed this way

The design reflects a deliberate trade-off. Rather than relying on OS-level sandboxing (seccomp filters, restricted users, capability dropping), Anthropic uses a Firecracker microVM as the hard boundary. This means each session gets a fully isolated kernel, not just a container. The OS-level restrictions that would matter in a shared environment are redundant here, so they are intentionally omitted in favor of simplicity and the stronger guarantee that the hypervisor provides.

---

## Part 2: Physical Specifications

These are the actual hardware and system-level parameters of the VM, confirmed by live inspection.

### Compute

| Component | Value |
|---|---|
| Hypervisor | Firecracker (AWS microVM technology) |
| Kernel | Linux 6.18.5, x86_64, PREEMPT_DYNAMIC |
| CPU | 1x Intel Xeon @ 2.80 GHz (1 core, 1 thread) |
| RAM | 3.9 GB total, approximately 3.7 GB available |
| Swap | None |
| Disk | 252 GB virtual block device (/dev/vda, ext4), approximately 10 GB free |

### Operating system

- **Distribution:** Ubuntu 24.04.4 LTS (Noble Numbat)
- **Init system:** `/process_api` (a custom Firecracker-init binary, not systemd)
- **Hostname:** `vm`
- **User:** `root` (uid=0, gid=0)

The absence of systemd is significant. There are no background daemons, no service managers, and no D-Bus. The machine boots into a single custom init process, and Claude runs within that.

---

## Part 3: Filesystem Layout

The filesystem has two distinct zones: a local, ephemeral scratch area and a set of remote-backed mount points that bridge to durable cloud storage.

### Local filesystem

| Path | Purpose | Access |
|---|---|---|
| `/home/claude/` | Claude's working scratch space where files are built | Read/Write |
| `/tmp/` | Temporary files, compiler caches, rclone config | Read/Write |
| `/` (root) | Full Ubuntu system installation | Read/Write |

### Remote-backed mounts (rclone via FUSE)

These mounts connect the ephemeral VM to persistent cloud object storage. Each is scoped to the current conversation via a unique filesystem ID.

| Path | Purpose | Access | Cache TTL |
|---|---|---|---|
| `/mnt/user-data/outputs/` | Files Claude produces for the user | Read/Write | 1 hour |
| `/mnt/user-data/uploads/` | Files the user uploads to the conversation | Read-Only | 1 second |
| `/mnt/transcripts/` | Conversation history | Read-Only | 10 seconds |
| `/mnt/user-data/tool_results/` | Results from tool invocations | Read-Only | 3 seconds |

The cache TTL values are intentional. Outputs are cached long because they are written once and do not change. Uploads are cached for just one second so that any file you add mid-conversation becomes visible almost immediately.

### Read-only skill mounts (squashfs)

| Path | Purpose |
|---|---|
| `/mnt/skills/public/` | Anthropic's production skill guides |
| `/mnt/skills/examples/` | Operator-loadable example skill templates |

These are mounted as compressed, read-only squashfs block devices. They contain SKILL.md instruction files, helper Python scripts, XML schemas, font bundles, and other assets that guide Claude's output quality for specific file types.

---

## Part 4: Languages and Runtimes

### Pre-installed runtimes

| Runtime | Version | Notes |
|---|---|---|
| Python | 3.12.3 | Located at `/usr/bin/python3` |
| Node.js | 22.22.2 | V8 12.4, ships with native SQLite 3.51.2 |
| npm | 10.9.7 | Global packages in `/home/claude/.npm-global` |
| TypeScript | 6.0.3 | Available via `ts-node` 10.9.2 and `tsx` 4.21.0 |
| Java | OpenJDK 21.0.10 | Located at `/usr/lib/jvm/java-21-openjdk-amd64` |
| GCC / G++ | 13.3.0 | Full `build-essential` toolchain present |
| uv | 0.11.7 | Fast Python package manager |

### Python packages (selected)

**Data and numerical:**
`numpy` 2.4.4, `pandas` 3.0.2, `scipy` 1.17.1, `scikit-learn` 1.8.0, `sympy` 1.14.0, `networkx` 3.6.1, `mpmath` 1.3.0

**Visualization:**
`matplotlib` 3.10.8, `seaborn` 0.13.2

**Computer vision and media:**
`opencv-python` 4.13.0, `Pillow` 12.1.1, `scikit-image` 0.26.0, `imageio` 2.37.3, `mediapipe` 0.10.33

**Machine learning:**
`onnxruntime` 1.24.4, `tensorflow` (available via pip)

**Document processing:**
`python-docx` 1.2.0, `python-pptx` 1.0.2, `openpyxl` 3.1.5, `xlsxwriter` 3.2.9, `reportlab` 4.4.10, `pypdf` 5.9.0, `pdfplumber` 0.11.9, `pikepdf` 10.5.1, `pdf2image` 1.17.0, `camelot-py` 1.0.9, `tabula-py` 2.10.0

**Web and networking:**
`flask` 3.1.3, `requests` 2.33.1, `beautifulsoup4` 4.14.3, `playwright` 1.56.0

**OCR:**
`pytesseract` 0.3.13

### Global Node.js packages

| Package | Version | Use |
|---|---|---|
| pptxgenjs | 4.0.1 | PowerPoint generation |
| docx | 9.6.1 | Word document generation |
| pdf-lib | 1.17.1 | PDF creation and manipulation |
| pdfjs-dist | 5.6.205 | PDF parsing |
| react + react-dom | 19.2.5 | React component rendering |
| react-icons | 5.6.0 | Icon library |
| sharp | 0.34.5 | High-performance image processing |
| typescript | 6.0.3 | TypeScript compilation |
| @mermaid-js/mermaid-cli | 11.12.0 | Diagram rendering |
| marked | 18.0.2 | Markdown parsing |
| markdown-pdf | 11.0.0 | Markdown to PDF |
| playwright | 1.56.0 | Headless browser automation |
| graphviz | 0.0.9 | Graph layout |

---

## Part 5: System Tools

Beyond language runtimes, a rich set of system-level tools is pre-installed.

### Document and media tools

| Tool | Version | Purpose |
|---|---|---|
| LibreOffice | 24.2.7 | Office document rendering and conversion |
| Pandoc | 3.1.3 | Universal document format conversion |
| FFmpeg | 6.1.1 | Video and audio encoding/decoding |
| ImageMagick | 6.9.12 | Image processing and conversion |
| Tesseract OCR | 5.3.4 | Optical character recognition (with Leptonica 1.82) |
| wkhtmltopdf | 0.12.6 | HTML to PDF rendering |
| Graphviz (dot) | 2.43.0 | Graph and diagram layout |
| Playwright (Chromium) | 1.56.0 | Headless browser, build 1194 |

### Fonts

299 fonts are installed system-wide, covering:

- **DejaVu family:** Sans, Serif, Mono (including condensed and oblique variants)
- **Liberation family:** Liberation2
- **FreeFont:** FreeSans, FreeSerif, FreeMono
- **Noto CJK:** Simplified Chinese, Traditional Chinese, Bold weights
- **IPAFont Gothic:** Japanese
- **Skill-bundled fonts (30+ TTFs):** Lora, WorkSans, JetBrainsMono, IBMPlexMono, IBMPlexSerif, Crimson Pro, Instrument Sans, Geist Mono, and more, available within the canvas-design skill

---

## Part 6: The Skill System

Skills are one of the more distinctive aspects of the Claude environment. They are read-only instruction packages that Claude is trained to consult before producing certain kinds of output.

### What a skill contains

Each skill is a directory mounted as a squashfs block device. It typically includes:

- A `SKILL.md` file with step-by-step best practices for a specific task
- Helper Python scripts for complex operations (e.g., accepting tracked changes in a DOCX, filling PDF form fields, validating spreadsheet formulas)
- XML schema files (in the case of Office format skills, full ISO/IEC 29500 and ECMA XSD schemas for DOCX, PPTX, and XLSX)
- Asset bundles such as font TTF files or HTML template viewers

### Production skills (always present)

| Skill | Purpose |
|---|---|
| `docx` | Creating and editing Word documents |
| `pdf` | Creating, filling, and manipulating PDFs |
| `pdf-reading` | Extracting and interpreting PDF content |
| `pptx` | Building and editing PowerPoint presentations |
| `xlsx` | Building and editing Excel spreadsheets |
| `frontend-design` | Web components, UI design tokens |
| `file-reading` | Routing uploaded files to the correct reading strategy |
| `product-self-knowledge` | Accurate information about Anthropic's products |

### Example skills (operator-loadable)

These ship in the examples directory and can be activated by operators building on the Claude platform.

| Skill | Purpose |
|---|---|
| `skill-creator` | Build, evaluate, and benchmark new skills |
| `canvas-design` | Custom typographic and visual design with bundled fonts |
| `mcp-builder` | MCP server scaffolding with Node and Python templates |
| `algorithmic-art` | Generative art templates |
| `slack-gif-creator` | Animated GIF generation |
| `theme-factory` | Brand color theme generation with ten pre-built palettes |
| `web-artifacts-builder` | Shadcn/UI component bundles for web artifacts |
| `internal-comms` | Messaging and communication templates |
| `financial-calculator` | Financial modeling utilities |

---

## Part 7: Security Architecture

### Identity and capabilities

Claude runs as `root` (uid=0) inside the VM. This sounds alarming in a traditional multi-user context, but in a single-process microVM it is the correct design. The capabilities bitmask (`000001fffeffffff`) is near-full, and seccomp is disabled.

The rationale: **the Firecracker microVM is the security boundary, not the Linux user model.** Adding OS-level restrictions inside a VM that is already fully isolated would add complexity without adding security. The machine is not shared with other users or workloads. When the session ends, the entire VM is destroyed, taking any state with it.

### Isolation layers

1. **Firecracker microVM.** Each session runs in a separate kernel. There is no shared OS between concurrent sessions.
2. **Custom init.** PID 1 is `/process_api`, not systemd. No service manager means no attack surface from background daemons.
3. **Linux namespaces.** The VM uses separate mount, PID, network, IPC, UTS, and cgroup namespaces.
4. **Memory cgroup.** Each session is assigned to a named cgroup slice (`process_api/{session-id}`), bounding its memory usage.
5. **Egress proxy.** Outbound network traffic is filtered by an allowlist proxy. There are no iptables rules inside the VM because the proxy enforces policy at the network level instead.
6. **Ephemerality.** The local filesystem resets at session end. There is no data carryover between conversations on disk.

### Resource limits

| Limit | Value |
|---|---|
| Max processes | 32,768 |
| Max open files | 1,024 |
| Stack size | 8 MB |
| Core dumps | Disabled |
| Swap | None |

---

## Part 8: Networking

### Configuration

| Parameter | Value |
|---|---|
| DNS resolver | 8.8.8.8 (Google Public DNS) |
| Hostname | `vm` |
| Inbound connections | None (no exposed ports) |
| Outbound access | Egress proxy, allowlist-gated |

### DNS hardening

`api.anthropic.com` is hardcoded in `/etc/hosts` to a specific IP address (`160.79.104.10`). This means that even if DNS were compromised or manipulated, Claude's API calls could not be redirected to a different host. The rclone file-sync service also routes through `api.anthropic.com`.

### TLS trust anchoring

Three separate environment variables all point to the same certificate bundle (`/etc/ssl/certs/ca-certificates.crt`):

- `NODE_EXTRA_CA_CERTS` (Node.js)
- `REQUESTS_CA_BUNDLE` (Python `requests` library)
- `SSL_CERT_FILE` (general OpenSSL)

This ensures that Python, Node, and any other runtime all use the same trust store and cannot silently bypass certificate verification.

### Allowed outbound destinations

The egress proxy permits connections to:

- `api.anthropic.com` (Claude API and file storage)
- `pypi.org` and mirrors (Python packages)
- `npmjs.org` and mirrors (Node packages)
- `github.com` (source code)
- `crates.io` (Rust packages)
- `cdnjs.cloudflare.com`, `esm.sh`, `cdn.jsdelivr.net`, `unpkg.com` (web CDNs)
- `fonts.googleapis.com`, `fonts.gstatic.com` (web fonts)

All other destinations are blocked.

---

## Part 9: Data Flow Summary

Here is a complete picture of how data moves into and out of the sandbox during a typical session.

```
User uploads a file
        |
        v
Cloud object storage
        |
  rclone FUSE mount (RO, 1s cache)
        |
        v
  /mnt/user-data/uploads/    <-- Claude reads your file here
  
Claude runs code in /home/claude/  (ephemeral, local)
        |
        v
Claude copies output to /mnt/user-data/outputs/
        |
  rclone FUSE mount (RW, 1hr cache)
        |
        v
Cloud object storage
        |
        v
  Presented to you as a downloadable file
```

The local working directory (`/home/claude`) is purely ephemeral scratch. The only way data survives the session end is if Claude explicitly wrote it to `/mnt/user-data/outputs/`.

---

## Summary

The Claude sandbox is a single-vCPU, 4 GB RAM Firecracker microVM running Ubuntu 24.04, with a comprehensive pre-installed toolchain spanning Python 3.12, Node.js 22, Java 21, GCC 13, and dozens of document and media tools. Network access is filtered to a strict allowlist. Security relies on VM-level isolation rather than OS-level sandboxing. All file I/O that persists across the session boundary flows through rclone-mounted cloud object storage. The local filesystem is fully ephemeral and is destroyed at session end.

The environment is designed to be capable enough to build almost anything, controlled enough to be safe, and transparent enough that you can reason about exactly what is and is not possible within it.

---

*This document was generated from live system introspection of the Claude sandbox environment on June 2, 2026.*
