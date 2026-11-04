<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Project Setup</span></h1><h2><span>1. Overview</span></h2><p><span>This document explains how to set up the </span><strong><span>NLP Classifier</span></strong><span> project in a local development environment.</span></p><p><span>The project uses Python and </span><code><span>uv</span></code><span> for dependency management and virtual environment management. Follow the instructions below to clone the repository, install dependencies, and prepare your local environment.</span></p><div><hr></div><h2><span>2. Prerequisites</span></h2><p><span>Before setting up the project, ensure the following tools are installed:</span></p>

| Tool    | Purpose                              | Version |
|---------|--------------------------------------|---------|
| Python  | Primary programming language         | 3.10+   |
| uv      | Python package and project manager   | Latest  |
| Git     | Version control system               | Latest  |
| VS Code | Recommended development environment  | Optional |

<h3><span>Verify Installations</span></h3><p><span>Open a terminal and run:</span></p><pre><code><span>python --version
uv --version
git --version</span></code></pre><p><span>If these commands return valid version numbers, your environment is ready.</span></p><div><hr></div><h2><span>3. Clone the Repository</span></h2><p><span>Navigate to the directory where you store local repositories and clone the project:</span></p><pre><code><span>git clone https://github.com/Garrison346/NLP_Classifier.git
cd NLP_Classifier</span></code></pre><div><hr></div><h2><span>4. Set Up the Python Environment</span></h2><p><span>The project uses </span><code><span>uv</span></code><span> to manage Python dependencies and the virtual environment.</span></p><h3><span>Synchronize Dependencies</span></h3><p><span>Run:</span></p><pre><code><span>uv sync</span></code></pre><p><span>This command:</span></p><ul><li><p><span>Creates a virtual environment (</span><code><span>.venv</span></code><span>) if one does not already exist.</span></p></li><li><p><span>Installs the dependencies defined in </span><code><span>pyproject.toml</span></code><span>.</span></p></li><li><p><span>Uses </span><code><span>uv.lock</span></code><span> to install the locked dependency versions.</span></p></li></ul><h3><span>Activate the Virtual Environment (Optional)</span></h3><p><span>Activate your virtual environment based on your operating system:</span></p><p><strong><span>Windows (PowerShell):</span></strong></p><pre><code><span>.venv\Scripts\Activate.ps1</span></code></pre><p><strong><span>macOS / Linux (Bash/Zsh):</span></strong></p><pre><code><span>source .venv/bin/activate</span></code></pre><blockquote><p><strong><span>Note:</span></strong><span> Manual activation is optional if you run commands using </span><code><span>uv run</span></code><span>.</span></p></blockquote><div><hr></div><h2><span>5. Project Structure</span></h2><pre><code><span>NLP_Classifier/
│
├── data/
│   ├── documents/                 # Stores documents used for training and testing
│   └── intents.json              # Contains example user messages and intent labels
│
├── models/                       # Stores trained machine-learning models
│
├── src/
│   ├── chatbot.py                 # Handles chatbot interactions
│   ├── document_classifier.py     # Classifies documents based on their themes
│   ├── document_processor.py      # Extracts and processes document text
│   ├── intent_classifier.py       # Trains and uses the intent classification model
│   ├── nlp_classifier/
│   │   └── __init__.py            # Marks the directory as a Python package
│   └── preprocessing.py           # Cleans and prepares text for NLP tasks
│
├── notebooks/                     # Contains experiments and exploratory data analysis
├── tests/                         # Contains project tests
│
├── .gitignore                     # Excludes files that should not be tracked by Git
├── .python-version                # Specifies the project's Python version
├── pyproject.toml                 # Defines project metadata and dependencies
├── uv.lock                        # Locks exact dependency versions
└── README.md                      # Project documentation and setup guide</span></code></pre><div><hr></div><h2><span>6. Running the Project</span></h2><p><span>The project is currently under development. Individual components will be executable as they are implemented.</span></p><p><span>To run a Python module from the project root using the managed environment:</span></p><pre><code><span>uv run python src/preprocessing.py</span></code></pre><div><hr></div><h2><span>7. Installing Additional Dependencies</span></h2><p><span>If you introduce a new Python package, use </span><code><span>uv add</span></code><span> rather than manually installing it with </span><code><span>pip</span></code><span>:</span></p><pre><code><span>uv add matplotlib</span></code></pre><p><span>This automatically updates:</span></p><ul><li><p><code><span>pyproject.toml</span></code></p></li><li><p><code><span>uv.lock</span></code></p></li></ul><p><span>Commit both updated files so other developers can install the same dependencies.</span></p><div><hr></div><h2><span>8. Keeping Your Local Repository Updated</span></h2><p><span>Before starting new development, pull the latest changes:</span></p><pre><code><span>git pull origin main</span></code></pre><p><span>After making changes, stage, commit, and push your work:</span></p><pre><code><span>git add .
git commit -m "Describe your changes"
git push</span></code></pre><blockquote><p><strong><span>Best Practice:</span></strong><span> For collaborative development, use feature branches rather than committing directly to </span><code><span>main</span></code><span>.</span></p></blockquote><div><hr></div><h2><span>9. Troubleshooting</span></h2><h3><code><span>uv</span></code><span> is not recognized</span></h3><p><span>If PowerShell or your shell cannot find </span><code><span>uv</span></code><span>, ensure its installation directory is included in your </span><code><span>PATH</span></code><span>.</span></p><p><span>For the current PowerShell session, you can run:</span></p><pre><code><span>$env:Path = "$env:USERPROFILE\.local\bin;$env:Path"</span></code></pre><p><span>Then verify:</span></p><pre><code><span>uv --version</span></code></pre><h3><span>Virtual Environment Activation Is Blocked</span></h3><p><span>If PowerShell prevents script execution when activating </span><code><span>.venv</span></code><span>, run:</span></p><pre><code><span>Set-ExecutionPolicy -Scope CurrentUser RemoteSigned</span></code></pre><p><span>Restart your terminal and try activating the environment again.</span></p><h3><span>Dependencies Are Missing</span></h3><p><span>From the project root, run:</span></p><pre><code><span>uv sync</span></code></pre><p><span>This synchronizes your environment with the project's dependency definitions.</span></p><div><hr></div><h2><span>10. Development Notes</span></h2><ul><li><p><span>Do not commit </span><code><span>.venv/</span></code><span> to the repository.</span></p></li><li><p><span>Do not commit </span><code><span>.env</span></code><span> files or API keys.</span></p></li><li><p><span>Keep </span><code><span>pyproject.toml</span></code><span> and </span><code><span>uv.lock</span></code><span> committed.</span></p></li><li><p><span>Use </span><code><span>uv add</span></code><span> when adding dependencies.</span></p></li><li><p><span>Keep experimental notebooks in the </span><code><span>notebooks/</span></code><span> directory.</span></p></li><li><p><span>Store trained model artifacts in `models/.</span></p></li></ul></body></html><!--EndFragment-->
</body>
</html>