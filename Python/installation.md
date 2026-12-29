## Install

1. Open the official [Python downloads for Windows](https://www.python.org/downloads/windows/).
2. Download a stable Python 3 release.
3. Run the installer.

## Verify Python and pip

### python
Programming language

```cmd
python --version
```

### pip
Python's package installer:

```cmd
python -m pip --version
```

### If `python` is not recognised, try:

```cmd
py --version
py -m pip --version
```

If `py` works but `python` does not, Python is installed but the `python` command may not be on PATH. Reopen the terminal first; if it still fails, repair the installation and enable the PATH option.

## Install VS Code extensions

### 1. **Python** — publisher: Microsoft (provides the basic environment for Python development)
### 2. **Pylance** — publisher: Microsoft (provides intelligent code assistance for Python)
### 3. **Jupyter** — publisher: Microsoft (install this if you plan to use notebooks)

## Test and Run
Create a file named `hello.py`:

```python
name = "Python"
numbers = [10, 20, 30]

print("Hello from", name)
print("Sum:", sum(numbers))
```

### Run it in the terminal:

Open Terminal in same path

```cmd
python hello.py
```

## Upgrade pip and install starter packages

```cmd
python -m pip install --upgrade pip
python -m pip install numpy pandas matplotlib requests
```

Verify the packages:

```powershell
python -m pip show numpy pandas matplotlib requests
```

## Set up Jupyter Notebook in VS Code

A Jupyter Notebook (`.ipynb`) lets you run code in separate cells and keep code, output, charts, and Markdown notes together.

**Install the notebook tools in the activated virtual environment:**

```powershell
python -m pip install jupyter ipykernel
```

Then:

1. Install the **Jupyter** extension in VS Code.
2. Press `Ctrl + Shift + P`.
3. Choose **Create: New Jupyter Notebook**.
4. Use **Select Kernel** in the top-right corner.
5. Choose the Python interpreter from this project's `.venv`.
6. Add a code cell and run it.

**Example cell:**

```python
message = "Jupyter is working!"
print(message)
```

## 11. Useful verification checklist

Run these commands from the activated project terminal:

```cmd
python --version
python -m pip --version
python -c "print('Python is working')"
python -m pip list
```

## Important concepts

| Python term | Rough .NET comparison |
|---|---|
| `pip` | NuGet package manager |
| `requirements.txt` | A list of project package dependencies |
| `venv` | Isolated project environment for packages |
| `.py` | Python source file |
| `.ipynb` | Interactive notebook containing cells and outputs |
| `python file.py` | Run a Python script |

## Software and packages we need
| Software / Package	| Why we need it  |
| ------------------ | ------------- |
| Python	| Programming language |
| pip	| Installs Python packages |
| venv	| Creates an isolated Python environment |
| LangChain	| RAG building framework |
| FastAPI	| Creates REST APIs |
| Uvicorn	| Runs FastAPI |
| langchain-community	| Document loaders |
| langchain-text-splitters	| Chunking |
| langchain-ollama	| Ollama embeddings and chat |
| langchain-qdrant	| Qdrant integration |
| Qdrant Client	| Communicates with Qdrant |
| pypdf	| Reads PDF documents |