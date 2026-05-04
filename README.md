Markdown
# Claude CLI with Local Ollama 🦙💻

This repository is the official companion guide to the YouTube video demonstrating how to run the official Claude CLI entirely for free using local models via [Ollama](https://ollama.com/).

### 📺 Watch the Tutorial
**[Click here to watch the full YouTube video tutorial!](INSERT_YOUR_YOUTUBE_LINK_HERE)**

---

## 🚀 Installation & Setup (Windows / PowerShell)

Follow these steps in your PowerShell terminal to install the Claude CLI and route its API requests to your local Ollama instance.

### 1. Install the Claude CLI
First, download and run the official Anthropic installation script:
```powershell
irm [https://claude.ai/install.ps1](https://claude.ai/install.ps1) | iex
```
2. Add Claude to Your System PATH
Ensure the CLI is accessible from anywhere by adding it to your environment variables. (Note: Replace <YourUsername> with your actual Windows username):

```powershell
[Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path", "User") + ";C:\Users\<YourUsername>\.local\bin", "User")
```
3. Set Environment Variables
Route the Anthropic API calls to your local Ollama server by setting these environment variables in your current session:

```powershell
$env:ANTHROPIC_BASE_URL="http://localhost:11434"
$env:ANTHROPIC_AUTH_TOKEN="ollama" 
$env:ANTHROPIC_API_KEY="ollama"
```
4. Verify Installation
Check that the CLI is installed and recognizing commands:

```powershell
claude --help
```
🧠 Setting Up the Custom Model
We use a custom Modelfile to optimize the model for this workflow.

1. Create the Model
Ensure you have your Modelfile_granite in your current directory, then run:

```powershell
ollama create granite-direct -f Modelfile_granite
```
2. Launch the CLI
(Note: The exact launch command may vary based on your specific CLI wrapper, but generally, you will initiate the session pointing to your new model):

```powershell
ollama launch claude --model granite-direct:latest
```
Or switch models inside the interface using:

```Plaintext
/model granite-direct:latest
```
### 🧪 Test Cases & Prompts
Once your environment is running, try pasting these prompts to test the tool's coding, system-reading, and file-writing capabilities.

Test 1: Python Script Generation
Write a Python script using argparse to list all .txt files. Use your Write tool to write the code directly into text_finder.py.

Test 2: Multi-File Context & Documentation
Read @clone.py, @ollama_rag.py, and @swing_trader.py. Generate a simple, clear README.md explaining what these three scripts do and how to run them. Use your Write tool to save it as README.md.

Test 3: Code Refactoring & Optimization
Read @swing_trader.py. Review the code strictly for performance optimizations and clean up any redundant logic. Do not change the core functionality. Use your Write tool to overwrite the file with the optimized version.

Test 4: Frontend Web Development
Write a complete, working Pomodoro productivity timer in a single HTML file using inline CSS and JavaScript. Make the UI look modern and dark-themed. Use your Write tool to save it directly as pomodoro.html.

Test 5: Dependency Management
Read @ollama_rag.py. Identify all the necessary third-party Python packages required to run this specific script. Use your Write tool to save this list into a new file called requirements.txt.
