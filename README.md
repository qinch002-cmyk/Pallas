<p align="center">
  <img
    width="160"
    height="160"
    alt="Pallas"
    src="https://github.com/user-attachments/assets/877f9dae-8915-4d75-b601-9c78b962bfa6"
  />
</p>

<h1 align="center">Pallas</h1>

<p align="center">
  <strong>A local, professor-aware AI study copilot for Windows.</strong>
</p>

<p align="center">
  Study your course as a course—not as a pile of disconnected documents.
</p>

<h2 align="center">
  <a href="https://github.com/qinch002-cmyk/Pallas/releases/download/v1.0.0-rc.2/PallasSetup-v1.0.0-rc.2.exe">
    ⬇ Download Pallas for Windows
  </a>
</h2>

<p align="center">
  <strong>v1.0.0-rc.2 · Windows 10/11 · 64-bit · Release Candidate</strong>
</p>

<p align="center">
  <a href="https://github.com/qinch002-cmyk/Pallas/releases/tag/v1.0.0-rc.2">Release page</a>
  ·
  <a href="https://github.com/qinch002-cmyk/Pallas/releases/download/v1.0.0-rc.2/SHA256SUMS.txt">SHA-256 checksums</a>
  ·
  <a href="https://github.com/qinch002-cmyk/Pallas/issues">Report an issue</a>
</p>

---

<!-- PALLAS-PRODUCT-INTRO:START -->

## The course is the unit of intelligence.

Most AI study tools see the same thing: **documents, chunks, and a chat box**.

Students experience something far more complex:

- a professor who repeatedly emphasizes certain ideas
- lectures that build on one another over time
- quizzes and exams with recognizable patterns
- concepts that connect across files and weeks
- weak areas that cannot be understood from one isolated paragraph
- evidence that must remain traceable to the original source

**Pallas is built around that reality.**

It turns course materials into a structured, evolving course workspace—then uses that workspace to support study, practice, evidence inspection, course intelligence, and concept-level navigation.

> **Pallas does not merely answer questions from your files. It builds a traceable model of the course you are actually taking.**

### From documents to course intelligence

| Ordinary document chat | Pallas |
|---|---|
| Treats every file as an isolated source | Organizes evidence around one active course |
| Retrieves a few matching chunks | Connects original evidence, Course Wiki concepts, and course context |
| Produces an answer and moves on | Preserves source identity and reverse traceability |
| Ignores lecture flow and assessment structure | Surfaces topic emphasis, professor tendencies, assessment patterns, and readiness |
| Generates generic practice questions | Builds exam and quiz practice from retrieved course evidence |
| Hides knowledge structure inside embeddings | Exposes a navigable Wiki RAG knowledge map |

### Five systems working as one

| System | What it does |
|---|---|
| **Study** | Answers course questions with visible supporting evidence |
| **Practice** | Generates exam and quiz preparation from the active course |
| **Evidence** | Shows trusted materials, chunks, coverage, and retrieval boundaries |
| **Course Intelligence** | Surfaces emphasis, recurring concepts, assessment signals, and readiness |
| **Wiki RAG** | Turns the course into an explorable network of concepts and sources |

### Why Pallas feels different

**Course Wiki Autopilot**  
Imported materials are not left as a pile of files. Pallas can compile and maintain a Course Wiki containing concepts, source-linked pages, course structure, and update history. Wiki writes are evidence-validated, atomic, backed up, and recoverable.

**Evidence-first answers**  
Study responses can combine original course chunks with relevant Course Wiki pages while preserving where the evidence came from. Internal extraction paths stay hidden; users see the original document identity.

**A knowledge map you can actually explore**  
Wiki RAG exposes concepts and relationships as a full-screen interactive map. Users can fit the complete graph to the viewport, filter knowledge and source types, zoom through the course structure, and open individual concept pages.

**Professor-aware course intelligence**  
Pallas is designed to reason about the course as delivered—not merely the textbook topic. It can surface recurring concepts, emphasis patterns, assessment signals, evidence coverage, and professor tendencies from the materials available to it.

**Local-first by design**  
Course files, indexes, generated Wiki pages, settings, and study data remain on the user's Windows machine. Pallas runs with a locally selected Ollama model and does not require a cloud account.

