## Dependencies
### PipeWire (Recommended)
PipeWire is supported by all versions of this extension. PipeWire generally provides a cleaner UI experience in GNOME over using PulseAudio. Future versions of this extension may also leverage PipeWire only features for some enhancements.

**Required Software**
- PipeWire
- Avahi
- RAOP Discover Module [module-raop-discover] (Commonly installed via a `pipewire-zeroconf` package. Check your distribution's package manager)
  - On Fedora 42+ the module is installed via the `pipewire-config-raop` package by default.
  - See [User Guide | Troubleshooting](https://github.com/craw0967/pipewire-airplay-toggle/wiki/User-Guide#troubleshooting) for possible conflicts and resolution
- RTP Modules [module-rtp-send, module-rtp-recv] (Commonly installed via a `pipewire-zeroconf` package. Check your distribution's package manager)

### PulseAudio (Alternative - Supported in Versions 8 and later)
PulseAudio support is being added in Version 8 (corresponding with the version numbers on the GNOME Extensions website). While the intention is to have feature parity with PipeWire for as long as possible, the experience will be unavoidably different from the PipeWire experience in some ways.

**Required Software**
- PulseAudio
- Avahi
- RAOP Discover Module [module-raop-discover] (Commonly installed via a `pulseaudio-zeroconf` or `pulseaudio-module-raop` package. Check your distribution's package manager)
- RTP Modules [module-rtp-send, module-rtp-recv] (Commonly installed via a `pulseaudio-rtp` package. May also be included in your distribution's `pulseaudio-zeroconf` package. If the extension appears to be working but known available AirPlay speakers are not visible, this is probably missing.)

## Recommended Installation Method

[Install via the official GNOME Extensions website](https://extensions.gnome.org/extension/7652/pipewire-airplay-toggle/)

## Manual Installation

From the gnome-extensions tool man pages, these methods are mainly intended for testing, not as a replacement for the extension website. As extensions have privileged access to the user's session, it is advised to never load extensions from untrusted sources without carefully reviewing their content.

If you would like to install extensions from the Gnome Extension website without installing via a web browser, I do have a script that automates the process [here](https://github.com/craw0967/gnome-extension-install-script). Please carefully review the script and instructions before using it, as it is provided entirely without support, guarantees, or warranty.

### Option 1: Using the `extension_scripts.sh` Script and Gnome-Extensions Tool

1. Clone the repository and navigate to its root directory in the terminal.
2. Make the `extension_scripts.sh` script executable and run it with the 'package-extension' option:
```bash
chmod +x extension_scripts.sh
./extension_scripts.sh package-extension
```
3. Install the extension using the gnome-extension CLI application. The --force argument force installs the extension, even if another version has already been installed.
```bash
gnome-extensions install --force pipewire-airplay-toggle@craw0967.github.com.shell-extension.zip
```
4. Enable the extension:
```bash
gnome-extensions enable pipewire-airplay-toggle@craw0967.github.com
```

### Option 2: Manual Copy and Compile

1. Copy the `pipewire-airplay-toggle@craw0967.github.com` directory to your local or global extension directory.
    - Local extension directory path: `~/.local/share/gnome-shell/extensions/`
    - Global extension directory path: `/usr/share/gnome-shell/extensions/`
2. Navigate to the extension's folder:
    - For a current user install: `cd ~/.local/share/gnome-shell/extensions/pipewire-airplay-toggle@craw0967.github.com`
    - For a global install: `cd /usr/share/gnome-shell/extensions/pipewire-airplay-toggle@craw0967.github.com`
3. Compile the schema:
```bash
glib-compile-schemas schemas/
```
4. Enable the extension:
```bash
gnome-extensions enable pipewire-airplay-toggle@craw0967.github.com
```

**Important:** If you don't package the extension, you will not have translations if any are available (currently only US English is available).

**Note:** You may need to log out and back in after installing the extension for it to be fully available. Ensure your Gnome version is supported by checking the `shell-version` list in the `metadata.json` file.