# QSA-RAG

**English** · [简体中文](README.zh-CN.md)

![Version](https://img.shields.io/badge/version-0.7.0--beta.3-2563eb)
![Platform](https://img.shields.io/badge/platform-Windows-0078d4)
![Node.js](https://img.shields.io/badge/Node.js-%E2%89%A524-339933)
![Python](https://img.shields.io/badge/Python-%E2%89%A53.10-3776ab)

**Fill in supplier self-assessment spreadsheets using your existing knowledge base, with traceable evidence for each answer.**

Import Excel-based Q&A libraries, retrieve relevant source passages, and export a completed copy of the assessment. QSA-RAG stores your knowledge bases and assessment history on your Windows PC and calls models through APIs.

**Runs locally on Windows · No sign-in required · Desktop installer available**

[Download for Windows](https://github.com/jaqenhu/QSA-RAG/releases) · [Quick start](#quick-start) · [Workflow](#workflow) · [User guide (Chinese)](docs/usage.md)

## Features

| Feature | Description |
| --- | --- |
| 📚 Knowledge bases | Manage multiple libraries and Excel files. Preview, search, replace, delete, restore, or permanently delete files. |
| 🔎 Retrieval | Keyword, vector, and hybrid search with optional reranking and incremental indexing. |
| ✍️ Self-assessment | Process each question, verify citations, and flag complete evidence, partial evidence, missing evidence, or API failures. |
| 📄 Exports and history | Export a new Excel workbook with source references. Review, retry, and re-export past assessments. |
| 🔐 Local data | Access the app on your own PC, store API keys encrypted, and persist data in SQLite. |

Answer text comes from verified excerpts in column C of the knowledge base. The app flags missing evidence so you can review the results before using them.

## Quick start

### Install the Windows desktop app

1. Open [GitHub Releases](https://github.com/jaqenhu/QSA-RAG/releases) and select a version.
2. Expand **Assets** and download `QSA-RAG-<version>-win-x64-setup.exe`.
3. Run the installer and open **QSA-RAG** from the desktop shortcut.
4. Enter your model API key in the app, then follow the [workflow](#workflow) below.

The desktop beta supports Windows 10 and 11 (x64) and bundles its runtime. You can use it without installing Node.js, Python, Excel, or a separate database. Windows may show an unknown publisher prompt because the beta installer is unsigned. See the [desktop guide (Chinese)](docs/desktop.md) for setup, updates, and build instructions.

### Run from source

Use Windows, Node.js 24 or later, and Python 3.10 or later. Cloud models run without a dedicated GPU. Run these commands in PowerShell.

```powershell
git clone https://github.com/jaqenhu/QSA-RAG.git
cd QSA-RAG

python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
npm ci

.\start.cmd
```

The script checks dependencies and opens [the local workspace](http://127.0.0.1:4174) in your browser. Once setup is complete, double-click [start.cmd](start.cmd) to start the app again. Keep the terminal open while using the app. To stop it, enter `q` or press `Ctrl+C`. See [deployment settings (Chinese)](docs/usage.md#可选配置) for the port and data directory options.

## Workflow

**Configure models → Create a knowledge base and upload files → Build the index → Test retrieval → Upload an assessment workbook → Check the first five items → Review and export**

- **Knowledge bases.** Create a library and upload files one at a time. For new uploads, the first three columns must use the following headers in order. A is `序号` (item number), B is `审核项目` (audit item), and C is `自评说明` (self-assessment notes). The app looks for the headers in the first 50 rows and ignores extra columns. Existing indexed data stays usable, and assessment workbooks continue to support their existing header aliases. After upload, open the library and launch **知识库训练** (knowledge base training) to build its index. The **More** menu contains version history, import details, rename, and deletion.
- **Models.** Configure and test a generation model and an embedding model. A reranking model is optional. Alibaba Cloud Model Studio (Bailian) has been tested with live API calls. Other provider integrations have yet to be tested individually.
- **Files.** The app accepts `.xlsx` files up to 20 MB each and exports a copy of the assessment workbook.

The app is designed for local use on Windows. Cloud model calls require Internet access. LAN access, multi-user use, and fully offline deployment require additional work. Running the app requires its backend server.

## Data and development

The default data directory is `%LOCALAPPDATA%\QSA-RAG\data\`, separate from the program files. The startup window shows the active path. To back up your data, stop the app and copy the entire data directory. When moving to another PC, re-enter your model API keys. An existing `QSA_DATA_DIR` setting still applies.

On the first launch after an upgrade, the app checks for a legacy `.data/` directory in the project and verifies all database records and files before activating the copied data. It keeps the old directory as a pre-migration backup. If both directories already contain independent data, the app stops and reports the conflict.

Upgrading also migrates single-file knowledge bases to a multi-file manifest and removes legacy account and session tables. Knowledge bases, original files, indexes, model settings, and assessment history are preserved. Back up your data before upgrading. See [upgrade notes (Chinese)](docs/usage.md#升级说明).

Deleted files can be restored or permanently removed. Permanent deletion immediately excludes their contents from retrieval and removes unshared uploads, unreferenced knowledge records, and their vectors. Historical citation snapshots and existing backups are preserved. If a file cannot be removed immediately, the app shows a notice and retries on restart. Active indexing or assessment jobs for that library block permanent deletion.

```powershell
$env:PATH = (Resolve-Path '.\.venv\Scripts').Path + ';' + $env:PATH
npm run check
npm test
```

These commands let the tests use the virtual environment created during setup. Automated tests use isolated data and mock models. Browser tests require a separate Playwright setup.

See the [full user guide (Chinese)](docs/usage.md) for model configuration, Excel formats, retrieval settings, backups, data migration, and tests.
