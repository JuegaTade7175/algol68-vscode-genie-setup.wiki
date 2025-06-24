### 🔖 Schema Settings

* **`json.schemas`: `[]`**                     
  • Disables automatic JSON schema validations.          
  • Keeps VS Code from suggesting unrelated schema rules.

---

### 🖨️ Terminal Profiles

* **`terminal.integrated.profiles.windows`: `{}`**    
  • Defines named terminal profiles you can pick in Windows.

* **PowerShell**

  ```json
  "source": "PowerShell",
  "icon": "terminal-powershell",
  "args": [
    "-NoExit",
    "-Command",
    "[Console]::OutputEncoding = [System.Text.Encoding]::UTF8; chcp 65001"
  ]
  ```

  • Uses built-in PowerShell, keeps it open after commands.           
  • Forces UTF-8 `65001` for correct character display.

* **Command Prompt**

  ```json
  "path": [
    "${env:windir}\\Sysnative\\cmd.exe",
    "${env:windir}\\System32\\cmd.exe"
  ],
  "args": [ "/K", "chcp 65001" ],
  "icon": "terminal-cmd"
  ```

  • Falls back between 64-bit and 32-bit `cmd.exe`.              
  • `/K chcp 65001` sets UTF-8 `65001` and keeps the window open.

* **Git Bash**

  ```json
  "source": "Git Bash",
  "args": [ "--login", "-i" ],
  "icon": "terminal-bash"
  ```

  • Launches Git Bash as a login shell, so your `.bashrc` runs.          
  • Use this for your `alias a68g` and other bash-style configs.

---

### 🔧 General Terminal Settings

* **`terminal.integrated.enablePersistentSessions`: `false`**         
  • Prevents VS Code from restoring old terminal sessions on restart.

* **`terminal.integrated.fontFamily`: `"Cascadia Code PL"`**           
  • Uses Cascadia Code PL in the terminal for ligatures and Powerline symbols.

* **`terminal.integrated.unicodeVersion`: `"11"`**           
  • Ensures support for the latest Unicode emoji and glyphs.

* **`terminal.integrated.defaultProfile.windows`: `"PowerShell"`**           
  • Sets PowerShell as the default for new terminals (overrideable per-project).

---

### 🏃 Code Runner Integration

* **`code-runner.executorMap.algol68`: `"cd $dir && a68g $fileName"`**           
  • Tells Code Runner to `cd` into your file’s directory, then run `a68g <file>`.

* **`code-runner.runInTerminal`: `true`**          
  • Executes code in the integrated terminal (not the output pane).

* **`code-runner.saveFileBeforeRun`: `true`**          
  • Auto-saves the file before running it.

* **`code-runner.clearPreviousOutput`: `true`**         
  • Clears old output before each run for a clean view.

---

### 📀 File Associations

* **`files.associations`**

  ```json
  "*.a68": "algol68",
  "*.alg": "algol68"
  ```

  • Associates `.a68` and `.alg` extensions with the ALGOL 68 syntax highlighter.

---

### 📄 Editor & Workspace Settings

* **`files.autoGuessEncoding`: `false`**      
  • Disables auto-detection of file encoding (UTF-8 `65001`).

* **`files.encoding`: `"utf8"`**           
  • Sets default file encoding to UTF-8 `65001` for all files.

* **`workbench.editor.empty.hint`: `"hidden"`**           
  • Hides the “empty editor” hint when no file is open.

* **`editor.formatOnSave`: `true`**          
  • Automatically formats code on save (doesn’t affect compiler files).

* **`editor.quickSuggestions.strings`: `true`**      
  • Enables suggestions while typing inside string literals.

* **`editor.fontLigatures`: `true`**        
  • Enables all font ligatures (e.g. `<=`, `=>`, `===`).

---

### 🦺 \[algol68]-Specific Settings

```json
"[algol68]": {
  "files.encoding": "utf8",
  "editor.tabSize": 4,
  "editor.insertSpaces": true,
  "editor.detectIndentation": false
}
```

• Forces UTF-8 `65001` in `.a68` and `.alg` files.            
• Uses 4 spaces per tab.              
• Disables auto-indent sniffing for consistent formatting.

---

### 🔍 Explorer & Accessibility

* **`explorer.confirmDelete`: `false`**           
  • Disables the “Are you sure?” popup when deleting files in the Explorer.

* **`editor.accessibilitySupport`: `"on"`**           
  • Forces accessibility mode (for screen readers, high-contrast).

* **`security.workspace.trust.untrustedFiles`: `"open"`**          
  • Allows opening files from untrusted workspaces without extra prompts.

* **`editor.inlineSuggest.edits.allowCodeShifting`: `"never"`**      
  • Prevents inline suggestion from moving your already written code (safe).

* **`editor.inlineSuggest.edits.renderSideBySide`: `"never"`**    
  • It doesn't show the "side" suggestion, only inline.

* **`editor.inlineSuggest.edits.showCollapsed`: `true`**      
  • Suggestions are collapsed by default (non-intrusive).