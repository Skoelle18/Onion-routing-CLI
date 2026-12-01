# Guided installers

These scripts check what is already installed before doing anything. They do
**not** run a full system update or upgrade. A package manager index refresh is
done only when an APT package actually needs to be installed on Linux.

When a required tool is missing or older than the supported version, the script
asks before installing that specific tool. Optional tools are skipped unless
you agree. Every failure prints:

```text
ISSUE: what failed
WHY:   the likely cause
FIX:   the command or action to continue
```

## Linux (CachyOS/Arch, Debian/Ubuntu, Fedora)

```bash
chmod +x install/install-linux.sh
./install/install-linux.sh
```

The script also works if you copy it to the project root and run
`./install-linux.sh`; it searches upward for the directory containing
`CMakeLists.txt`.

Run it as your normal user, not with `sudo`. The script uses `sudo` only for
package installation. Running it as root creates root-owned build files and a
root-owned Vagrant VM that your normal user cannot manage.

The script:

1. Detects the package manager from `/etc/os-release`.
2. Checks versions of `g++` (7.0+), `cmake` (3.16+), `git` (2.0+), `python3`
   (3.6+), OpenSSL (1.1.1+ with headers), and GoogleTest.
3. Installs only the specific packages that are missing or too old.
4. Checks optional Vagrant (2.2+), VirtualBox (6.1+), and Tailscale.
5. Builds, runs `ctest`, and offers to provision a relay VM with a hidden
   Tailscale auth-key prompt.

Supported environment overrides:

```bash
# Automatically accept installs of missing/outdated tools.
FORCE_INSTALL=1 ./install/install-linux.sh

# Never prompt. Required missing/outdated tools produce an ISSUE/WHY/FIX error.
NONINTERACTIVE=1 ./install/install-linux.sh
```

Secrets are never written to disk. If a step fails, apply the printed `FIX`
and rerun; completed steps are safe to repeat.

## Windows 11 (Command Prompt)

Double-click `install\install-windows.cmd`, or run:

```cmd
install\install-windows.cmd
```

The wrapper launches PowerShell with the installer. The installer checks first:

- **Git** 2.0+ via `git --version`; common install paths are checked even if
  the current PowerShell session has a stale `PATH`.
- **CMake** 3.16+ via `cmake --version`, or **4.2+** when Visual Studio 2026 is
  selected (`Visual Studio 18 2026` generator).
- **Visual Studio 2022 or 2026** with C++ tools via `vswhere.exe`. It accepts
  VS 2022 Build Tools (`VCTools`), full VS with `NativeDesktop`, or installs
  exposing `Microsoft.VisualStudio.Component.VC.Tools.x86.x64`.
- **vcpkg**: bootstraps only if `vcpkg.exe` does not exist.
- **vcpkg ports**: runs `vcpkg list` and installs only missing
  `openssl:x64-windows` / `gtest:x64-windows` ports.
- Optional **Tailscale**, **VirtualBox** (6.1+), and **Vagrant** (2.2+).

It then configures with the matching generator (`Visual Studio 17 2022` for VS
17, or `Visual Studio 18 2026` for VS 18), builds, runs tests in `Release`, and
produces:

```text
build\Release\onion.exe
```

Flags:

```cmd
:: Skip Tailscale/VirtualBox/Vagrant and relay provisioning.
install\install-windows.cmd -SkipVagrant

:: Also skip the build-tool checks. Use this only when your toolchain is ready.
install\install-windows.cmd -SkipOptional

:: Automatically accept installs of missing/outdated tools.
install\install-windows.cmd -ForceInstall
```

`winget` is required only if a tool actually needs to be installed. If it is
missing, the installer prints how to install App Installer from the Microsoft
Store.

## Manual steps the installers cannot do

See **Manual steps required even with the installers** in `README.md`. In
short: the installers can install clients and VMs, but you must create/sign in
to Tailscale, generate an auth key, log in on both physical laptops, copy relay
public keys into `relays.conf`, and start `onion listen` yourself.

## Common fixes

| Symptom | Fix |
| --- | --- |
| `winget` not found | Install App Installer from the Microsoft Store. |
| Git/CMake reported missing but `git --version` works | Open a fresh Administrator PowerShell. The installer now checks `Microsoft\WinGet\Links` and common install paths even when the current session has a stale `PATH`. |
| winget says “No available upgrade found” | That means the package is already installed and current. The installer continues and rechecks the tool; rerun in a fresh PowerShell if detection still fails. |
| Visual Studio generator error | Install VS 2022 or VS 2026 with “Desktop development with C++”. VS 18 requires CMake 4.2+. If Git/CMake appear missing right after install, open a fresh Administrator PowerShell because `winget` PATH changes do not affect the current session. |
| OpenSSL not found in CMake | Run `%USERPROFILE%\vcpkg\vcpkg.exe install openssl:x64-windows gtest:x64-windows`. |
| `vboxdrv` not loading on Linux | Reboot, load `vboxdrv`, or sign VirtualBox kernel modules for Secure Boot. |
| Vagrant says the VM was created by UID 0 | Do not run `vagrant` or the installer with `sudo`. Remove the root-owned VM once with `sudo vagrant destroy -f`, then rerun as your normal user. |
| Tailscale IP missing | Run `tailscale up` on Linux or sign in via the system tray on Windows, then `tailscale ip -4` / `tailscale.exe ip -4`. |
| Tailscale says `invalid key` | The key was revoked, expired, already used if one-use, or generated in another tailnet. Generate a fresh key and rerun provisioning. |
| `vagrant up` fails | Read the `default:` output above first; it names the actual failed step. Then run `vagrant up --debug` and check apt/package access, Tailscale auth key, VirtualBox, and internet access. |
| `relay public key not found` | The VM was up but had not finished provisioning. The installer re-runs `vagrant provision` automatically; if it persists, run it manually with the same `TS_AUTHKEY` and relay variables. |
| `Could not get lock /var/lib/dpkg/lock-frontend` | Another package operation is running inside the VM. Provisioning now waits up to 180 seconds. If it times out, `vagrant ssh`, inspect `ps -fp <pid>`, wait or kill a stale apt process, then rerun provisioning. |
| Tests fail on Windows | Run `ctest --test-dir build -C Release --output-on-failure -V`. |

## Security note

Never commit Tailscale auth keys or private keys. The installers prompt for the
auth key at runtime and pass it only as an environment variable to `vagrant up`.
