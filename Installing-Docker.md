# Step-by-step guide on installing Docker Desktop (Microsoft Windows)

## Preparations

1. First we need to make sure we have the software installed to make virtualisation happen. Dockers works with two options, we are going to use WSL.
     * Hold the Windows key down and press R.
     * In the "Run" window that appears, type `cmd` and press enter.
     * Inside the terminal that appears, type `wsl` and press enter.
     * If WSL is already installed, then a large amount of information will be thrown at you, if not, type `wsl --install`.
     * To double-check that WSL is not just installed, but also enabled: go to the Start menu, search for `turn windows`, 
       and open "Turn Windows Features On/Off". Scroll down the list, and make sure that Windows Subsystem for Linux is enabled.

2. Downloading the Docker Desktop installer
  * 