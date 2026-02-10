## Installation and Dependencies

Before using this extension, make sure you have installed it and the required dependencies. You can find installation instructions and a list of dependencies in the [Installation Guide](https://github.com/craw0967/pipewire-airplay-toggle/wiki/Installation-Guide)

## Setup and Settings

To set up and configure the extension, open the extension preferences, either via the GNOME Extensions app or the terminal
```sh
gnome-extensions prefs pipewire-airplay-toggle@craw0967.github.com
```
Once open, review and configure the settings.

### Appearance
#### Indicator Icon
This setting allows you to customize the look of the extension by choosing one of five different icons to display on the Quick Settings button, and if enabled, the Panel indicator.

#### Show Indicator
Toggling this setting on will show an indicator icon in the GNOME Panel (top bar) when the RAOP Module has been enabled and AirPlay speakers are visible. Toggling it off will make it so that the icon is always hidden.  You can still check the toggle button in the Quick Settings menu to visibly confirm if the extension is on or off.

### PulseAudio Settings (Only Visible if Using PulseAudio)
#### Remove Duplicate Speakers
This feature is only necessary when using PulseAudio, and so it's hidden from PipeWire users. When using PulseAudio, users may see duplicate outputs for their AirPlay speakers. This is because of the way PulseAudio handles updates from Avahi during the auto-discovery process. Avahi may present each speaker multiple times, usually once for IPv4 networking and once for IPv6, and PulseAudio displays them all.

Enabling this feature requests the extension to automatically remove duplicate outputs after being turned on. Please note, the only logic is to remove the duplicates, it does not try to maintain a consistent set of outputs. This may mean that sometimes you will see the IPv4 connection for a speaker while at other times you may see the IPv6 connection.

Some alternatives can be to use PipeWire, disable IPv6 networking, or to disable IPv6 in Avahi.

### Developer
#### Enable Debug Statements
This setting allows users to enable and disable logging the majority of error, warning, and info messages coming from the extension to system logs. Off by default, a working installation should not be presenting errors. Useful to diagnose bugs and possibly issues with extension dependencies.

## Using the Extension
Using this extension is as easy as opening the GNOME Quick Settings menu in the upper right corner of your screen and clicking the 'AirPlay Speakers' button. If the button is not visible, confirm the extension is installed and enabled by opening the GNOME Extensions app.

Alternatively, you can enable the installed extension via the terminal with the following command:
```sh
gnome-extensions enable pipewire-airplay-toggle@craw0967.github.com
```
Once the button has been clicked to 'on', your AirPlay speakers should appear in the audio output menu in your Quick Settings. Select the speaker you would like to stream audio to just like any other audio output. Clicking the button to 'off' will disable the 'module-raop-discover' module, removing the speakers from your list of audio outputs.

<div align="center">
  
Toggled On | Toggled Off
:-------------------------:|:-------------------------:
<img src="https://github.com/craw0967/pipewire-airplay-toggle/blob/main/screenshot-enabled.png" align="top" title="'AirPlay® Speakers' Quick Settings Toggle - Enabled" alt="'AirPlay® Speakers' Quick Settings Toggle - Enabled"/>  |  <img src="https://github.com/craw0967/pipewire-airplay-toggle/blob/main/screenshot-disabled.png" align="top" title="'AirPlay® Speakers' Quick Settings Toggle - Disabled" alt="'AirPlay® Speakers' Quick Settings Toggle - Disabled"/>

</div>

## Troubleshooting
- The extension shows on, but no speakers are visible.
  - Confirm you're connected to the same network as your speakers.
  - Ensure all dependencies are installed. Common reasons include Avahi and/or the RTP modules not being installed.
- The extension is enabled, but it is not able to enable/disable Airplay speakers and the speakers always show available.
  - Check the `/usr/share/pipewire/pipewire.conf.d/` and `~/.config/pipewire/pipewire.conf.d/` to confirm that a configuration is not enabled that turns on the RAOP module (AirPlay) upon login.
    - **Note:** Fedora versions 42 and up come with the [pipewire-config-raop](https://packages.fedoraproject.org/pkgs/pipewire/pipewire-config-raop/) package installed, but disabled, by default.
    - If you manually install the 'pipewire-config-raop' package, a config file will be added to the `/usr/share/pipewire/pipewire.conf.d/` directory. Example: `/usr/share/pipewire/pipewire.conf.d/50-raop.conf`
  - If such a configuration exists, it will automatically enable Airplay any time a user logs in and that configuration will override any changes this extension attempts to make.
  - To disable the installed configuration, remove the config file, or move the config file to the `pipewire.confi.avail` directory - `sudo mv /usr/share/pipewire/pipewire.conf.d/50-raop.conf /usr/share/pipewire/pipewire.conf.avail/50-raop.conf` or `sudo mv ~/.config/pipewire/pipewire.conf.d/50-raop.conf ~/.config/pipewire/pipewire.conf.avail/50-raop.conf`