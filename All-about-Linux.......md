<HTML><HEAD></HEAD><BODY><!--StartFragment --><p>Absolutely, Nitin — here’s a <strong>comprehensive Linux fundamentals guide</strong> tailored for your DevOps and security mindset. It covers everything from the <strong>boot process</strong> to <strong>file permissions</strong>, <strong>filesystem hierarchy</strong>, <strong>essential config files</strong>, <strong>core commands</strong> (<code>find</code>, <code>awk</code>, <code>sed</code>), and <strong>bash scripting</strong>, plus <strong>interview questions</strong> to sharpen your edge.</p>
<hr />
<h2>🧠 Linux Fundamentals for DevOps &amp; Security</h2>
<h3>🔥 1. Boot Process Overview</h3>
<pre><code class="language-plaintext">BIOS/UEFI → Bootloader (GRUB) → Kernel → init/systemd → Runlevel/Targets → User Space
</code></pre>
<ul>
<li><strong>BIOS/UEFI</strong>: Initializes hardware</li>
<li><strong>GRUB</strong>: Loads the kernel and initrd</li>
<li><strong>Kernel</strong>: Manages hardware, mounts root filesystem</li>
<li><strong>init/systemd</strong>: Initializes services and targets</li>
<li><strong>Runlevels/Targets</strong>: Defines system state (multi-user, graphical, etc.)</li>
</ul>
<p>🧠 Tip: Use <code>dmesg</code>, <code>journalctl</code>, and <code>systemctl</code> to debug boot issues.</p>
<hr />
<h3>🔐 2. File Permissions &amp; Ownership</h3>

Symbol | Meaning
-- | --
r | Read
w | Write
x | Execute


<p>🧠 Use <code>grep</code>, <code>cat</code>, and <code>vim</code> to inspect and edit configs.</p>
<hr />
<h3>🧰 5. Essential Linux Commands</h3>
<h4>🔍 <code>find</code></h4>
<pre><code class="language-bash">find /var/log -name &quot;*.log&quot; -mtime -7
</code></pre>
<p>Search files by name, type, size, time.</p>
<h4>🧠 <code>awk</code></h4>
<pre><code class="language-bash">awk -F: '{print $1,$3}' /etc/passwd
</code></pre>
<p>Pattern scanning and text extraction.</p>
<h4>🧼 <code>sed</code></h4>
<pre><code class="language-bash">sed 's/error/ERROR/g' logfile.txt
</code></pre>
<p>Stream editor for substitution, deletion, insertion.</p>
<h4>🐚 Bash Scripting</h4>
<pre><code class="language-bash">#!/bin/bash
for file in *.log; do
  echo &quot;Processing $file&quot;
  grep &quot;ERROR&quot; &quot;$file&quot; &gt;&gt; errors.txt
done
</code></pre>
<p>🧠 Use <code>set -e</code>, <code>trap</code>, and logging for production-grade scripts.</p>
<hr />
<h2>🎯 DevOps-Oriented Interview Questions</h2>
<h3>🔧 Linux &amp; Scripting</h3>
<ul>
<li>Explain the Linux boot process step-by-step.</li>
<li>How do you troubleshoot a failed service in systemd?</li>
<li>What’s the difference between hard and soft links?</li>
<li>How do you find the top 5 largest files in <code>/var</code>?</li>
<li>Write a script to monitor disk usage and alert if above 80%.</li>
</ul>
<h3>🔐 Permissions &amp; Security</h3>
<ul>
<li>What is the sticky bit and where is it used?</li>
<li>How do you secure a script that handles secrets?</li>
<li>How do you audit SUID binaries on a Linux system?</li>
</ul>
<h3>📦 File System &amp; Configs</h3>
<ul>
<li>What’s the role of <code>/etc/fstab</code> and how do you test changes?</li>
<li>How do you mount an NFS share manually?</li>
<li>What’s the difference between <code>/proc</code> and <code>/sys</code>?</li>
</ul>
<hr />
<h2>📚 Recommended Learning Resources</h2>
<ul>
<li><a href="https://www.howtouselinux.com/post/linux-basics">Linux Basics Guide</a> — covers boot, permissions, scripting, and more</li>
<li><a href="https://www.geeksforgeeks.org/linux-unix/linux-commands-cheat-sheet/">GeeksforGeeks Linux Cheat Sheet</a> — great for command recall and shortcuts</li>
<li><a href="https://dev.to/saimon23/linux-file-system-and-permissions-a-detailed-guide-58af">Linux File System &amp; Permissions Deep Dive</a> — excellent for visual learners</li>
</ul>
<hr />
<p>Want this turned into a mind-map or cheat sheet for interview prep? I can scaffold that next.</p>
<!--EndFragment --></BODY></HTML>Absolutely, Nitin — here’s a **comprehensive Linux fundamentals guide** tailored for your DevOps and security mindset. It covers everything from the **boot process** to **file permissions**, **filesystem hierarchy**, **essential config files**, **core commands** (`find`, `awk`, `sed`), and **bash scripting**, plus **interview questions** to sharpen your edge.

---

## 🧠 Linux Fundamentals for DevOps & Security

### 🔥 1. Boot Process Overview

```plaintext
BIOS/UEFI → Bootloader (GRUB) → Kernel → init/systemd → Runlevel/Targets → User Space
```

- **BIOS/UEFI**: Initializes hardware
- **GRUB**: Loads the kernel and initrd
- **Kernel**: Manages hardware, mounts root filesystem
- **init/systemd**: Initializes services and targets
- **Runlevels/Targets**: Defines system state (multi-user, graphical, etc.)

