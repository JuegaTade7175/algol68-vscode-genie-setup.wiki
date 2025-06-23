<html>
<body>
<!--StartFragment--><html><head></head><body><p>Perfecto. Aquí te dejo el <strong>texto listo para que copies a tu Wiki (en formato GitHub)</strong>, explicando qué hace cada parte de <code inline="">.bashrc</code>, <code inline="">.minttyrc</code> y tu <code inline="">.bat</code>:</p>
<hr>
<h1>📝 Configuration Files Reference</h1>
<p>This page explains the content and purpose of the key configuration files used in this project:</p>
<ul>
<li>
<p><code inline="">.bashrc</code> (for Git Bash terminal)</p>
</li>
<li>
<p><code inline="">.minttyrc</code> (for Mintty / Git Bash terminal appearance)</p>
</li>
<li>
<p><code inline="">a68g-utf8.bat</code> (used to ensure proper UTF-8 execution on Windows)</p>
</li>
</ul>
<hr>
<h2>1️⃣ <code inline="">.bashrc</code></h2>
<pre><code class="language-bash">export LANG=en_US.UTF-8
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
<p>Si quieres te puedo generar la sección completa en inglés si es para tu Wiki — me avisas. 🚀</p></body></html><!--EndFragment-->
</body>
</html>