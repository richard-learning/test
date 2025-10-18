# 🧩 Module 01 Activity – Getting Started with Python

## 🎯 Objective
In this guided activity, you will create your own Python repository, launch a GitHub Codespace, test a Jupyter Notebook, write and format Python code correctly, and explore how GitHub Copilot can assist in writing and explaining code.

---

## 🧰 Prerequisites
- GitHub account with Codespaces access  
- Template repository link (provided by your instructor)  
- A modern web browser (Edge, Chrome, or Firefox)  
- Approximately 30 minutes

---

## 🪜 Part 1 – Create Your Repository from a Template
1. Open the provided **[TEMPLATE_URL]** in your browser.  
2. Click **Use this template → Create a new repository**.  
3. Name it `python-starter-<yourname>`.  
4. Choose visibility (Public or Private) and click **Create repository**.  
5. Confirm that your repository contains:
   - `.devcontainer/devcontainer.json`
   - `main.py`
   - `starter.ipynb`

✅ **Checkpoint:** You now have your own repository ready for Codespaces.

---

## 💻 Part 2 – Launch a Codespace
1. In your new repository, click the green **Code** button → **Codespaces** tab.  
2. Select **Create codespace on main**.  
3. Wait for the container to build and VS Code to open in your browser.  
4. Open the **Terminal** (`Ctrl+``) and run:

   ```bash
   python main.py
   ```

   Expected output:
   ```
   3.12.x (main, ...)
   Hello from base container
   ```

✅ **Checkpoint:** Python is working correctly inside your container.

---

## 📓 Part 3 – Explore and Run the Starter Notebook

### A. Select the Kernel
1. Open `starter.ipynb` in the VS Code Explorer.  
2. Click the **Kernel** picker (top right).  
3. Choose **Python 3 (ipykernel)**.  
4. Wait until the kernel status shows “Idle.”  

> 💡 The kernel is the Python process that executes notebook code. Selecting the right kernel ensures your code runs in the correct environment.

---

### B. Run Cells Step-by-Step
1. Click in the **first code cell** and press `Shift+Enter` or click ▶️ **Run Cell**.  
2. Continue running cells one by one.  
3. Observe the output below each cell.  
4. If a package is missing, open **Terminal** and install it:

   ```bash
   pip install <package-name>
   ```

   Then rerun the cell.

---

### C. Restart the Kernel
Restarting clears all variables and reloads dependencies.

**When to restart:**
- After installing or upgrading packages  
- When execution becomes inconsistent or variables are “stuck”  

**How to restart:**
1. From the toolbar, select **Kernel → Restart Kernel**.  
2. Confirm **Restart**.  
3. Re-run the required cells.

---

### D. Clear All Outputs
1. Toolbar → **… (More)** → **Clear All Outputs**.  
2. This clears output but keeps your code. Useful before committing or sharing your notebook.

---

### E. Add a Markdown Section
1. Scroll to the bottom of the notebook and click **+ Markdown**.  
2. Add:

   ```markdown
   ## My First Notebook
   This notebook helped me run my first Python code in Codespaces.  
   I learned how to run cells, restart kernels, and clear outputs.
   ```

---

### F. Add a Code Section
1. Click **+ Code** under your Markdown cell.  
2. Type and run:

   ```python
   user = "Your Name"
   print(f"Welcome to Jupyter in Codespaces, {user}!")
   ```

✅ **Checkpoint:** You successfully ran all notebook cells, restarted when necessary, cleared outputs, and added Markdown and code cells.

---

## 🐍 Part 4 – Write and Format Your First Python Script

### A. Create a New File
1. In the **Explorer**, create a folder named `src/` and a file named `src/app.py`.  
2. Paste this **incorrectly indented** code to demonstrate indentation rules:

   ```python
   def greet(name:str)->str:
   return f"Hello, {name}!"


   if __name__=="__main__":
       name = input("Your name: ")
         print(greet(name))
   ```

3. Save and run:

   ```bash
   python src/app.py
   ```

   You should see an **IndentationError**.

---

### B. Fix Indentation
Correct the spacing so it looks like this:

```python
def greet(name: str) -> str:
    return f"Hello, {name}!"


if __name__ == "__main__":
    name = input("Your name: ")
    print(greet(name))
```

Run again — it should work correctly.

---

### C. Auto-Format with Black (or autopep8)
1. In VS Code, open **Extensions** and install **Black Formatter** (`ms-python.black-formatter`).  
2. Enable **Format on Save** under Settings.  
3. Save your file — it will reformat automatically.  
4. (Alternatively) Install and use **autopep8** instead.

✅ **Checkpoint:** You now understand why indentation matters and how formatters help maintain clean, readable code.

---

## 🤖 Part 5 – Use GitHub Copilot

### A. Enable Copilot
1. In VS Code, install:
   - **GitHub Copilot**
   - **GitHub Copilot Chat**
2. Sign in to GitHub when prompted.  
3. Reload the window if needed.

---

### B. Use Inline Suggestions
1. Open `src/app.py` and type this comment:

   ```python
   # Ask the user for two numbers, add them, and print the sum
   ```

2. Wait for Copilot’s suggestion (ghost text).  
3. Press **Tab** to accept.  
4. Run and verify:

   ```bash
   python src/app.py
   ```

---

### C. Use Copilot Chat
Try these prompts in the **Copilot Chat** panel:
- `Explain what greet() does and add a docstring.`  
- `Refactor greet() to handle empty input.`  
- `Write a pytest test for greet().`

---

### D. Use Copilot Inside Notebooks
1. In a code cell, type:

   ```python
   # Create a list of squares from 1 to 10
   ```

2. Accept the Copilot suggestion.  
3. Ask in chat:
   - `Plot a sine wave using Matplotlib.`  
   - `Rewrite this code using a list comprehension.`

✅ **Checkpoint:** You used Copilot to generate, refactor, and explain Python code.

---

## 📤 Optional – Commit and Sync
1. Open the **Source Control** panel.  
2. Enter a commit message, e.g.:
   ```
   completed module01 activity with notebook, formatting, and copilot
   ```
3. Click **Commit** → **Sync Changes** to push your updates to GitHub.

---

## 🗂 Suggested Folder Layout
```
LabFiles/
├── module01_activity.md
├── module01_activity.pdf        # optional export
├── screenshots/                 # optional visuals
└── data/                        # optional datasets
```

✅ **Tip:** GitHub and Codespaces display Markdown files beautifully, with syntax highlighting and automatic copy buttons on code blocks.
