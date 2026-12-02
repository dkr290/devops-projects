## two packages

ipykernel: this is the kernel Zed uses to run the code.
jupytext: this converts .ipynb notebooks to 
.py
 files and back.
Install them

bash
```
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install ipykernel jupytext
python -m ipykernel install --user --name myenv --display-name "Python (myenv)"
```


The last line registers the venv as a named kernel. It's optional, but it lets you pick the venv by name. Zed tries to find kernels in Python environments on its own. If you want to control which one it uses, run python -m ipykernel install --user --name myenv --display-name "Python (myenv)" while the environment is active. If you skip it, Zed can still help: environments without ipykernel show up in the kernel picker dimmed and marked "ipykernel not installed." If you select one, Zed runs pip install ipykernel in that environment for you.

Convert a notebook to a Python file
Zed runs notebooks as plain scripts split into cells. It uses the # %% cell separator in Python. Jupytext can write the file in that format:

```
jupytext --to py:percent notebook.ipynb      # creates notebook.py with # %% cells
jupytext --to ipynb notebook.py              # converts it back to .ipynb
jupytext --set-formats ipynb,py:percent notebook.ipynb   # pairs the two files so they stay in sync
```

The pairing option helps if you also use JupyterLab. When you save in either tool, jupytext keeps the .ipynb and .py
Use it in Zed
Open the .py  file and use repl: run to run the current cell. The default shortcut is ctrl-shift-enter on macOS. Each block of code between the # %% markers runs as a separate cell.
If the kernel doesn't show up, run the repl: refresh kernelspecs command to make it available in the editor.
Zed picks the Python toolchain and the REPL kernel separately. If error checking and the REPL behave differently, use toolchain: select to point both at the same environment.
If you only need a one-time export, jupyter nbconvert --to script notebook.ipynb also works. Jupytext is the better choice here because it writes the # %% cell markers Zed uses and can convert the file back to a notebook.


With the REPL (Jupyter-style, output shows in the editor)
The REPL works on any regular .py  file, not just converted notebooks. Zed's built-in REPL uses Jupyter kernels to run code interactively in ordinary editor files.
Put your cursor on a line, or select some code. Run repl: run, which is ctrl-shift-enter on macOS, to run a block, selection or line. You can also click the REPL icon in the toolbar. The result appears just below the selection. You don't need # %% markers. If you add them, each marked block runs as its own cell, like in JupyterLab. To clear results, use repl: clear outputs or the REPL menu in the toolbar. This needs ipykernel in your venv, which you're already setting up.

# Autocomplete fast in python

In Zed, Python autocomplete comes from a language server. By default, basedpyright is the primary language server, and Ruff is used for formatting and linting. Basedpyright is thorough but can be slow, especially when your venv has large libraries like pandas, numpy or torch. Here are the usual causes and fixes, quickest first.

1. Switch to a faster language server (biggest win)

Zed also includes Ty, Astral's newer language server, which is built for speed. It's off by default. To turn it on, add this to your settings (ctrl-,):

json

{
  "languages": {
    "Python": {
      "language_servers": ["ty", "!basedpyright", "..."]
    }
  }
}

This turns on ty, turns off basedpyright, and keeps the other default servers, such as Ruff. Pyrefly from Meta is another option you can try the same way.

2. Check that Zed is using your venv

If Zed is pointed at the wrong Python, the language server may struggle to find your packages. That can make completions slow or leave them empty. Zed usually picks the right environment, but projects with several virtual environments may need a manual choice. Run toolchain: select and pick your .venv.

3. Stop it from scanning too many files

If you've turned on workspace-wide checking ("diagnosticMode": "workspace"), remove it, because the default only checks open files. You can also add a 

pyrightconfig.json
 at the project root so basedpyright skips folders it doesn't need:

json

{
  "exclude": ["**/__pycache__", "**/node_modules", "data", ".ipynb_checkpoints"]
}
