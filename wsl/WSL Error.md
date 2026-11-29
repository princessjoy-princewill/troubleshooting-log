# WSL Installation Errors: What Went Wrong and How I Fixed It

A troubleshooting log from installing Windows Subsystem for Linux (WSL) on my Windows PC. It covers an interrupted install, the errors that followed, every command I tried, and the sequence that finally worked.

## Why this repo exists

Linux commands came up in my cloud and DevOps studies, so I needed a working Linux environment before going further. The WSL install took about three days of troubleshooting. This repo is a record of that process, so I can refer back to it and so anyone hitting the same errors can find a path quickly.

## Environment

- **OS:** Windows 11, Version 26H2
- **Install method:** terminal (`wsl --install`)
- **Distro:** Ubuntu

## Caution‼️ before you copy anything

Some commands below are destructive. For example, `wsl --unregister Ubuntu` permanently deletes that distro and everything stored in it, and `winget uninstall --remove-data` removes WSL's data. I ran them on a fresh install with nothing to lose. Do not run them if you have files inside WSL that you need. Commands that use `dism` and `bcdedit` need an elevated (Administrator) terminal.
Also, some commands (such as `netsh int ip reset all` and `bcdedit /set hypervisorlaunchtype auto`) may require a Windows reboot to take full effect, and restarting can also clear locked WSL/installer states between steps.

## Timeline of what happened

| Step | What happened | Error / result |
|------|---------------|----------------|
| 1 | Started the WSL install from the terminal | Internet connection dropped and the install stopped midway |
| 2 | Tried to install again | Leftover files from the interrupted session blocked a clean install |
| 3 | Deleted everything and retried | `0x80072eff` |
| 4 | Kept troubleshooting and reinstalling | `Wsl/Service/E_UNEXPECTED` (catastrophic failure) |
| 5 | Reset the network stack, then ran `wsl --update --web-download` and `wsl --update` | Installation completed and WSL ran correctly |

## What finally worked

```
netsh winsock reset
netsh int ip reset all (reset PC after)
netsh winhttp reset proxy
ipconfig /flushdns
wsl --update --web-download
wsl --update
```

Running `wsl --update` on its own earlier in the process did not fix it. It only worked after the network resets and the web-download update.

If `wsl` or `wsl --install -d Ubuntu` still acts up after the network resets, reboot Windows before running `wsl --update --web-download` and `wsl --update`.

## Everything I tried, in order

I grouped the commands by phase, and some repeats are merged. Several commands (like `wsl --install -d Ubuntu` and `wsl --list -v`) were run many times across phases.

### Phase 1: Retrying the install after the interruption

```
wslconfig /unregister Ubuntu
wsl --install
winget install --id Microsoft.WSL --force
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
wsl --install
```

- `wslconfig /unregister Ubuntu` removes the Ubuntu distro using the older command.
- `winget install --id Microsoft.WSL --force` reinstalls the WSL package.
- The two `dism` commands enable the Windows features WSL depends on.

### Phase 2: Removing and re-enabling WSL completely

```
wsl --unregister Ubuntu
winget uninstall --id Microsoft.WSL --force
Get-AppxPackage *WindowsSubsystemForLinux* | Remove-AppxPackage
dism.exe /online /disable-feature /featurename:Microsoft-Windows-Subsystem-Linux /norestart
dism.exe /online /disable-feature /featurename:VirtualMachinePlatform /norestart
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
winget install --id Microsoft.WSL --force
wsl --install -d Ubuntu
wsl --update
wsl -l -v
wsl -d Ubuntu
```

- The `Get-AppxPackage` command removes the Store version of WSL.
- Disabling and then re-enabling the two Windows features gives a clean reset of them.
- `wsl -l -v` lists installed distros with their state and WSL version.

### Phase 3: Checking the hypervisor and available distros

```
bcdedit /set hypervisorlaunchtype auto
wsl -l -v
wsl.exe --list --online
wsl --install -d Ubuntu
```

- `bcdedit /set hypervisorlaunchtype auto` makes sure the Windows hypervisor starts at boot, which WSL 2 needs.
- `wsl.exe --list --online` shows the distros available to install.

### Phase 4: Uninstalling WSL and Ubuntu through winget

```
wsl --shutdown
wsl --unregister Ubuntu
winget list wsl
winget uninstall --id Microsoft.WSL --remove-data
winget uninstall --id Microsoft.WSL
winget uninstall --id canonical.ubuntu
wsl --list
wsl --install
wsl --install -d Ubuntu
wsl --list -v
winget uninstall wsl
winget uninstall canonical.ubuntu
winget uninstall microsoft.wsl
wsl --list --verbose
```

- `wsl --shutdown` stops all running distros and the WSL virtual machine.
- `winget list wsl` shows what winget has installed that matches WSL.

### Phase 5: Network resets and web-download update

```
wsl --update --web-download
wsl
wsl --shutdown
netsh winsock reset
netsh int ip reset all
netsh winhttp reset proxy
ipconfig /flushdns
wsl
wsl --install -d Ubuntu
wsl
wsl --update --web-download
wsl --update
```

- `wsl --update --web-download` downloads the WSL update from GitHub instead of the Microsoft Store.
- `netsh winsock reset` resets the Windows network socket settings to default.
- `netsh int ip reset all` resets the TCP/IP stack settings.
- `netsh winhttp reset proxy` clears any proxy configuration.
- `ipconfig /flushdns` clears the DNS cache.

## Lessons learned

- **Check your connection before installing.** An interrupted install started the whole chain of errors.
- **Be careful with "delete everything and start again."** Note what you remove so you know what changed if new errors appear.
- **Read the exact error code.** `0x80072eff` and `Wsl/Service/E_UNEXPECTED` are both searchable, and the answers led me to the fix.
- **Keep a log of the commands you run.** Without one, a three-day troubleshooting session is impossible to retrace.
- **Troubleshooting is part of the work.** A "simple" installation turned into a useful lesson in reading errors and researching solutions.

## Credits

The commands that got WSL working came from a comment on Stack Overflow by [Isabelle Martz](https://stackoverflow.com/users/isabelle-martz?tab=profile), posted under an answer to the question "Why am I getting catastrophic failure when installing WSL on Windows 10?" : [link to the comment](https://stackoverflow.com/questions/79157482/why-am-i-getting-catastrophic-failure-when-installing-wsl-on-windows-10#comment140539903_79268406)

The post was not about my exact problem, but the commenter's suggestion is what worked for me: run `wsl --update --web-download` first, then `wsl --update`. 

Thank you to the community members who take the time to answer these questions.
