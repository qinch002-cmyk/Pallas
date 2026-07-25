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

<p align="center">
  <a href="https://github.com/qinch002-cmyk/Pallas/releases/latest">
    Download Pallas for Windows
  </a>
</p>

---

## Pallas Personal Edition Beta

Pallas v0.6.3 is the first Windows Personal Edition Beta intended for broader user testing.

Most AI study tools treat course materials as isolated documents. Pallas
instead builds a course workspace around:

- lecture flow
- topic emphasis
- course evidence
- assessment patterns
- professor tendencies
- student practice needs

The current release is:

**Pallas v0.6.3 — Windows Personal Edition Beta**

### v0.6.3 Highlights

- guided Ollama installation and local model onboarding
- Setup consolidated into Settings
- Course Import moved into a dedicated modal
- improved Windows packaging and launcher validation
- broader Personal Edition beta testing

---

## Features

### Native Windows Application

Pallas launches as an independent desktop application.

Users do not need to install:

- Python
- Node.js
- npm
- Git
- a development server

Pallas opens in its own desktop window rather than a browser tab.

### Local Course Library

Create, switch between, and manage multiple courses from one installation.

Supported materials include:

- syllabi
- lecture notes
- lecture transcripts
- PDF documents
- Word documents
- PowerPoint slides
- professor-provided review materials
- permitted past quizzes and exams

### Course-Aware Study

Ask questions about the active course and receive answers grounded in the
available course evidence.

Pallas is designed to distinguish between:

- claims supported by course materials
- broader explanatory knowledge
- missing or insufficient evidence

### Practice V2

Generate course-aware practice through two dedicated modes:

- **Exam Practice**
- **Quiz Practice**

Practice generation uses retrieved evidence, course topics, and detected
assessment patterns instead of producing unrelated generic questions.

### Evidence Workspace

Inspect the materials supporting the course:

- trusted sources
- imported documents
- extracted text
- indexed chunks
- evidence boundaries
- retrieval warnings

### Course Intelligence

Pallas surfaces course-level signals such as:

- topic emphasis
- recurring concepts
- assessment patterns
- professor tendencies
- evidence coverage
- course readiness

### Wiki-Enhanced Retrieval

Pallas connects related concepts, course evidence, topic structure, and
learning context rather than treating every file as an isolated document.

### Local Course Deletion

Courses can be permanently deleted inside Pallas.

Deletion removes the selected course's:

- course files
- extracted content
- retrieval chunks
- vector records
- generated reports

Other courses are not affected.

---

## Privacy and Local Storage

Pallas is local-first.

Course files, extracted text, retrieval indexes, settings, and generated
study data remain on the user's computer.

Default data directory:

```text
%LOCALAPPDATA%\Pallas

Uninstalling the application does not automatically delete this data
directory.

Pallas currently does not include:

cloud accounts
cloud synchronization
remote course storage
System Requirements
Windows 10 or Windows 11
64-bit operating system
Ollama for local AI generation
sufficient RAM and storage for the selected local model

The installer checks for Microsoft Edge WebView2 Runtime and can install
the Microsoft Evergreen Runtime when it is missing.

The language model itself is not bundled with Pallas.

Installation
1. Download Pallas

Open the latest release:

https://github.com/qinch002-cmyk/Pallas/releases/latest

Download:

PallasSetup-v0.6.3.exe

Direct download:

https://github.com/qinch002-cmyk/Pallas/releases/download/v0.6.3/PallasSetup-v0.6.3.exe
2. Verify the Installer

Expected SHA-256:

**C0989E3525A574F193107BE23525F14F794036F39E4D0CF63F79A8624EEA8A04**

Verify with PowerShell:

Get-FileHash `
    .\PallasSetup-v0.6.3.exe `
    -Algorithm SHA256

Only continue when the calculated hash matches the value above.

3. Run the Installer

Double-click:

PallasSetup-v0.6.3.exe

Pallas currently does not use a commercial code-signing certificate.
Windows SmartScreen may display a warning.

Only continue when:

the installer came from this repository
the filename is correct
the SHA-256 checksum matches

Then select:

More info
→ Run anyway
4. Install Ollama

Download Ollama for Windows:

https://ollama.com/download

Install Ollama, start it, and download a local model appropriate for your
computer.

5. Launch Pallas

Open Pallas from:

the Windows Start menu
the optional desktop shortcut
6. Select a Model

Inside Pallas:

Settings
→ Model

Select an available Ollama model.

7. Create a Course

Inside Pallas:

Courses
→ Create Course
→ Import Materials

Only import materials that you are permitted to access and process.

After preparing the course, use:

Study
Practice
Evidence
Intelligence
Current Limitations

Pallas v0.6.3 is an early Personal Edition Beta.

Current limitations include:

Windows-only desktop release
Ollama is required for local AI generation
no cloud synchronization
no user accounts
no mobile application
output quality depends on the selected model
output quality depends on available course evidence

Always verify important answers against the original course sources.

Responsible Use

Pallas is a study-support tool.

Do not use it to:

violate university or course policies
process private materials without permission
redistribute copyrighted course content
obtain unauthorized exam materials
misrepresent AI-generated work as your own

Users are responsible for ensuring that imported materials may legally
and ethically be processed.

Repository Policy

This public repository contains official Pallas desktop releases and user
documentation.

The Pallas source repository is maintained privately and is not distributed
through this repository.

Third-party components remain subject to their respective licenses and
copyright notices.

Feedback

Pallas V0 is under active development.

Bug reports and reproducible feedback may be submitted through GitHub
Issues.