🧠 Tip: Use `dmesg`, `journalctl`, and `systemctl` to debug boot issues.

---

### 🔐 2. File Permissions & Ownership

| Symbol | Meaning |
|--------|---------|
| `r` | Read |
| `w` | Write |
| `x` | Execute |

- **View permissions**: `ls -l`
- **Change permissions**: `chmod 755 file.sh`
- **Change owner/group**: `chown user:group file.txt`

🧠 Special bits:
- `s`: Setuid/setgid
- `t`: Sticky bit (used in `/tmp`)

---

### 📁 3. Filesystem Hierarchy

| Directory | Purpose |
|-----------|---------|
| `/bin` | Essential binaries |
| `/etc` | Configuration files |
| `/var` | Logs, spool files |
| `/home` | User directories |
| `/opt` | Optional software |
| `/tmp` | Temporary files |
| `/usr` | User programs and libraries |
| `/dev` | Device files |
| `/proc` | Kernel and process info (virtual FS)

🧠 Use `df -h`, `du -sh`, and `mount` to inspect disk usage and mounts.

---

### ⚙️ 4. Important Config Files

| File | Purpose |
|------|---------|
| `/etc/fstab` | Mount points and filesystems |
| `/etc/passwd` | User account info |
| `/etc/shadow` | Encrypted passwords |
| `/etc/group` | Group definitions |
| `/etc/hostname` | System hostname |
| `/etc/hosts` | Local DNS resolution |
| `/etc/network/interfaces` or `/etc/netplan/` | Network config |
| `/etc/systemd/system/` | Custom service units |

🧠 Use `grep`, `cat`, and `vim` to inspect and edit configs.

---

### 🧰 5. Essential Linux Commands

#### 🔍 `find`
```bash
find /var/log -name "*.log" -mtime -7
```
Search files by name, type, size, time.

#### 🧠 `awk`
```bash
awk -F: '{print $1,$3}' /etc/passwd
```
Pattern scanning and text extraction.

#### 🧼 `sed`
```bash
sed 's/error/ERROR/g' logfile.txt
```
Stream editor for substitution, deletion, insertion.

#### 🐚 Bash Scripting
```bash
#!/bin/bash
for file in *.log; do
  echo "Processing $file"
  grep "ERROR" "$file" >> errors.txt
done
```

🧠 Use `set -e`, `trap`, and logging for production-grade scripts.

---

## 🎯 DevOps-Oriented Interview Questions

### 🔧 Linux & Scripting
- Explain the Linux boot process step-by-step.
- How do you troubleshoot a failed service in systemd?
- What’s the difference between hard and soft links?
- How do you find the top 5 largest files in `/var`?
- Write a script to monitor disk usage and alert if above 80%.

### 🔐 Permissions & Security
- What is the sticky bit and where is it used?
- How do you secure a script that handles secrets?
- How do you audit SUID binaries on a Linux system?

### 📦 File System & Configs
- What’s the role of `/etc/fstab` and how do you test changes?
- How do you mount an NFS share manually?
- What’s the difference between `/proc` and `/sys`?

---

## 📚 Recommended Learning Resources

- [[Linux Basics Guide](https://www.howtouselinux.com/post/linux-basics)](https://www.howtouselinux.com/post/linux-basics) — covers boot, permissions, scripting, and more  
- [[GeeksforGeeks Linux Cheat Sheet](https://www.geeksforgeeks.org/linux-unix/linux-commands-cheat-sheet/)](https://www.geeksforgeeks.org/linux-unix/linux-commands-cheat-sheet/) — great for command recall and shortcuts  
- [[Linux File System & Permissions Deep Dive](https://dev.to/saimon23/linux-file-system-and-permissions-a-detailed-guide-58af)](https://dev.to/saimon23/linux-file-system-and-permissions-a-detailed-guide-58af) — excellent for visual learners

---

<HTML><HEAD></HEAD><BODY><!--StartFragment --><p>Absolutely, Nitin — here’s a <strong>DevOps-ready cheat sheet</strong> of essential Linux commands, tailored for your infrastructure and audit workflows. These commands cover <strong>file operations</strong>, <strong>system monitoring</strong>, <strong>networking</strong>, <strong>permissions</strong>, and <strong>debugging</strong>, with syntax and examples you can plug into scripts or use interactively.</p>
<hr />
<h2>🧠 Linux Command Cheat Sheet</h2>
<h3>📁 File &amp; Directory Operations</h3>

Command | Description | Example
-- | -- | --
cp | Copy files/directories | cp file.txt /backup/
mv | Move or rename | mv old.txt new.txt
rm | Remove files/directories | rm -rf /tmp/logs/
ls | List contents | ls -l /var/log
cat | View file contents | cat /etc/passwd
touch | Create empty file | touch newfile.txt
mkdir | Create directory | mkdir -p /data/archive
find | Search files | find /var -name "*.log"


<hr />
<h3>🧠 Bonus Interview Questions</h3>
<ul>
<li>How does <code>strace</code> help in debugging a failed binary?</li>
<li>What’s the difference between <code>chroot</code> and a container?</li>
<li>How do you recursively change ownership of a directory?</li>
<li>How would you find and delete files older than 30 days?</li>
<li>What’s the difference between <code>ps aux</code> and <code>top</code>?</li>
</ul>
<hr />
<p>Want this turned into a printable cheat sheet or visual mind-map for interview prep? I can scaffold that next.</p>
<!--EndFragment --></BODY></HTML>