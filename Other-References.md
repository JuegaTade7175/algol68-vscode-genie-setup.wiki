### 📄 `.bashrc`

```bash
export LANG=en_US.UTF-8
export LC_ALL=en_US.UTF-8
export WINPTY_UTF8=1
alias a68g='/LETTER/Users/your_username/LOCATION/algol68g-3.5.14.win32/algol68g-3.5.14/bin/a68g-utf8.bat'
tput reset 2>/dev/null || echo -n
````

### What it does:

* **`export LANG=en_US.UTF-8`**                  
  • Sets system language to UTF-8 (`65001`) encoding for language and locale.    

* **`export LC_ALL=en_US.UTF-8`**         
  • Forces the Git Bash terminal to ensure correct display of special characters.

* **`export WINPTY_UTF8=1`**                
  • Tells Windows terminal emulator (winpty) to use UTF-8 mode — needed for ALGOL 68 output.         

* **`alias a68g='…/a68g-utf8.bat'`**        
  • Defines a simple command `a68g` to run ALGOL 68 without needing to type the full path.         
  • Runs via your `.bat` launcher which forces UTF-8.       

* **`tput reset 2>/dev/null || echo -n`**
  • Clears or resets the terminal display on startup.
  • Avoids weird glitches when switching sessions.

---

### 📄 `.minttyrc`

```ini
Charset=UTF-8
Locale=en_US
FontHeight=14
```

### What it does:

* **`Charset=UTF-8`**           
  • Forces Mintty to use UTF-8 (`65001`) charset.

* **`Locale=en_US`**          
  • Sets locale for correct US formatting.        

* **`FontHeight=14`**          
  • Sets font size for better readability.

---

### 📄 `a68g-utf8.bat`

```bat
@echo off
chcp 65001 > nul
"LETTER:\Users\your_username\LOCATION\algol68g-3.5.14.win32\algol68g-3.5.14\bin\a68g.exe" %*
```

### What it does:

* **`@echo off`**      
  • Prevents the batch file from displaying its own commands when running.

* **`chcp 65001 > nul`**           
  • Sets console code page to UTF-8 (`65001`) and `> nul` hides command output.                

* **`"…\a68g.exe" %*`**        
  • Executes ALGOL 68 compiler with any parameters you pass (`%*`).            