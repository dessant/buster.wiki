## Windows

Run the downloaded installer by double-clicking on it and follow
the instructions from the browser window that appears
to complete the installation.

## Linux

The downloaded installer must be made executable before running it.
Open the terminal and navigate to the directory where the installer is located,
then set the executable bit for the file.

```shell
chmod +x buster-client-setup-*
```

Run the installer by double-clicking on it, or execute it from the terminal.

```shell
./buster-client-setup-*
```

Follow the instructions from the browser window that appears
to complete the installation.

The client app is not compatible with browsers that were installed
using Snap or Flatpak, and the installation will fail.

Tor Browser is not supported, and the installation page
cannot be opened in the browser.

Mouse movements are not supported on Wayland, though the extension does switch
to keyboard navigation if the solver button is activated with the keyboard.

## macOS

The downloaded installer must be made executable before running it.
Open the Terminal app and navigate to the directory where the installer
is located, then set the executable bit for the file.

```shell
chmod +x buster-client-setup-*
```

Gatekeeper may prevent the installer from running,
because it has not been notarized. Remove the quarantine attribute
from the installer to bypass the Gatekeeper check.

```shell
sudo xattr -d com.apple.quarantine buster-client-setup-*
```

Run the installer by double-clicking on it in Finder,
or execute it from Terminal.

```shell
./buster-client-setup-*
```

Follow the instructions from the browser window that appears
to complete the installation.

Go to System Preferences > Security & Privacy > Privacy > Accessibility,
and allow the browser to control your computer in order to enable
the client app to control your mouse and keyboard.
