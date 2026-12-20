# English++

English++ is a native Windows IDE that translates a plain-English specification into editable Python using a local AI model. It sends the complete English document after a 700 ms typing pause by default. The IDE validates Python syntax and lets you inspect, edit, save, and export the code. Program execution is unavailable in this version.

## Install the offline build

Double-click `dist\EnglishPlusPlus-0.1.1-x64-Offline-Setup.exe` on a supported 64-bit Windows PC. Setup includes the IDE, a CPU build of llama.cpp, and Qwen2.5-Coder 1.5B. You can start English++ from the Start menu as soon as setup finishes. The bundled model starts loading when you begin typing your specification.

A fresh install selects **Bundled AI** automatically. If you previously used English++ with Ollama, open **AI → Translation Settings** and select **Bundled AI (CPU)** to switch the current project and the default for new projects. The offline installer is an unsigned developer build. See the [offline build instructions](packaging/README.md).

## Windows source setup with Ollama

Use 64-bit Windows 10 22H2 or Windows 11 and 64-bit Python 3.11 or newer. Run the following commands in PowerShell from the project directory.

```powershell
python --version
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

The setup step downloads Python dependencies from PyPI. English++ itself can run offline once Ollama and a model are installed.

### Start local Ollama

Install Ollama from its [Windows download page](https://ollama.com/download/windows) and launch it from the Start menu. The Windows app normally starts the API in the background. Check the installed models.

```powershell
ollama list
```

If the service is stopped, start it in its own PowerShell window and leave that window open. To start the CLI service in local-only mode, quit the Ollama tray app first if it is already serving the same port.

```powershell
$env:OLLAMA_NO_CLOUD = '1'
ollama serve
```

If you already have a suitable local model, use it. To install the default lightweight model, run this one-time download in another PowerShell window.

```powershell
ollama pull qwen2.5-coder:1.5b
ollama list
```

The model is approximately 986 MB. The default endpoint is `127.0.0.1:11434`. See the [Ollama Windows guide](https://docs.ollama.com/windows), [local-only configuration](https://docs.ollama.com/faq#how-do-i-disable-ollamas-cloud-features), and [model listing](https://ollama.com/library/qwen2.5-coder).

### Launch the IDE

```powershell
.\.venv\Scripts\python.exe .\main.py
```

1. If using a model other than the default, open **AI → Select Model** and choose its installed tag.
2. Describe your program in English. Pause typing to generate Python, or press **Ctrl+Enter** to translate immediately.
3. Inspect **Problems** for syntax errors, assumptions, and warnings. Use **AI → Explain Python** when the model provides an explanation.
4. Select **Edit Python** to make changes. Automatic replacement pauses once you edit the Python. **Translate Now** asks before replacing those edits.
5. Press **Ctrl+S** to save an `.englishpp` project. Use **Export Python** to write a standalone `.py` file.

The explorer shows the two project documents and recent projects. Double-click or press Enter to focus a document. Press **F2** to rename it. Projects keep English, Python, document names, model settings, translation metadata, and timestamps in one file.

## Tests and packaging

```powershell
.\.venv\Scripts\python.exe -m pip install -e ".[test,package]"
.\.venv\Scripts\python.exe -m pytest -m "not ollama"
$env:ENGLISHPP_TEST_MODEL = 'llama3.2:3b'
.\.venv\Scripts\python.exe -m pytest -m ollama -s
Remove-Item Env:ENGLISHPP_TEST_MODEL
```

Set the integration-test tag to a model already installed in Ollama. The smoke test reports elapsed time and checks that a revised English specification produces updated, valid Python while preserving the requested function. See [development and measurements](docs/development.md) and [Windows packaging](packaging/README.md).

## Source layout

```text
main.py                    Application launcher
englishpp/
  app.py                   Qt startup and local application data
  ai/                      Backend contract, Ollama HTTP client, response schema
  core/                    Translation scheduling, validation, projects, preferences
  ui/                      Main window, editors, explorer, settings, themes
tests/                     Unit, Qt UI, loopback, and real Ollama tests
docs/                      Architecture and development notes
packaging/                 PyInstaller spec and offline distribution plan
```

## Current scope

English++ translates one English specification into one Python file. Revisions use the complete specification. Large specifications can exceed the selected context budget. Translation quality and latency depend on the chosen model and hardware. A syntax check only verifies Python syntax and compiler rules.

Separate Learn and Developer modes, multi-file translation, and isolated execution are future milestones. Application settings, activity logs, and recovery snapshots live in the current user’s local application data directory. Set `ENGLISHPP_DATA_DIR` to use another directory for development.