<p align="center">
  <strong>Files become evidence. Evidence becomes structure. Structure becomes course intelligence.</strong>
</p>

<!-- PALLAS-PRODUCT-INTRO:END -->

---

## Install in three steps

1. **Download the Windows installer:**  
   [PallasSetup-v1.0.0-rc.2.exe](https://github.com/qinch002-cmyk/Pallas/releases/download/v1.0.0-rc.2/PallasSetup-v1.0.0-rc.2.exe)
2. Run the installer. Windows SmartScreen may warn because Pallas does not yet use a commercial code-signing certificate; verify the filename and SHA-256 before continuing.
3. Launch Pallas from the Windows Start menu and select an available local Ollama model in **Settings → Model**.

Pallas is distributed as a native Windows application. Users do not need to install Python, Node.js, npm, Git, or a development server.

## What is included in v1.0.0-rc.2

- **Course-centred Study workspace** grounded in imported course evidence.
- **Course Wiki Autopilot** with evidence validation, atomic writes, backups, and rollback.
- **Wiki RAG knowledge map** with full-screen navigation and automatic fit-to-view.
- **Course Wiki evidence bridge** connecting Study answers to relevant Wiki concepts.
- **Original-document source identity** without exposing internal extraction filenames.
- **Shared Wiki promotion boundary** with source-course provenance.
- **Practice modes** for exam and quiz preparation.
- **Course Intelligence** for topic emphasis, assessment patterns, professor tendencies, evidence coverage, and course readiness.
- **Local-first storage** for course files, indexes, settings, and generated study data.
- **Windows packaging polish** including Pallas icons, hidden child processes, and stale-build/cache rejection.

## Core workflow

1. Create a course.
2. Import syllabi, lecture notes, transcripts, PDFs, Word documents, PowerPoint slides, review materials, and other permitted course files.
3. Let Pallas extract, index, organize, and connect the course evidence.
4. Use **Study**, **Practice**, **Evidence**, **Intelligence**, and **Wiki RAG** from one course workspace.

Only import materials that you are permitted to access and process.

## Privacy and local storage

Pallas is local-first. Course files, extracted text, retrieval indexes, settings, and generated study data remain on the user's computer.

Default data directory:

```text
%LOCALAPPDATA%\Pallas
```

Uninstalling the application does not automatically delete this data directory.

Pallas currently does not include cloud accounts, cloud synchronization, or remote course storage. The language model itself is not bundled with Pallas.

## System requirements

- Windows 10 or Windows 11
- 64-bit operating system
- Microsoft Edge WebView2 Runtime
- Ollama for local AI generation
- Sufficient RAM and storage for the selected local model

The installer can install the Microsoft Edge WebView2 Evergreen Runtime when it is missing.

## Verify the installer

Download the published checksum file:

[SHA256SUMS.txt](https://github.com/qinch002-cmyk/Pallas/releases/download/v1.0.0-rc.2/SHA256SUMS.txt)

Then verify the installer with PowerShell:

```powershell
Get-FileHash `
    .\PallasSetup-v1.0.0-rc.2.exe `
    -Algorithm SHA256
```

Only continue when the calculated hash matches the value published in `SHA256SUMS.txt`.

## Current limitations

Pallas v1.0.0-rc.2 is a Windows Release Candidate.

- Windows-only desktop release
- Ollama is required for local AI generation
- No cloud synchronization
- No user accounts
- No mobile application
- Output quality depends on the selected model and available course evidence

Always verify important answers against the original course sources.

## Responsible use

Pallas is a study-support tool. Do not use it to violate university or course policies, process private materials without permission, redistribute copyrighted course content, obtain unauthorized exam materials, or misrepresent AI-generated work as your own.

Users are responsible for ensuring that imported materials may legally and ethically be processed.

## Repository policy

This public repository contains official Pallas desktop releases and user documentation. The Pallas source repository is maintained privately and is not distributed through this repository.

Third-party components remain subject to their respective licenses and copyright notices.

## Feedback

Bug reports and reproducible feedback may be submitted through [GitHub Issues](https://github.com/qinch002-cmyk/Pallas/issues).
