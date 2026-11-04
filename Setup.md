# NLP Classifier --- Project Setup

## 1. Overview

This document explains how to set up the **NLP Classifier** project in a
local development environment.

The project uses Python and `uv` for dependency and virtual environment
management. It focuses on developing an NLP-based chatbot using
traditional machine-learning techniques, including intent
classification, document classification, and document-based question
answering.

Follow the instructions below to clone the repository, install
dependencies, and prepare your local environment.

------------------------------------------------------------------------

## 2. Prerequisites

Before setting up the project, ensure the following tools are installed:

| Tool     | Purpose                              | Version |
|----------|--------------------------------------|---------|
| Python   | Primary programming language         | 3.13+   |
| uv       | Python package and project manager   | Latest  |
| Git      | Version control system                | Latest  |
| VS Code  | Recommended development environment  | Optional |

### Verify Installations

Open a terminal and run:

``` bash
python --version
uv --version
git --version
```

The project specifies Python 3.13 in its `.python-version` file and
requires Python 3.13 or newer in `pyproject.toml`.

------------------------------------------------------------------------

## 3. Clone the Repository

Navigate to the directory where you store local repositories and clone
the project:

``` bash
git clone https://github.com/Garrison346/NLP_Classifier.git
cd NLP_Classifier
```

------------------------------------------------------------------------

## 4. Set Up the Python Environment

The project uses `uv` to manage Python dependencies and the virtual
environment.

### Synchronize Dependencies

From the project root, run:

``` bash
uv sync
```

This command:

-   Creates a virtual environment (`.venv`) if one does not already
    exist.
-   Installs the dependencies defined in `pyproject.toml`.
-   Uses `uv.lock` to install the locked dependency versions.
-   Installs the project's development dependencies, including pytest.

### Activate the Virtual Environment (Optional)

Activate your virtual environment based on your operating system.

**Windows (PowerShell):**

``` powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux (Bash/Zsh):**

``` bash
source .venv/bin/activate
```

> **Note:** Manual activation is optional when using `uv run` to execute
> commands.

### Install NLTK Resources

The preprocessing module uses NLTK tokenization and English stop words.

Download the required NLTK resources:

``` bash
uv run python -c "import nltk; nltk.download('punkt'); nltk.download('punkt_tab'); nltk.download('stopwords')"
```

These resources are downloaded separately from the Python package
dependencies.

------------------------------------------------------------------------

## 5. Project Structure

The current repository structure is:

``` text
NLP_Classifier/
│
├── data/
│   └── intents.json
│
├── src/
│   └── nlp_classifier/
│       ├── __init__.py
│       ├── main.py
│       ├── preprocessing.py
│       ├── intent_classifier.py
│       ├── document_classifier.py
│       ├── document_processor.py
│       └── chatbot.py
│
├── tests/
│   ├── test_preprocessing.py
│   └── test_intent_classifier.py
│
├── .python-version
├── .gitignore
├── pyproject.toml
├── uv.lock
└── README.md
```

### Directory Descriptions

  -----------------------------------------------------------------------
  Directory/File                      Purpose
  ----------------------------------- -----------------------------------
  `data/`                             Stores datasets and intent
                                      examples.

  `src/nlp_classifier/`               Contains the main application
                                      package and NLP components.

  `tests/`                            Contains automated tests for
                                      project functionality.

  `main.py`                           Application entry point.

  `preprocessing.py`                  Handles text normalization,
                                      tokenization, and stop-word
                                      removal.

  `intent_classifier.py`              Intended to classify user messages
                                      by intent.

  `document_classifier.py`            Intended to classify documents by
                                      subject or theme.

  `document_processor.py`             Intended to extract and process
                                      document content.

  `chatbot.py`                        Intended to integrate the NLP
                                      components into a chatbot.

  `pyproject.toml`                    Defines project metadata and
                                      dependencies.

  `uv.lock`                           Locks dependency versions for
                                      reproducible environments.

  `.python-version`                   Specifies the Python version used
                                      by the project.
  -----------------------------------------------------------------------

**Note:** Some directories and files are placeholders for planned
functionality. The intent dataset is also awaiting population. The
`models/`, `notebooks/`, and document-storage directories may be
introduced as development progresses.

------------------------------------------------------------------------

## 6. Running the Project

The project is currently under development. The preprocessing component
has an initial implementation, while the remaining machine-learning and
chatbot components are still being developed.

### Run the Application

The project defines an executable command in `pyproject.toml`:

``` bash
uv run nlp-classifier
```

Alternatively, run the application module directly:

``` bash
uv run python -m nlp_classifier.main
```

The current application entry point prints a startup confirmation.

### Run the Preprocessing Module

To execute the preprocessing module independently:

``` bash
uv run python -m nlp_classifier.preprocessing
```

This runs the sample text-processing example defined in
`preprocessing.py`.

------------------------------------------------------------------------

## 7. Running Tests

The project uses `pytest` for automated testing.

To execute the test suite:

``` bash
uv run pytest
```

To run a specific test module:

``` bash
uv run pytest tests/test_preprocessing.py
```

To display more detailed test results:

``` bash
uv run pytest -v
```

Tests are located in the `tests/` directory.

As additional functionality is implemented, corresponding unit tests
should be added to verify preprocessing, classification, and
document-processing behavior.

------------------------------------------------------------------------

## 8. Installing Additional Dependencies

If you introduce a new Python package, use `uv add` rather than manually
installing it with `pip`.

For example:

``` bash
uv add matplotlib
```

This automatically updates:

-   `pyproject.toml`
-   `uv.lock`

Commit both updated files so other developers can install the same
dependency versions.

For development-only dependencies, use:

``` bash
uv add --dev package_name
```

------------------------------------------------------------------------

## 9. Keeping Your Local Repository Updated

Before starting new development, pull the latest changes:

``` bash
git pull origin main
```

After making changes, stage, commit, and push your work:

``` bash
git add .
git commit -m "Describe your changes"
git push
```

> **Best Practice:** For collaborative development, use feature branches
> rather than committing directly to `main`.

To create a feature branch:

``` bash
git checkout -b feature/feature-name
```

------------------------------------------------------------------------

## 10. Troubleshooting

### `uv` Is Not Recognized

If PowerShell or your shell cannot find `uv`, ensure its installation
directory is included in your `PATH`.

For the current PowerShell session:

``` powershell
$env:Path = "$env:USERPROFILE\.local\bin;$env:Path"
```

Then verify:

``` bash
uv --version
```

### Virtual Environment Activation Is Blocked

If PowerShell prevents script execution when activating `.venv`, run:

``` powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

