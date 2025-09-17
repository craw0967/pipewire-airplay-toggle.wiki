# To Install
## Recommended Method:

[Install via the official Gnome Extensions website](https://extensions.gnome.org/extension/7652/pipewire-airplay-toggle/)

## Manual Installation:

From the gnome-extensions tool man pages, these methods are mainly intended for testing, not as a replacement for the extension website. As extensions have privileged access to the user's session, it is advised to never load extensions from untrusted sources without carefully reviewing their content.

If you would like to install extensions from the Gnome Extension website without installing via a web browser, I do have a script that automates the process [here](https://github.com/craw0967/gnome-extension-install-script). Please carefully review the script and instructions before using it, as it is provided entirely without support, guarantees, or warranty.

### Option 1: Using the `package_extension.sh` Script and Gnome-Extensions Tool

1. Clone the repository and navigate to its root directory in the terminal.
2. Make the `package_extension.sh` script executable and run it:
```bash
chmod +x package_extension.sh
./package_extension.sh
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