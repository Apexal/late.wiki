# Welcome, new developer!

So you wanna start working on LATE? Here are the steps you'll need to take to get started with the late repo on your computer.

**Jump To:** [Video](#-video-guide) | [Step 1](#-step-1-quickstart-script) | [Step 2](#-step-2-visual-studio-code-editor) | [Step 3](#-step-3-vue-devtools-browser-extension)

---

## 📺 Video Guide
*[coming soon]*

---

### 🧰 Step 1: Quickstart Script 
<details>
<summary><b>If on Windows</b></summary>
Install Ubuntu 18.04 (WSL) from PowerShell:
<ol>
	<li><code>Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux</code></li>
	<li><code>Invoke-WebRequest -Uri https://aka.ms/wsl-ubuntu-1804 -OutFile Ubuntu.appx -UseBasicParsing</code></li>
	<li><code>Add-AppxPackage .\Ubuntu.appx</code></li>
	<li>Open "bash" from the start menu and setup your account <b>(don't forget your username and password!)</b>
	<li>Run the quickstart script below</li>
</ol>
</details>

Run this in a terminal in Linux or MacOS or in bash on WSL:
```
bash -c "$(curl -L -o- tiny.cc/setuplate)"
```

<details><summary><b>Script Details</b></summary>
What does this script do?
<ol>
<li>install nvm</li>
<li>install node</li>
<li>install git</li>
<li>configure git</li>
<li>clone the late repo in your home folder</li>
<li>download all dependencies</li>
<li>checkout to the `dev` branch</li>
</details>

TODO: terminal recording

**You will now have a folder in your home directory called `late/`, e.g. `C:\Users\Frank\late` or `/home/frank/late`. This is where all of LATE is stored locally on your computer.**

---

### 👩‍💻 Step 2: Visual Studio Code Editor
Install **Visual Studio Code Editor** [here](https://code.visualstudio.com/download) and install the following extensions:
- ESLint [`dbaeumer.vscode-eslint`](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
- Vetur [`octref.vetur`](https://marketplace.visualstudio.com/items?itemName=octref.vetur)
- Live Share [`ms-vsliveshare.vsliveshare`](https://marketplace.visualstudio.com/items?itemName=ms-vsliveshare.vsliveshare)

TODO: image

---

### 💻 Step 3: Vue Devtools Browser Extension
[Chrome Download](https://chrome.google.com/webstore/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd) | [Firefox Download](https://addons.mozilla.org/en-US/firefox/addon/vue-js-devtools/)

TODO: image