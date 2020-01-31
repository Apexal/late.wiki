> This guide will setup late and its dependencies on your computer as well as the required software you need for development.

**Jump To:** [Video](#-video-guide) | [Step 1](#-step-1-quickstart-script) | [Step 2](#-step-2-env-file) | [Step 3](#-step-3-visual-studio-code-editor) | [Step 4](#-step-4-vue-devtools-browser-extension)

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

### 🤐 Step 2: .env File
At this point you have the files for LATE on your computer but in order to actually run it you need all of our secrets and passwords
that allows us to connect to the database, use Google APIs, etc. These are stored in a file named `.env` in the root folder of `late/`. **THIS MUST BE NAMED `.env` and NOT `env` OR ANYTHING ELSE OR THE INFO CAN BE LEAKED**

Frank will send you this file when joining the team. If this does not happen, message him and ask for it.

---

### 👩‍💻 Step 3: Visual Studio Code Editor
Install **Visual Studio Code Editor** [here](https://code.visualstudio.com/download) and install the following extensions:
- ESLint [`dbaeumer.vscode-eslint`](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
- Vetur [`octref.vetur`](https://marketplace.visualstudio.com/items?itemName=octref.vetur)
- Live Share [`ms-vsliveshare.vsliveshare`](https://marketplace.visualstudio.com/items?itemName=ms-vsliveshare.vsliveshare)

<details><summary><b>If on Windows (WSL)</b></summary>
VSCode will prompt you to install the WSL extension. **INSTALL IT**
<img src="https://snipboard.io/6qsVbO.jpg">

Whenever you are working in the `late/` folder, make sure you have opened it up in WSL:
<img src="https://snipboard.io/7Mn6zL.jpg">
</details>

To run LATE, open two terminals in VSCode like so and run `npm run frontend` in one of them and `npm run backend` in the other:
![running LATE](https://snipboard.io/yhxrb6.jpg)

---

### 💻 Step 4: Vue Devtools Browser Extension
[Chrome Download](https://chrome.google.com/webstore/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd) | [Firefox Download](https://addons.mozilla.org/en-US/firefox/addon/vue-js-devtools/)

TODO: image

### Step 5: Running LATE

In VSCode, open two terminals and in one of them run `source .env` and then `npm run backend` and in the other terminal run `npm run frontend`