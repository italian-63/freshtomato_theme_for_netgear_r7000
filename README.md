# Top Bar Dock Pro (v10.47) - FreshTomato Theme & UI Mod

A modern dark UI overhaul and functional enhancement mod for **FreshTomato** firmware, designed and tested on the **Netgear Nighthawk R7000**.

Unlike standard CSS-only themes, **Top Bar Dock Pro** combines a custom dark/cyan/amber stylesheet (`custom.css`) with a non-invasive JavaScript DOM patch (`tomato.js`) to modernize navigation, add circular LED hardware gauges, and introduce quality-of-life tools.

## Key Features & Preview

### 🎨 Modern Layout & Top Dock Navigation
- **Sticky Top Dock Header:** Replaces the classic left-hand sidebar with a modern, sticky top navigation bar featuring quick-access system buttons (*About*, *Reboot*, *Halt*, *Logout*).
- **Dark Cyber Palette:** Deep slate background (`#16191e`) paired with Cyan (`#06b6d4`) and Amber (`#f59e0b`) accents for high contrast and reduced eye strain.
- **24-Segment Circular LED Gauges:** Replaces standard progress bars with custom SVG circular LED rings for **CPU Usage**, **CPU Temperature**, **Memory (RAM)**, and **NVRAM Storage**, dynamically changing color based on load thresholds.
- **Digital LED Clock & Uptime:** Styled monospace readouts for System Time and Uptime on the Status Overview page.

<p align="center">
  <img width="850" alt="Status Overview & Circular LED Gauges" src="https://github.com/user-attachments/assets/f835be0a-ea61-4863-ae05-c02bffee8c4b" />
</p>

### 📊 Network & Wireless Enhancements
- **Public WAN IP Detection:** Automatically fetches and displays your external WAN IP directly inside the WAN status card alongside a custom WAN badge.

<p align="center">
  <img width="850" alt="Ethernet Ports & WAN Status" src="https://github.com/user-attachments/assets/63fd11ba-8e9f-4fe7-bc6c-6a3c0fb3aa6d" />
</p>

- **Band-Specific Wireless Cards:** Automatically detects 2.4 GHz and 5 GHz wireless sections, applying custom SVG icons and a dedicated **5G** badge.

<p align="center">
  <img width="850" alt="Wireless 2.4GHz Status" src="https://github.com/user-attachments/assets/9eaee194-82b1-4dbe-81b3-49f0afd9090d" />
  <br><br>
  <img width="850" alt="Wireless 5GHz Status" src="https://github.com/user-attachments/assets/8a6f2b77-1bb8-450d-8ee4-0a379fa8b656" />
</p>

### 🛠️ Extra Tools & Utilities
- **Color-Coded System Logs:** Highlights errors, warnings, notices, and info messages in distinct colors for faster troubleshooting.
- **One-Click Clear Log:** Adds a **Clear Log** button directly to the *Status -> Logs* page to flush `/var/log/messages` without using SSH.

<p align="center">
  <img width="850" alt="System Logs & Clear Log Button" src="https://github.com/user-attachments/assets/28b0d755-2b36-4943-920d-3be935c62442" />
</p>

- **Tools Menu Shortcuts:** Adds a quick **Speedtest** shortcut directly into the *Tools* submenu.

<p align="center">
  <img width="850" alt="Tools Submenu Speedtest Shortcut" src="https://github.com/user-attachments/assets/0387026a-798b-4e14-a29a-e7102a14cf29" />
</p>

## Compatibility

- **Tested Hardware:** Netgear Nighthawk R7000
- **Firmware:** FreshTomato ARM
- *Note: Compatible with other FreshTomato routers, though spacing and radio detection (`eth1`/`eth2`) are optimized for the R7000.*

## Installation

### Method 1: Persistent Installation via FreshTomato Web UI (Recommended)
This method ensures the theme automatically reapplies after every router reboot.

1. Log in to your **FreshTomato** web interface.
2. Go to **Administration** -> **Admin Access**.
3. Under **Color Scheme**, select **Custom (ext/custom.css)** and click **Save** at the bottom.
4. Go to **Administration** -> **Scripts** -> **Init**.
5. Copy and paste the entire installation script from [`install.sh`](install.sh) (the script that creates `/var/wwwext/custom.css`, patches `/var/wwwext/tomato.js`, and mounts it).
6. Click **Save**, then **Reboot** your router (or run the script once via SSH/System Command to apply immediately).
7. Hard-refresh your browser (`Ctrl + F5` or `Cmd + Shift + R`).

### Method 2: Quick Test via SSH
1. Connect to your router via SSH.
2. Paste and run the installation script directly in the terminal.
3. Make sure **Custom (ext/custom.css)** is selected under **Administration** -> **Admin Access**.
4. Refresh your browser (`Ctrl + F5`).

## Credits & Author

- **Created by:** [Italian63](https://github.com)
- **Target Firmware:** [FreshTomato](https://freshtomato.org)

## License

This project is licensed under the GNU General Public License v2.0 - see the [LICENSE](LICENSE) file for details.
