## Welcome, new developer!

So you wanna start working on LATE? Here are the steps you'll need to take to get started. These can also be found on the sidebar to the right.

Firstly, you'll need some prior knowledge about **Git** and **Javascript** as everything else stems from that! If you are on the RCOS team then these topics will be taught to you and you will be given resources on them.

If you want to understand the process of setting your computer up, go through the steps on the sidebar starting with step 0. If you just want to get setup ASAP, see below.

### Quickstart Script
<details>
<summary><b>If on Windows</b></summary>
Install Ubuntu 18.04 (WSL) from PowerShell:
<ol>
	<li><code>Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux</code></li>
	<li><code>Invoke-WebRequest -Uri https://aka.ms/wsl-ubuntu-1804 -OutFile Ubuntu.appx -UseBasicParsing</code></li>
	<li><code>Add-AppxPackage .\Ubuntu.appx</code></li>
	<li>Open "bash" from the start menu and setup your account
	<li>Run the quickstart script below</li>
</ol>
</details>

Run this in a terminal in Linux or MacOS or in bash on WSL:
```
bash -c "$(curl -L -o- tiny.cc/setuplate)"
```

This will:
- install nvm
- install node
- install git
- configure git
- clone the late repo in your home folder
- download all dependencies
- checkout to the `dev` branch

If you are interested in *what* is going on within these steps and would like to install and set everything up **manually*, follow the detailed guide on the right sidebar starting with Step 0.