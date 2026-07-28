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