Restart your terminal and try activating the environment again.

Alternatively, use `uv run` without manually activating the environment.

### Dependencies Are Missing

From the project root, run:

``` bash
uv sync
```

This synchronizes your environment with the project's dependency
definitions.

### NLTK Resources Are Missing

If preprocessing raises an NLTK `LookupError`, download the required
resources:

``` bash
uv run python -c "import nltk; nltk.download('punkt'); nltk.download('punkt_tab'); nltk.download('stopwords')"
```

### Python Version Is Incorrect

Check your installed Python version:

``` bash
python --version
```

The project requires Python 3.13 or newer.

If necessary, install Python 3.13 and let `uv` manage the project
environment.

------------------------------------------------------------------------

## 11. Development Notes

-   Do not commit `.venv/` to the repository.
-   Do not commit `.env` files or API keys.
-   Keep `pyproject.toml` and `uv.lock` committed.
-   Use `uv add` when introducing dependencies.
-   Use `uv add --dev` for development-only dependencies.
-   Keep application modules inside `src/nlp_classifier/`.
-   Add automated tests when implementing new functionality.
-   Keep experimental notebooks in a dedicated `notebooks/` directory
    when introduced.
-   Store trained model artifacts in a dedicated `models/` directory
    when model persistence is implemented.
-   Keep datasets and document samples organized under `data/`.

------------------------------------------------------------------------

## 12. Current Development Status

The project is being developed incrementally, with an emphasis on
understanding traditional NLP and machine-learning techniques.

Current areas of development include:

| Component | Status |
|---|---|
| Project environment and dependency management | Established |
| Python package structure | Established |
| Text preprocessing | Initial implementation |
| Preprocessing tests | Initial tests established |
| Intent classification | Planned / in development |
| Document classification | Planned |
| Document processing | Planned |
| Document-based question answering | Planned |
| Chatbot integration | Planned |
| Streamlit interface | Planned |

The immediate development priority is to complete preprocessing and
implement a working intent classifier using TF-IDF and Logistic
Regression.

The goal is to develop and test each component independently before
integrating them into the complete chatbot application.
