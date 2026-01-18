# gnome-shell-extension-dash-to-panel

Dash to Panel is an icon taskbar for Gnome Shell. This extension moves the dash into the gnome main panel so that the application launchers and system tray are combined into a single panel, similar to that found in KDE Plasma and Windows 7+. A separate dock is no longer needed for easy access to running and favorited applications.

## Installation

RPM packages are built in [OBS](https://build.opensuse.org/) and available for
installation:

* AlmaLinux OS 10 and other EL 10 derivatives:
  ```shell
  $ sudo dnf config-manager --add-repo https://download.opensuse.org/repositories/home:/R3XDW:/desktop:/EL:/10/AlmaLinux_10/home:R3XDW:desktop:EL:10.repo

  $ sudo rpm --import https://download.opensuse.org/repositories/home:/R3XDW:/desktop:/EL:/10/AlmaLinux_10/repodata/repomd.xml.key

  $ sudo dnf install gnome-shell-extension-dash-to-panel
  ```

* openSUSE Leap 16.0:
  ```shell
  $ sudo zypper addrepo https://download.opensuse.org/repositories/home:/R3XDW:/desktop:/Leap:/16.0/openSUSE_Leap_16.0/home:R3XDW:desktop:Leap:16.0.repo

  $ sudo zypper install gnome-shell-extension-dash-to-panel
  ```

## Licensing

* The `dash-to-panel` upstream project is licensed under
  [GPLv2 or later](https://github.com/home-sweet-gnome/dash-to-panel/blob/master/COPYING).
* The RPM packaging files (.spec, etc.) are derived from the corresponding
  Fedora Linux [package](https://src.fedoraproject.org/rpms/gnome-shell-extension-dash-to-panel)
  and are licensed under the [MIT](https://docs.fedoraproject.org/en-US/legal/fedora-linux-license/)
  license as part of the Fedora Linux compilation.
