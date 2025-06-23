### 1️⃣ `.bashrc`

```bash
export LANG=en_US.UTF-8
export LC_ALL=en_US.UTF-8
export WINPTY_UTF8=1
alias a68g='/LETTER/Users/your_username/LOCATION/algol68g-3.5.14.win32/algol68g-3.5.14/bin/a68g-utf8.bat'
tput reset 2&gt;/dev/null || echo -n
</code></pre>
<h3>What each line does:</h3>

Line | Purpose
-- | --
export LANG=en_US.UTF-8 | Sets system language to UTF-8 (for proper character display in Git Bash).
export LC_ALL=en_US.UTF-8 | Forces locale (sorting, dates, etc.) to UTF-8.
export WINPTY_UTF8=1 | Enables UTF-8 encoding for winpty (used by Git Bash).
alias a68g='...' | Creates an alias so you can just type a68g myfile.a68 to run ALGOL 68 Genie.
tput reset ... | Clears the terminal at startup. If tput is not available, it prints nothing.


<hr>
<p>✅ <strong>Summary</strong><br>
Together, these files ensure that <strong>Git Bash</strong> and <strong>Command Prompt</strong> run ALGOL 68 Genie correctly with full UTF-8 support, matching the settings in your <code inline="">settings.json</code>.</p>
<hr>
<pre><code>
Si quieres, también te puedo hacer **la versión en inglés** o **en español** — tú me dices cuál prefieres para tu Wiki 🚀.
</code></pre></body></html><!--EndFragment-->
</body>
</html>