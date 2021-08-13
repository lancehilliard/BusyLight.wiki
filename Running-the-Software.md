Follow these steps to run the software on one or more machines/devices.

# Prerequisite
BusyLight supports Windows 10 1903 (released May 2019) or greater. Make sure your machine is compatible before proceeding.
  * [Determine your Windows 10 build number.](https://support.microsoft.com/en-us/windows/which-version-of-windows-operating-system-am-i-running-628bec99-476a-2c13-5296-9dd081cdd808#:~:text=Find%20operating%20system%20info%20in%20Windows%2010&text=Select%20the%20Start%20button%20%3E%20Settings%20%3E%20System%20%3E%20About%20.&text=Under%20Device%20specifications%20%3E%20System%20type,Windows%20your%20device%20is%20running.)
  * [Verify it is 1903 or greater.](https://en.wikipedia.org/wiki/Windows_10_version_history)

# Install

[Download the installer](https://github.com/lancehilliard/BusyLight/releases) and install BusyLight on the machine attached to your BlinkStick.

# Configure

Set [the necessary configuration](https://github.com/lancehilliard/BusyLight/wiki/Configuration) before running the software.

# Run
Open the software using the BusyLight shortcut in your Start Menu. Then, look in your system tray (at the bottom of your screen, near the clock - sometimes called the Notification Area), where you should see a square icon - this icon and your BlinkStick will light up together when tracked activity is detected. You may right-click on BusyLight's system tray icon to Open or Quit the software, or to visit this repository's homepage.

Install the software on any additional machines where you are working and where no BlinkStick is attached - activity on those machines will illuminate your BlinkStick. These additional machines will also require [the necessary configuration](https://github.com/lancehilliard/BusyLight/wiki/Configuration).

If you have one or more additional Windows machines on which you are both 1) working and 2) unable to install/run BusyLight, see [Alternate Client](https://github.com/lancehilliard/BusyLight/wiki/Alternate-Client).

# Test
Illumination is synchronized between the system tray icon and your BlinkStick.
1. open BusyLight[1]
1. observe BusyLight's darkened system tray icon (at the bottom of your screen, near the clock - sometimes called the Notification Area)
1. open [the Voice Recorder app](https://en.wikipedia.org/wiki/Windows_Voice_Recorder)
1. observe no change in BusyLight's system tray icon
1. start recording
1. observe that both BusyLight's system tray icon and your BlinkStick immediately illuminate
1. stop recording
1. observe that illumination ceases within ~10 seconds

[1] if you get an AMQP connection error, check your [Configuration](https://github.com/lancehilliard/BusyLight/wiki/Configuration)