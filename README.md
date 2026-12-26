# WSL Ubuntu: Development Setup (8 GB RAM-এর PC-তে)

এই গাইডে WSL-এর RAM ঠিক করা, Node.js install করা, project clone করা এবং VS Code দিয়ে WSL-এ কাজ করা দেখানো হয়েছে।

**আগে যা লাগবে:** WSL-এ Ubuntu এবং Docker install করা থাকতে হবে।
👉 [Docker Installation on Ubuntu](https://github.com/Omarmdwasimuddin/Docker-Installation-on-Ubuntu)

> **কোন command কোথায় চালাবে:** `powershell` লেখা block Windows PowerShell-এ, আর `bash` লেখা block Ubuntu terminal-এ।

---

## ১. Project folder ও resource দেখা

**Ubuntu:**

```bash
mkdir -p ~/projects
cd ~/projects
free -h && df -h ~
df -h /mnt/c
```

| Command | কাজ |
|---|---|
| `mkdir -p ~/projects` | Home-এর ভেতরে `projects` folder বানায় |
| `free -h` | RAM ও Swap দেখায় |
| `df -h ~` | Ubuntu-র disk-এর খালি জায়গা |
| `df -h /mnt/c` | Windows-এর C drive-এর খালি জায়গা |

> 💡 Project সবসময় `~/projects`-এ রাখো, `/mnt/c`-তে নয়। Ubuntu-র নিজের file system-এ কাজ অনেক দ্রুত হয়।

---

## ২. WSL-এর RAM limit সেট করা

**PowerShell:**

```powershell
notepad $env:USERPROFILE\.wslconfig
```

File-এ এটি লিখে save করো:

```ini
[wsl2]
memory=5GB
swap=4GB
```

তারপর WSL restart করো:

```powershell
wsl --shutdown
wsl free -h
```

`Mem` total প্রায় **4.8–4.9 Gi** আর `Swap` **4.0 Gi** দেখালে কাজ হয়ে গেছে।

> ⚠️ `wsl --shutdown` চালালে সব WSL terminal ও Docker container বন্ধ হয়ে যায়। আগে কাজ save করে নাও।

### 8 GB RAM-এ ভালো থাকার উপায়

- Windows-এর জন্য প্রায় 2.7 GB থাকবে। Chrome-এ অনেক tab রাখলে lag করলে `memory=4GB` করে দাও।
- অদরকারি container `docker stop` করে রাখো।
- Hosted database (যেমন Supabase) ব্যবহার করলে local PostgreSQL চালানোর RAM বাঁচবে।
- নিয়মিত Docker নিয়ে কাজ করলে **16 GB**-তে upgrade সবচেয়ে বেশি কাজে দেবে।

### RAM কেনার আগে দেখে নাও (PowerShell)

```powershell
# লাগানো RAM-গুলোর তথ্য
Get-CimInstance Win32_PhysicalMemory | Select-Object DeviceLocator, Capacity, Speed

# মোট slot কয়টি
Get-CimInstance Win32_PhysicalMemoryArray | Select-Object MemoryDevices
```

মোট slot থেকে লাগানো RAM-এর সংখ্যা বাদ দিলে খালি slot-এর ধারণা পাবে। Laptop-এ RAM soldered থাকতে পারে, তাই model-এর spec-ও মিলিয়ে নিও।

---

## ৩. Node.js install করা

**Ubuntu:** আগে দেখো Node আছে কিনা:

```bash
which node
node -v
npm -v
```

কিছু না দেখালে, অথবা path `/mnt/c/...` দিয়ে শুরু হলে (মানে Windows-এর Node), **nvm** দিয়ে install করো:

```bash
sudo apt update && sudo apt install -y curl git
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.5/install.sh | bash
source ~/.bashrc
nvm install --lts
```

---

## ৪. Project clone করা

```bash
cd ~/projects
git clone <your-repo-url>
cd <repo-name>
npm install
code .
```

`<your-repo-url>` ও `<repo-name>`-এর জায়গায় নিজের repository-র তথ্য বসাও।

---

## ৫. VS Code: `wsl.localhost` popup এলে

<img width="1090" height="510" alt="wsl.localhost security popup" src="https://github.com/user-attachments/assets/fb25952d-d7ea-4215-8d9c-dea43e63e6dd" />

`wsl.localhost` তোমার নিজের PC-র Ubuntu, বাইরের কোনো server নয়। তবে এই popup মানে সম্ভবত VS Code folder-টি **network path** হিসেবে খুলছে, WSL extension দিয়ে নয়। তাই শুধু Allow না দিয়ে:

1. Popup-এ **Cancel** দাও।
2. VS Code-এ `Ctrl+Shift+X` চেপে `WSL` search করো, Microsoft-এর **WSL** extension install করো।
3. VS Code পুরো বন্ধ করো।
4. Ubuntu terminal থেকে আবার খোলো:

```bash
cd ~/projects/<repo-name>
code .
```

<img width="1512" height="791" alt="WSL extension দিয়ে VS Code" src="https://github.com/user-attachments/assets/7d36b550-7cea-4079-9a89-8172ab1cd3cf" />

---

## ৬. Restricted Mode বন্ধ করা

<img width="978" height="848" alt="VS Code-এ WSL: Ubuntu ও Restricted Mode" src="https://github.com/user-attachments/assets/85b38582-6c00-4c83-a1dd-5b1436cfe8d8" />

নিচের কোণে **WSL: Ubuntu** দেখালে সংযোগ সফল ✅

1. উপরের bar-এ **Manage** click করো।
2. **Trust** button চাপো।

> ⚠️ শুধু নিজের বা বিশ্বস্ত folder-ই trust করো। অচেনা repository trust করলে তার ভেতরের code চলতে পারে।

এরপর `` Ctrl+` `` চেপে terminal খুলে `node -v` চালিয়ে যাচাই করো।

---

## ⚠️ Backup সতর্কতা

Ubuntu uninstall করলে বা `wsl --unregister` চালালে ভেতরের **সব file মুছে যাবে**। তাই:

- Code নিয়মিত GitHub-এ **push** করো।
- `.env`-এর মতো file-এর আলাদা **backup** রাখো (এগুলো GitHub-এ push করবে না)।
