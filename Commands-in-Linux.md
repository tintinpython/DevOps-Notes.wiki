<HTML><HEAD></HEAD><BODY><!--StartFragment --><p>Absolutely, Nitin. Here's a curated cheat sheet of <strong><code>ls</code> command variants with examples</strong>, tailored for audit scripting, file inspection, and team training. These examples cover everything from basic usage to advanced sorting and security checks.</p>
<hr />
<h2>📦 Basic Listing</h2>

Command | Description
-- | --
ls | List files in current directory
ls /etc | List contents of /etc directory
ls -1 | One file per line (great for scripting)


<hr />
<h2>🧠 Bonus: Combine with <code>find</code> or <code>watch</code></h2>
<pre><code class="language-bash">watch -n 5 'ls -lh /var/log'     # Monitor log file growth
find /etc -name &quot;*.conf&quot; -exec ls -l {} \;  # Audit config files
</code></pre>
<hr />
<p>If you'd like, I can help you wrap these into a modular CLI tool or cheat sheet for your cyber lab and onboarding toolkit. Want to visualize this as a mind-map next?</p>
<!--EndFragment --></BODY></HTML>