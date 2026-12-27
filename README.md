# Lenovo Yoga 7, 2-in-1 16AKP10 with Manjaro

This guide is assuming Manjaro, and the below specific model of the Lenovo Yoga 7.
Things might (or might not) work on other combinations.

<p align="center">
  <img src="https://github.com/odinb/Lenovo_Yoga_7_2-in-1_16AKP10/blob/main/Lenovo_Yoga7_2-in-1_16AKP10_tent.avif" width="1200">
</p>

## Table of Contents
- [Laptop: Lenovo Yoga 7 2-in-1 16AKP10 (83JU / LNVNB161216)](#laptop-lenovo-yoga-7-2-in-1-16akp10-83ju--lnvnb161216)
  - [Specifications](#specifications)

- [BIOS settings](#bios-settings)
- [Filesystem at setup](#filesystem-at-setup)
- [User setup](#user-setup)
- [Update System](#update-system)<br />
- [Timeshift Setup](#timeshift-setup)
- [Add firmware-updates](#add-firmware-updates)
- [Check BIOS](#check-bios)
- [Check Secure Boot](#check-secure-boot)
- [Keyboard Backlight](#keyboard-backlight)
- [Keyboard CoPilot button Re-Mapping](#keyboard-copilot-button-re-mapping)
- [Verify suspend/sleep](#verify-suspendsleep)

- [Power Management](#power-management)
  - [Mask power-profiles-daemon](#mask-power-profiles-daemon)
  - [Configure auto-cpufreq](#configure-auto-cpufreq)
  - [Configure TLP (battery threshold only)](#configure-tlp-battery-threshold-only)
  - [Battery threshold script](#battery-threshold-script)
  - [Verify Settings](#verify-settings)
  - [Additional Battery & Power-info](#additional-battery--power-info)

- [WiFi](#wifi)
  - [Summary of WiFi 7 status](#summary-of-wifi-7-status)
  - [Roaming WiFi and Powersave](#roaming-wifi-and-powersave)

- [Bluetooth Audio](#bluetooth-audio)
- [Video/webcam](#videowebcam)
- [Microphone](#microphone)
- [TouchScreen & Auto-rotate](#TouchScreen--Auto-rotate)
- [Audio Setup](#audio-setup)
- [PipeWire EQ Filter Chain](#pipewire-eq-filter-chain)
- [Fingerprint Sensor](#fingerprint-sensor)
- [Setup SMB automount](#setup-smb-automount)
- [Create a Dolphin “Places” bookmark](#create-a-dolphin-places-bookmark)

- [macOS theming on KDE Plasma](#macos-theming-on-kde-plasma)
  - [Kvantum engine (required for proper widget styling)](#kvantum-engine-required-for-proper-widget-styling)
  - [Clone MacSequoia (or swap for WhiteSur/MacVentura)](#clone-macsequoia-or-swap-for-whitesurmacventura)
  - [WhiteSur icon pack (works with all three themes)](#whitesur-icon-pack-works-with-all-three-themes)
  - [WhiteSur cursor](#whitesur-cursor)
  - [Apply in KDE Settings](#apply-in-kde-settings)

- [How to update BIOS on Lenovo Yoga Pro 7 when running Linux](#how-to-update-bios-on-lenovo-yoga-pro-7-when-running-linux)
  - [Booting with LiveCD/LiveUSB](#booting-with-livecdliveusb)
  - [Flash from within Linux (not tried yet)](#flash-from-within-linux-not-tried-yet)


This is my working "lazy-moose" for this combo. Things might change, and this guide might or might not be updated.

<p align="center">
  <img src="https://github.com/odinb/Lenovo_Yoga_7_2-in-1_16AKP10/blob/main/Lenovo_Yoga7_2-in-1_16AKP10_squid.avif" width="700">
</p>

| Item | Status | Notes |
|-----|-----|-----|
| Touchpad | ✅ Working | No changes needed |
| TouchScreen | ✅ Working | No changes needed |
| Auto Screen Rotation | ✅ Working | Needs: iio-sensor-proxy + kscreen |
| Keyboard and Backlight | ✅ Working | No changes needed |
| Screen Brightness Buttons | ✅ Working | No changes needed |
| WebCam | ✅ Working | No changes needed |
| Bluetooth | ✅ Working | Needs: bluez + bluez-utils |
| Microphone | ✅ Working | No changes needed |
| Mute Buttons for  and Microphone | ✅ Working | No changes needed |
| Volume Buttons for  | ✅ Working  | Needs Kernel 6.18.26 (or newer) or quirk table fix, [Bug 221210](https://bugzilla.kernel.org/show_bug.cgi?id=221210) or workaround below |
|  Speakers | ✅ Working  | Needs Kernel 6.18.26 (or newer) or quirk table fix, [Bug 221210](https://bugzilla.kernel.org/show_bug.cgi?id=221210) or workaround below |
|  EQ | ⚠️ Partial  | Needs PipeWire [EQ Filter Chain](#-setup--eq) fix |
| FingerPrint Reader | ⚠️ Partial | Works using AUR |


# Laptop: Lenovo Yoga 7 2-in-1 16AKP10 (83JU / LNVNB161216)
## Specifications
| Key Specs | |
|------|-------|
| Brand/Product | Lenovo Yoga 7 2-in-1 - 16" 2K LCD Touchscreen Laptop - AMD Ryzen AI 5 340 - 16GB Memory - 512GB SSD |
| Model Number | 83JU0001US |
| UPC / BSIN / SKU | 198155424168 / JJGSHC52HW / 6615774|
| Screen | IPS, 16 inches, 1920 x 1200 (WUXGA) 60Hz |
| Brightness | 300 nits |
| Touch Screen | Yes |
| Processor / GPU | AMD Ryzen AI 340 / AMD Radeon 840M |
| CPU Base Clock | 2 GHz |
| Storage | SSD, 512 GB, PCIe 4.0 |
| System Memory (RAM) | 16 GB LPDDR5X, 7500 MHz |
| Number Of Memory Slots | 0 |
| Display Connectors | 1x HDMI 2.1, USB-C |
| Battery | Up to 15 hours, Lithium-polymer |
| 2-in-1 Design | Yes |
| Backlit Keyboard | Yes |
| Customizable Keyboard Lighting | No |
| Touchpad Type | CIRQ1080 Multi-touch, Precision |
|  Technology | High Definition (HD) , Realtek ALC3306 codec |
| Speaker Type | 4 stereo speakers, 2W x2 (woofers), 2W x2 (tweeters), optimized with Dolby Atmos, Smart Amplifier (AMP) |
| Security Features | Privacy camera, Fingerprint reader |
| Windows AI | Copilot+ PC |
| Customizable Case Lighting | No |
| GPS Enabled | No |
| Optical Drive Type | None |
| Numeric Keypad | Yes |
| Cable Lock Slot | None |
| Casing Material | Aluminum |
| Color | Seashell |
| Year of Release | 2025 |
| ENERGY STAR Certified | Yes |
| EPEAT Qualified / Level | Yes / Gold |
| Warranty - Parts / Labor | 1 year / 1 year |

| Processor | |
|------|-------|
| Processor | AMD Ryzen AI 5 340 |
| Year of Release | 2025 |
| CPU Base Clock Frequency | 2 gigahertz |
| CPU Boost Clock Frequency | 4.8 gigahertz |
| Number of CPU Cores / Threads | 6-core / 12-Threads|
| CPU Cache Memory Level | L2 (6 MB), L3 (16 MB) |
| Neural Processing Unit (NPU) | Yes |
| Maximum NPU Performance | 50 trillions operations per second |

| Graphics | |
|------|-------|
| Graphics Type | Integrated |
| Graphics GPU | AMD Radeon 840M |

| Display | |
|------|-------|
| Screen | IPS, 16 inches, 1920 x 1200 (WUXGA) 60Hz |
| Brightness | 300 nits |
| Touch Screen | Yes |
| Color Gamut (NTSC) | 45 percent |

| Camera | |
|------|-------|
| Front-Facing Camera | Bison Electronics|
| Front Facing Camera Video Resolution | 1920x1080p @ 30fps |
| Integrated IR camera | 640x360 @ 30fps, 8-bit
| Built-In Microphone | Yes |

| Connectivity | |
|------|-------|
| Display Connector(s) | 1 x HDMI 2.1 up to 4K/60Hz, Display connection via USB port |
| Number of HDMI Outputs (Total) | 1 |
| DisplayPort Over USB-C | DisplayPort 1.4 |
| USB Ports | 1 x USB-A 3.2, 2 x USB-C 3.2 |
| Number of USB-C Charging Ports | 2 |
| Headphone Jack | Yes |
| Microphone Input | Yes |
| Wireless Connectivity | Wi-Fi (RTL8922AE), Bluetooth (RTL8922AU) |
| Wireless Standard | Wi-Fi 7, BE 5.3 |
| Number Of Ethernet Ports | 0 |
| Number of M.2 Expansion Slots | 1 |

| Power | |
|------|-------|
| Power Supply Input | USB-C |
| Power Supply Maximum Wattage | 65 watts |
| Battery Life (up to) | 15 hours |
| Battery Cells | 4-cell |
| Battery Capacity | 4525 milliampere hours |
| Battery Chemistry | Lithium-polymer |

| Dimensions | |
|------|-------|
| Product Height | 0.67 inches |
| Product Width | 10.12 inches |
| Product Depth | 14.21 inches |
| Product Weight | 3.96 pounds |

BIOS version:<br />
- Original (at purchase): QXCN19WW
- Upgraded to: QXCN22WW

S/N:<br />
`sudo dmidecode -t 1 | grep "Serial Number"`

or if no dmidecode:<br />
`sudo cat /sys/devices/virtual/dmi/id/product_serial`

<p align="center">
  <img src="https://github.com/odinb/Lenovo_Yoga_7_2-in-1_16AKP10/blob/main/Lenovo_Yoga7_2-in-1_16AKP10_OverViewPic.avif" width="600">
</p>

| # | Left Side | # | Right Side |
|-----|-----|-----|-----|
| 1. | HDMI® 2.1, up to 4K/60Hz | 4. | USB-A (USB 5Gbps), Always On |
| 2. | USB-C® (USB 10Gbps), with USB PD 45-65W & DP 2.1 UHBR10 | 5. | USB-C® (USB 10Gbps), with USB PD 45-65W & DP 1.4a |
| 3. | Headphone / microphone combo jack (3.5mm) | 6. | microSD card reader |
|    |  | 7. | Power button |

## BIOS settings:
Under "Security" in BIOS (F2 at power-on):
- Enhanced Windows Biometry Security: Disabled
- Pluton Security Processor: Enabled (Needed for sleep to work)
- Absolute Persistence Module Activation: Disabled
- Secure Boot: Disabled

## Filesystem at setup
When installing Manjaro OS (or other), keep the default btrfs for better snapshotting with Timeshift.

## User setup:
Change to no password needed for sudo for user "JohnDoe":<br />
`visudo -f /etc/sudoers`

Enable:<br />
Uncomment to allow members of group wheel to execute any command:<br />
`%wheel ALL=(ALL:ALL) ALL`

Same thing without a password:<br />
`%wheel ALL=(ALL:ALL) NOPASSWD: ALL`

Then:<br />
`visudo -f /etc/sudoers.d/10-installer`

Enable:<br />
`/etc/sudoers.d/10-installer`

Add user to group wheel:<br />
`usermod -aG wheel JohnDoe`

Verify:<br />
`id JohnDoe`

## Update System:

Add faster mirrors:<br />
`sudo pacman-mirrors --fasttrack`

Update full system:<br />
`sudo pacman -Syu`

To install package with pacman:<br />
`sudo pacman -S 'package-name'`

To remove package with pacman:<br />
`sudo pacman -Rns 'package-name'`

## Timeshift Setup:
- Daily: keep 5
- Weekly: keep 2

Before updates:<br />
`sudo pacman -S timeshift-autosnap`

Confirm:<br />
`[Yoga7-Manjaro ~]# cat /usr/share/libalpm/hooks/00-timeshift-autosnap.hook`

Edit:<br />
`sudo vi /etc/timeshift/timeshift.json`

Add/change:<br />
- "schedule_boot": "true" → Takes a snapshot at each boot (great safety net).
- "boot_grub_menu": "true" → GRUB shows available snapshots.
- "count_boot": "5" → Keeps last 5 boot snapshots, automatically cleans older ones.
- "count_hourly": "0" → Hourly snapshots are unnecessary if using boot + daily snapshots.

Then:<br />
`sudo update-grub`<br />
`sudo reboot`

## Add firmware-updates:
`sudo pacman -S yay fwupd`<br />
`sudo fwupdmgr refresh`<br />
or<br />
`sudo fwupdmgr refresh --force`<br />
`sudo fwupdmgr get-updates` # Lenovo can see aggregate/anonymous statistics via LVFS, not per‑machine log.<br />
`sudo fwupdmgr update` # to apply any updates.<br />
`sudo reboot`

## Check BIOS:
`sudo dmidecode -s bios-version`<br />
`QXCN22WW`

### Get serial:
`sudo dmidecode -s system-serial-number`<br />

Verify with webpage if manual update needed, or wait for Lenovo to release (wishful thinking?):<br />
[Lenovo Yoga 7 2-in-1 16AKP10 - Type 83JU](https://pcsupport.lenovo.com/us/en/products/laptops-and-netbooks/yoga-series/yoga-7-2-in-1-16akp10/83ju)

## Check Secure Boot:
To check Secure Boot, and security certificates, you need the "mokutil" application, so install it:<br />
`sudo pacman -S mokutil`

To see if Secure Boot is enabled/disable, run:<br />
`sudo mokutil --sb-state`

Personally recommend leaving this "SecureBoot disabled", but it is your machine! Even though it runs a standard kernel from the repos, there is still an involved process to follow, and the rtw89 driver modules are the tricky part — even on the standard Manjaro kernel. Those modules need to be signed with your MOK key, and every kernel update would require re-signing them unless automated with a DKMS hook.
A much more meaningful security improvement for a laptop than Secure Boot would be LUKS disk encryption, and if it's not enabled it would be the higher priority in my opinion.

These are the certs that should exist:
<p align="center">
  <img src="https://github.com/odinb/Lenovo_Yoga_7_2-in-1_16AKP10/blob/main/Cert_secure_boot.png" width="900">
</p>

To see your KEK certificates, run:
`sudo mokutil --kek`

Here you should have 2 certs:
Microsoft Corporation KEK CA 2011:<br />
        Validity:<br />
            Not Before: Jun 24 20:41:29 2011 GMT<br />
            Not After : Jun 24 20:51:29 2026 GMT

Microsoft Corporation KEK 2K CA 2023:<br />
        Validity:<br />
            Not Before: Mar  2 20:21:35 2023 GMT<br />
            Not After : Mar  2 20:31:35 2038 GMT

To see your DB certificates, run:
`sudo mokutil --db`

Here you should have 3 or more certs (seeing 5 on my machine):
Microsoft Windows Production PCA 2011:<br />
        Validity:<br />
            Not Before: Oct 19 18:41:42 2011 GMT<br />
            Not After : Oct 19 18:51:42 2026 GMT

Microsoft Corporation UEFI CA 2011:<br />
        Validity:<br />
            Not Before: Jun 27 21:22:45 2011 GMT<br />
            Not After : Jun 27 21:32:45 2026 GMT

Windows UEFI CA 2023:<br />
        Validity:<br />
            Not Before: Jun 13 18:58:29 2023 GMT<br />
            Not After : Jun 13 19:08:29 2035 GMT

Microsoft UEFI CA 2023:<br />
        Validity:<br />
            Not Before: Jun 13 19:21:47 2023 GMT<br />
            Not After : Jun 13 19:31:47 2038 GMT

If for some reason you do not have the newer certs, expiring after 2026, and secure boot is enabled, you need a UEFI/BIOS firmware update to fix this. If certs are expired, you should still be able to boot existing installed OS, but will not be able to re-install an OS with secure boot enabled.

## Keyboard Backlight:
The keyboard backlight is handled by the ideapad_acpi kernel driver and exposed via /sys/class/leds/platform::kbd_backlight. KDE detects it automatically — no additional packages required.

Verify detection:<br />
`ls /sys/class/leds/ | grep kbd`<br />

Should show: platform::kbd_backlight

Control in KDE:<br />
System Settings → Power Management → Keyboard Backlight<br />
The Fn+Space shortcut also cycles brightness levels directly.

## Keyboard CoPilot button Re-Mapping
Re-map the CoPilot key to open or close the "Overview" effect in the KDE Plasma desktop environment. When configured, and you press the CoPilot button, it tells the KDE window manager (KWin) to instantly toggle the fullscreen grid overlay that shows all your currently open windows and virtual desktops—exactly like pressing the Meta (Windows) + W keyboard shortcut by default.

Install "keyd":<br />
`sudo pacman -S keyd`

Configure the Remap:<br />
```
sudo tee /etc/keyd/default.conf << 'EOF'
[ids]
*

[main]
leftmeta+leftshift+f23 = f24
EOF
```

Enable and start service:<br />
`sudo systemctl enable --now keyd && sudo systemctl restart keyd`

Note: Your Copilot key will now cleanly register as "F24" to the Linux system.

Configure the key shortcut:
Open your "System Settings" app. In the left sidebar, click on "Keyboard", then "Shortcuts" (under the Workspace category).
Look at the very top right of the window and click the "Add New" button. Select "Command or Script" from the pop-up menu. A new entry called "Add Command"" will appear. Name it something descriptive like "Toggle Overview".
In the Command text box right above the name, paste your exact working gdbus string: `gdbus call --session --dest org.kde.kglobalaccel --object-path /component/kwin --method org.kde.kglobalaccel.Component.invokeShortcut 'Overview'`

<p align="center">
  <img src="https://github.com/odinb/Lenovo_Yoga_7_2-in-1_16AKP10/blob/main/Add-command_keyd.png" width="400">
</p>

Click "+Add" button below your command, when the new button says "Input" (if not, click it and it will), click the CoPilot button, and it will now change to "F24".
Click the "Apply" button in the bottom-right corner of the System Settings window.

<p align="center">
  <img src="https://github.com/odinb/Lenovo_Yoga_7_2-in-1_16AKP10/blob/main/Shortcut_keyd.png" width="800">
</p>

Your Copilot key on the Lenovo Yoga 7 will now instantly launch and close the window grid overview overlay!

## Verify suspend/sleep:
Logged into Manjaro, test sleep:<br />
`systemctl suspend`

Wake it and confirm:<br />
`journalctl -b 0 | grep -i "suspend\|resume" | grep "PM:"`

You should see both:<br />
- PM: suspend entry, and
- PM: suspend exit.

## Power Management:
Install packages:<br />
`sudo pacman -S tlp`<br />
`yay -S auto-cpufreq` # Do NOT run as sudo

### Mask power-profiles-daemon:<br />
Prevents conflicts with auto-cpufreq and TLP.<br />
`sudo systemctl stop power-profiles-daemon`<br />
`sudo systemctl mask power-profiles-daemon`

### Configure auto-cpufreq:
```
sudo tee /etc/auto-cpufreq.conf << 'EOF'
[charger]
governor = performance
energy_performance_preference = performance
turbo = auto

[battery]
governor = powersave
energy_performance_preference = power
turbo = auto
EOF
```

### Configure TLP (battery threshold only):<br />
`sudo vi /etc/tlp.conf`

Set these values, leave everything else commented out:<br />
`TLP_ENABLE=1`<br />
`TLP_DISABLE_DEFAULTS=1`<br />
`TLP_DEFAULT_MODE=AC`<br />
`TLP_PERSISTENT_DEFAULT=0`<br />

TLP_DISABLE_DEFAULTS=1 prevents TLP from fighting auto-cpufreq over CPU settings. TLP only manages the battery threshold on this setup.

Enable services:<br />
`sudo systemctl enable --now tlp`<br />
`sudo systemctl enable --now auto-cpufreq`

### Battery threshold script:
```
sudo tee /usr/local/bin/battery-threshold.sh << 'EOF'
#!/bin/bash
CONSERVATION=/sys/bus/platform/drivers/ideapad_acpi/VPC2004:00/conservation_mode
CAPACITY=$(cat /sys/class/power_supply/BAT0/capacity)

if [ "$CAPACITY" -ge 80 ]; then
echo 1 > "$CONSERVATION"
logger "battery-threshold: ${CAPACITY}% >= 80, conservation ON"
elif [ "$CAPACITY" -le 60 ]; then
echo 0 > "$CONSERVATION"
logger "battery-threshold: ${CAPACITY}% <= 60, conservation OFF"
fi
EOF
sudo chmod +x /usr/local/bin/battery-threshold.sh
```

Battery threshold systemd timer service:
```
sudo tee /etc/systemd/system/battery-threshold.service << 'EOF'
[Unit]
Description=Battery charge threshold control

[Service]
Type=oneshot
ExecStart=/usr/local/bin/battery-threshold.sh
EOF
```
Battery threshold systemd timer:
```
sudo tee /etc/systemd/system/battery-threshold.timer << 'EOF'
[Unit]
Description=Run battery threshold check every minute

[Timer]
OnBootSec=60
OnUnitActiveSec=60

[Install]
WantedBy=timers.target
EOF
sudo systemctl enable --now battery-threshold.timer
```

### Verify Settings:
`sudo tlp-stat -b | grep -i "threshold\|conservation\|charge"`<br />
`cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor`<br />
`sudo journalctl -u battery-threshold.service --since "5 minutes ago"`

This is the most impactful long-term battery health settings — keeping the battery between 60-80% max when plugged in significantly extends the lifespan of the battery over years of use.

Machine should now be at around 13 hours which beats most Linux laptops.

The biggest real-world battery gains on this machine will come from screen brightness — the 16" 2K display is the #1 power consumer. Dropping from 100% to 50% (or therearound) brightness saves 2-3W easily.

### Additional Battery & Power-info:
Battery Discharge/power info:<br />
`upower -i /org/freedesktop/UPower/devices/battery_BAT0`<br />
or minimised:<br />
`upower -i /org/freedesktop/UPower/devices/battery_BAT0 | grep "energy-rate\|state"`

Power info:<br />
`sudo powertop`

## WiFi:
Confirm current status:<br />
`iw dev wlp3s0 info`

See full adapter capabilities:<br />
`iw phy phy0 info | grep -A5 "Frequencies\|HE\|EHT\|VHT\|Band"`

Check driver version:<br />
`modinfo rtw89_8922ae | grep -i "version\|description"`

Check what the driver currently supports:<br />
`iw dev wlp3s0 link | grep -i "Link\|EHT\|MLO\|be\|width"`

Output (the multiple links shows connections on 2.4GHz/5GHz/6GHz bands showing at least partial MLO-functionality):<br />
```
        Link 0 BSSID aa:2a:6f:a2:9c:51
                freq: 2412.0
        Link 1 BSSID a6:2a:6f:a2:9c:50
                freq: 5745.0
        Link 2 BSSID a6:2a:6f:a2:9c:52
                freq: 6135.0

rx bitrate: 864.8 MBit/s 80MHz EHT-MCS 8 EHT-NSS 2 EHT-GI 0
tx bitrate: 960.7 MBit/s 80MHz EHT-MCS 9 EHT-NSS 2 EHT-GI 0
```

EHT = Extremely High Throughput = WiFi 7. Connected at nearly 1 Gbps on WiFi 7 with 2 spatial streams.

### Summary of WiFi 7 status:
| Item | Status | Notes |
|-----|-----|-----|
| EHT (WiFi 7 modulation) | ✅&nbsp;Working |
| 2x2 MIMO | ✅&nbsp;Working |
| 4096-QAM | ✅&nbsp;Working |
| ~1 Gbps on 5 GHz | ✅&nbsp;Working |
| MLO (multi-band bonding) | ⚠️&nbsp;Partial | Needs kernel 6.18 and iw version 6.17 or newer, improvements still needed |
| 6 GHz band | ⚠️&nbsp;Partial | Needs kernel 6.18 and iw version 6.17 or newer, improvements still needed |


### Roaming WiFi and Powersave:
The WiFi will roam too frequently for my taste, causing WiFi to go down briefly regularly.
This will minimize this issue.

Disable power save for WiFi when on AC power, keep it on battery:
```
sudo tee /etc/NetworkManager/dispatcher.d/70-wifi-powersave << 'EOF'
#!/bin/bash
if [ "$2" = "power-change" ] || [ "$2" = "up" ]; then
    # Check AC power status via /sys
    if grep -rq "^1$" /sys/class/power_supply/ACAD/online 2>/dev/null; then
        iw dev wlp3s0 set power_save off
    else
        iw dev wlp3s0 set power_save on
    fi
fi
EOF
sudo chmod +x /etc/NetworkManager/dispatcher.d/70-wifi-powersave
```

Value 3 means enable power save (default), while 2 means disable. But NetworkManager can apply different settings per connection type:
```
sudo tee /etc/NetworkManager/conf.d/wifi-powersave.conf << 'EOF'
[connection]
wifi.powersave = 3
EOF
```

This way you get stable WiFi on AC and preserve battery on battery power.

This will apply the rtw89 driver options using modprobe.
```
sudo tee /etc/modprobe.d/rtw89.conf << 'EOF'
options rtw89_core disable_ps_mode=1
EOF
```

Then verify power save is off (assuming you're on AC):
`iw dev wlp3s0 get power_save`

You can monitor roaming using:
`journalctl -u NetworkManager -f | grep -iE "roam|disconnect|deauth"`

Leave that running and see if the disconnections stop.

##  Bluetooth Audio:
Bose QC45 / A2DP 🎧 ➡️ 🔊 <br />
`sudo pacman -S bluez bluez-utils` # Already included in Manjaro but needed bluez-utils for bluetoothctl

Enable the service:<br />
`sudo systemctl enable --now bluetooth`

Pair via KDE Bluetooth panel — A2DP stereo works out of the box once connected.

Verify A2DP (with compatible headset connected):<br />
`pactl list sinks short | grep bluez`<br />
Should show float32le 2ch 48000Hz — that is stereo A2DP.

## Video/webcam:<br />
Check if it's detected<br />
`v4l2-ctl --list-devices`

To test, use KDE's built-in camera app:<br />
`sudo pacman -S kamoso`<br />
`kamoso`

## Microphone:
Record 5 seconds of :<br />
`arecord -d 5 -f cd /tmp/test.wav`

Play it back:<br />
`aplay /tmp/test/wav`

## TouchScreen & Auto-rotate
To see what is currently detected, check if tablet mode switch is working:<br />
cat /sys/bus/platform/devices/*/tablet_mode 2>/dev/null

In the output, you should see "accel_3d".<br />
If you do, the fix: install iio-sensor-proxy, and for KDE also do kscreen.<br />
This is the daemon that reads the IIO accelerometer and tells GNOME/KDE/etc. to rotate the screen.<br />
```
sudo pacman -S iio-sensor-proxy kscreen
# if not on KDE this will do: sudo pacman -S iio-sensor-proxy
sudo systemctl enable --now iio-sensor-proxy
```
Then verify it sees the sensor:<br />
`monitor-sensor`

Tilt the laptop — you should see orientation values changing in the output (normal, bottom-up, left-up, right-up). Hit Ctrl+C when done.
Try tent-mode, it should now work.

Even if the sensor works, your desktop might have "Orientation Lock" turned on.

If you are on KDE Plasma: Go to System Settings > Display and Monitor > Display Configuration. You should see an "Orientation" drop-down. If iio-sensor-proxy is working, an "Automatic" option should appear here.

If you still have issues, try restarting plasma-kscreen:<br />
`systemctl --user restart plasma-kscreen.service`

## Audio Setup
Working after OS-install with kernel 6.18.26 or newer. Kernel 6.18.28 or newer recommended to also patch "Copy Fail (CVE-2026-31431)" and "dirty frag (CVE-2026-43284, CVE-2026-43500)"<br />
See separate page [ALC287](alc287.md) for how to fix properly the manual way if needed.<br />
[Bug 221210](https://bugzilla.kernel.org/show_bug.cgi?id=221210)

## PipeWire EQ Filter Chain
This adds a permanent equalizer in PipeWire for the speakers — no extra apps needed, works on every boot.

🔊 🔊 🔊

Following scripts also adds functionality to:
- ✅ Speakers → use/via speaker EQ
- ✅ 3.5mm plug → use/via headphone EQ
- ✅ USB DAC plug → DAC direct (no EQ)
- ✅ USB DAC unplug → back to use/via speaker EQ

1. Create the config:
```
# Create PipeWire config directory
mkdir -p ~/.config/pipewire/pipewire.conf.d

# Create EQ configuration
cat > ~/.config/pipewire/pipewire.conf.d/eq-laptop.conf << 'EOF'
context.modules = [
  { name = libpipewire-module-filter-chain
    args = {
      node.description = "Laptop Speaker EQ"
      media.name = "Laptop Speaker EQ"
      filter.graph = {
        nodes = [
          { type=builtin name=eq1  label=bq_peaking   control={ "Freq"=80.0   "Q"=0.7 "Gain"=2.0 } }
          { type=builtin name=eq2  label=bq_peaking   control={ "Freq"=120.0  "Q"=1.0 "Gain"=2.5 } }
          { type=builtin name=eq3  label=bq_peaking   control={ "Freq"=250.0  "Q"=1.0 "Gain"=1.0 } }
          { type=builtin name=eq4  label=bq_peaking   control={ "Freq"=400.0  "Q"=1.0 "Gain"=2.0 } }
          { type=builtin name=eq5  label=bq_peaking   control={ "Freq"=900.0  "Q"=2.0 "Gain"=-2.5 } }
          { type=builtin name=eq6  label=bq_peaking   control={ "Freq"=2000.0 "Q"=1.5 "Gain"=2.5 } }
          { type=builtin name=eq7  label=bq_peaking   control={ "Freq"=2800.0 "Q"=2.0 "Gain"=1.5 } }
          { type=builtin name=eq8  label=bq_peaking   control={ "Freq"=4000.0 "Q"=1.5 "Gain"=-2.0 } }
          { type=builtin name=eq9 label=bq_peaking   control={ "Freq"=6000.0 "Q"=1.2 "Gain"=-3.5 } }
          { type=builtin name=eq10 label=bq_highshelf control={ "Freq"=8000.0 "Gain"=-3.0 } }
        ]
        links = [
          { output="eq1:Out"  input="eq2:In" }
          { output="eq2:Out"  input="eq3:In" }
          { output="eq3:Out"  input="eq4:In" }
          { output="eq4:Out"  input="eq5:In" }
          { output="eq5:Out"  input="eq6:In" }
          { output="eq6:Out"  input="eq7:In" }
          { output="eq7:Out"  input="eq8:In" }
          { output="eq8:Out"  input="eq9:In" }
          { output="eq9:Out" input="eq10:In" }
        ]
      }
      capture.props = {
        node.name = "effect_input.eq_speaker"
        media.class = "Audio/Sink"
        audio.channels = 2
        audio.position = [ FL FR ]
      }
      playback.props = {
        node.name = "effect_output.eq_speaker"
        node.target = "alsa_output.pci-0000_04_00.6.HiFi__Speaker__sink"
        audio.channels = 2
        audio.position = [ FL FR ]
      }
    }
  }
  { name = libpipewire-module-filter-chain
    args = {
      node.description = "Headphones EQ"
      media.name = "Headphones EQ"
      filter.graph = {
        nodes = [
          { type=builtin name=eq1  label=bq_lowshelf  control={ "Freq"=105.0  "Gain"=4.0 } }
          { type=builtin name=eq2  label=bq_peaking   control={ "Freq"=380.0  "Q"=0.7 "Gain"=-3.0 } }
          { type=builtin name=eq3  label=bq_peaking   control={ "Freq"=1000.0 "Q"=1.5 "Gain"=-1.5 } }
          { type=builtin name=eq4  label=bq_peaking   control={ "Freq"=2500.0 "Q"=1.2 "Gain"=2.5 } }
          { type=builtin name=eq5  label=bq_peaking   control={ "Freq"=4500.0 "Q"=1.5 "Gain"=2.0 } }
          { type=builtin name=eq6  label=bq_peaking   control={ "Freq"=6000.0 "Q"=2.0 "Gain"=-1.5 } }
          { type=builtin name=eq7  label=bq_highshelf control={ "Freq"=9000.0 "Gain"=-2.0 } }
        ]
        links = [
          { output="eq1:Out" input="eq2:In" }
          { output="eq2:Out" input="eq3:In" }
          { output="eq3:Out" input="eq4:In" }
          { output="eq4:Out" input="eq5:In" }
          { output="eq5:Out" input="eq6:In" }
          { output="eq6:Out" input="eq7:In" }
        ]
      }
      capture.props = {
        node.name = "effect_input.eq_headphones"
        media.class = "Audio/Sink"
        audio.channels = 2
        audio.position = [ FL FR ]
      }
      playback.props = {
        node.name = "effect_output.eq_headphones"
        node.target = "alsa_output.pci-0000_04_00.6.HiFi__Headphones__sink"
        audio.channels = 2
        audio.position = [ FL FR ]
      }
    }
  }
]
EOF
```
EQ will run on speakers to compensate for the poor output.<br />
EQ on headphones on the 3.5mm will run a gentle harman curve (mild bass boost, slight upper-mid lift — works well on most headphones).

2. Now the WirePlumber default sink settings:
Fallback script for if the WirePlumber auto-switch Lua script fails:
```
# Create WirePlumber config directory
mkdir -p ~/.config/wireplumber/wireplumber.conf.d

# Create default sink configuration
cat > ~/.config/wireplumber/wireplumber.conf.d/default-sink.conf << 'EOF'
wireplumber.settings = {
  default.audio.sink = "effect_input.eq_speaker"
}
EOF
```
3. Now the WirePlumber auto-switch script:
```
# Create WirePlumber auto-switch configuration
cat > ~/.config/wireplumber/wireplumber.conf.d/auto-switch-eq.conf << 'EOF'
wireplumber.components = [
  {
    name = "custom/auto-switch-eq.lua"
    type = "script/lua"
    provides = "custom.auto-switch-eq"
  }
]

wireplumber.profiles = {
  main = {
    custom.auto-switch-eq = required
  }
}
EOF
```
4. Now the WirePlumber EQ-auto-switch script:
```
# Create WirePlumber EQ-auto-switch directory
mkdir -p ~/.local/share/wireplumber/scripts/custom/

# Create WirePlumber EQ-auto-switch configuration
cat > ~/.local/share/wireplumber/scripts/custom/auto-switch-eq.lua << 'EOF'
log = Log.open_topic("s-auto-switch-eq")

local headphone_sink = "alsa_output.pci-0000_04_00.6.HiFi__Headphones__sink"

local om_meta = ObjectManager {
  Interest { type = "metadata",
    Constraint { "metadata.name", "=", "default" }
  }
}

local om_hp = ObjectManager {
  Interest { type = "node",
    Constraint { "node.name", "=", headphone_sink }
  }
}

local om_dac = ObjectManager {
  Interest { type = "node",
    Constraint { "media.class", "=", "Audio/Sink" },
    Constraint { "device.bus", "=", "usb", type = "pw" }
  }
}

local function set_default_sink(name)
  local metadata = om_meta:lookup {
    Constraint { "metadata.name", "=", "default" }
  }
  if metadata then
    log:info("Switching default sink to: " .. name)
    metadata:set(0, "default.configured.audio.sink", "Spa:String:JSON",
      Json.Object { ["name"] = name }:to_string())
  else
    log:warning("Could not find default metadata object")
  end
end

local function get_fallback_sink()
  if om_hp:lookup() then
    return "effect_input.eq_headphones"
  else
    return "effect_input.eq_speaker"
  end
end

-- 3.5mm headphone events
om_hp:connect("object-added", function(_, node)
  if not om_dac:lookup() then
    log:info("Headphones plugged in - switching to headphone EQ")
    set_default_sink("effect_input.eq_headphones")
  end
end)

om_hp:connect("object-removed", function(_, node)
  if not om_dac:lookup() then
    log:info("Headphones unplugged - switching to speaker EQ")
    set_default_sink("effect_input.eq_speaker")
  end
end)

-- DAC events (any USB audio device)
om_dac:connect("object-added", function(_, node)
  local name = node.properties["node.name"]
  log:info("USB DAC plugged in: " .. name .. " - switching to DAC")
  set_default_sink(name)
end)

om_dac:connect("object-removed", function(_, node)
  log:info("USB DAC unplugged - switching to fallback")
  set_default_sink(get_fallback_sink())
end)

-- Handle devices already present at script load time
om_meta:connect("object-added", function(_, metadata)
  local dac = om_dac:lookup()
  if dac then
    local name = dac.properties["node.name"]
    log:info("USB DAC already present at startup: " .. name)
    set_default_sink(name)
  elseif om_hp:lookup() then
    log:info("Headphones already present at startup")
    set_default_sink("effect_input.eq_headphones")
  end
end)

om_meta:activate()
om_hp:activate()
om_dac:activate()
EOF
```
5. Now the Login autostart script — sets default sink:<br />
Priority order matches the Lua script: USB DAC → 3.5mm headphones → speakers.<br />
This only matters if you boot with a DAC already plugged in, since the Lua script handles hot-plug during the session.
```
# Set default sink
cat > ~/.local/bin/set-default-sink.sh << 'EOF'
#!/bin/bash
sleep 3

# Get EQ sink IDs
HP_SINK=$(wpctl status | grep "effect_input.eq_headphones" | awk '{print $1}' | tr -d '.')
SP_SINK=$(wpctl status | grep "effect_input.eq_speaker" | awk '{print $1}' | tr -d '.')

# Check what's plugged in (USB DAC takes priority)
DAC_SINK=$(pactl list sinks short | grep "usb" | grep -v "eq" | awk '{print $1}')

if [ -n "$DAC_SINK" ]; then
    # USB DAC present — get its full node name and set as default
    DAC_NAME=$(pactl list sinks short | grep "usb" | grep -v "eq" | awk '{print $2}')
    wpctl set-default "$DAC_SINK"
elif [ -n "$HP_SINK" ] && wpctl status | grep -q "HiFi__Headphones__sink"; then
    wpctl set-default "$HP_SINK"
else
    wpctl set-default "$SP_SINK"
fi
EOF
chmod +x ~/.local/bin/set-default-sink.sh
```
To activate, it will be needed to logout user, and then log back in.

6. Now the KDE autostart entry
```
# KDE autostart entry
cat > ~/.config/autostart/set-default-sink.desktop << 'EOF'
[Desktop Entry]
Type=Application
Name=Set Default Audio Sink (EQ)
Exec=/home/brodersen/.local/bin/set-default-sink.sh
Terminal=false
X-KDE-AutostartPhase=2
EOF
```
7. Restart audio stack:<br />
`systemctl --user restart pipewire pipewire-pulse wireplumber`

8. Verify:<br />
`pactl list sinks short` # Should show effect_input.eq as RUNNING when audio plays<br />
`wpctl status | grep -i "sink\|default"` # effect_input.eq should have * (default marker)

## Troubleshooting Audio
Volume control stops working:<br />
`wpctl set-volume @DEFAULT_AUDIO_SINK@ 0.5`<br />
`wpctl set-mute @DEFAULT_AUDIO_SINK@ 0`

EQ not applying (audio sounds flat):
Check EQ sink exists:<br />
`pactl list sinks short`<br />
Set it as default (use the ID shown for effect_input.eq):<br />
`wpctl set-default <ID>`<br />
Restart Brave/Firefox to reconnect to new default sink

Speaker level reset to 64%:<br />
`amixer -c 1 sset 'Speaker' 100%`<br />
`sudo alsactl store`


## Fingerprint Sensor
Installed using AUR

AUR warning: libfprint-egismoc-sdcp-git is community-maintained. Because anyone can upload content to the AUR, it requires a healthy level of caution.
- Inspect the PKGBUILD: Always open and read the PKGBUILD script before building an unfamiliar package, especially if it downloads binaries directly from external URLs or runs arbitrary scripts during installation.
- Check User Comments and Votes: The AUR website displays community votes and comment sections for every package. If a package is broken, malicious, or outdated, other users will usually report it in the comments.

The PKGBUILD is short and applies the required OpenSSL patch, but review it at the prompt. yay is assumed already installed on the system.

The two "login" screens are different programs, so the login works after resume (kscreenlocker) and not after reboot (SDDM).

| Screen | Program | PAM Service | Fingerprint |
|-----|-----|-----|-----|
| Boot login | SDDM 0.21 | /etc/pam.d/sddm → system-login → system-auth (pam_unix + faillock) |	no support at all |
| Lock after resume / after login | kscreenlocker 6.8.2 | /usr/lib/pam.d/kde-fingerprint (vendor file) | yes |<br />

1. Pre-flight (read-only)
Confirm the device and that no stock libfprint is installed:<br />
`lsusb | grep -i '1c7a:0583'`
`pacman -Q libfprint fprintd 2>&1`

Expected: the USB line is present, and both packages report “not found”. If stock libfprint is installed, remove it first (it conflicts with the fork):<br />
`sudo pacman -Rns libfprint`

2. Build and install the SDCP libfprint from AUR<br />
`yay -S libfprint-egismoc-sdcp-git`

At the prompts:
- Choose A (All) — clean the build directory first.
- Review the PKGBUILD (it should contain the egismoc : ['openssl'] patch in prepare() and -D drivers=egismoc).
- Confirm the build.

If it fails:
rebuild skipping the check phase:<br />
`yay -S --mflags "--nocheck" libfprint-egismoc-sdcp-git`

If your yay version wants the flag attached differently:<br />
`yay -S libfprint-egismoc-sdcp-git --mflags="--nocheck"`

Then check it landed correctly:<br />
`pacman -Q libfprint-egismoc-sdcp-git`<br />
`pacman -Qi libfprint-egismoc-sdcp-git | grep -E 'Provides|Conflicts'`<br />
`ls -l /usr/lib/libfprint-2.so.2.0.0`

The library should be roughly 1.3 MB (the non-SDCP build is ~760 KB).

3. Install fprintd from the official repo:<br />
`sudo pacman -S fprintd`

Its libfprint dependency is satisfied by the fork's Provides. Confirm:<br />
`pacman -Q fprintd`<br />
`systemctl status fprintd --no-pager`

fprintd is D-Bus-activated, so it may show as inactive until first use — that's normal.

4. Enroll and test persistence<br />
`fprintd-enroll -f right-index-finger`

Touch the sensor repeatedly when prompted — typically about 15 successful stages. Occasional enroll-finger-not-centered or enroll-remove-and-retry is normal; just reposition.

The critical persistence test:<br />
`fprintd-verify`<br />
`fprintd-list "$USER"`

The critical test — verify twice, checking the list after each:<br />
`fprintd-verify`<br />
`fprintd-list "$USER"`<br />
`fprintd-verify`<br />
`fprintd-list "$USER"`

The fingerprint must still appear after each verification. If it disappears, you're seeing the old SDCP bug (wrong library loaded or old enrollment).

5. Test this first, with no edits:<br />
`loginctl lock-session`

Look for a fingerprint option/icon on the lock screen, click it and touch the sensor, or just touch the sensor. If it unlocks, you're done for the desktop. If not, it is needed to create an explicit `/etc/pam.d/kde-fingerprint` override.

6. Add a second finger<br />
Pick a different finger name, for example:<br />
`fprintd-enroll -f left-index-finger`

Touch the sensor repeatedly until enroll-completed.

Valid finger names are:<br />
| Left Hand | Right Hand |
|---|---|
| left-thumb | right-thumb |
| left-index-finger | right-index-finger |
| left-middle-finger | right-middle-finger |
| left-ring-finger | right-ring-finger |
| left-little-finger | right-little-finger |

Confirm both are enrolled:<br />
`fprintd-list "$USER"`

You should see two entries, e.g.:<br />
 - #0: right-index-finger
 - #1: left-index-finger

Test each one:<br />
`fprintd-verify -f right-index-finger`<br />
`fprintd-verify -f left-index-finger`

Or just fprintd-verify with no -f — it tries any enrolled finger.

7. Other integrations (optional, not needed for login)<br />
Current relevant files:

| File | Current content |
|-----|-----|
| /etc/pam.d/sudo	| auth include system-auth (no fingerprint) |
| /etc/pam.d/sddm	| auth include system-login (no fingerprint) |
| /etc/pam.d/login	| auth include system-local-login (no fingerprint) |
| /usr/lib/pam.d/polkit-1	| vendor, no fingerprint |

Option A — sudo
Add one line at the top of `/etc/pam.d/sudo`:<br />
`+auth		sufficient	pam_fprintd.so max-tries=1 timeout=10<br />
 auth		include		system-auth`

Effect: fingerprint is tried first; if it fails or times out after 10 s, password still works. Downside: sudo can pause up to 10 s waiting for a finger before showing the password prompt (PAM serialises methods).

Option B — polkit (GUI admin prompts)
Create `/etc/pam.d/polkit-1` (overrides the vendor file):

```text
#%PAM-1.0
auth       sufficient   pam_fprintd.so max-tries=1 timeout=10
auth       include      system-auth
account    include      system-auth
password   include      system-auth
session    include      system-auth
```
Same trade-off, and polkit prompts are frequent.


## Setup SMB automount:
Create credentials file. Replace with your actual credentials
sudo mkdir -p /etc/samba
sudo tee /etc/samba/creds-share << 'EOF' > /dev/null
username=myuser
password=mypassword
EOF
```

Then secure permissions:<br />
`sudo chmod 600 /etc/samba/creds-share`

Create mount-point:<br />
`sudo mkdir -p /mnt/cwwk`<br />
You can call it whatever, change "cwwk" to what you want.<br />
Same thing goes for "//192.168.1.100/TrueNAS-share" which needs to change to your mount-location.

Then configure the automount (via /etc/fstab) (verify uid/gid with your user):<br />
Open the file: `sudo vi /etc/fstab`<br />
Add this line at the bottom (replace the IP and share name with yours, keep it as a one-liner):
```
//192.168.1.100/TrueNAS-share /mnt/cwwk cifs credentials=/etc/samba/creds-share,iocharset=utf8,uid=1000,gid=1000,file_mode=0664,dir_mode=0775,noserverino,vers=3.0,noauto,x-systemd.automount,x-systemd.idle-timeout=300,x-systemd.mount-timeout=10,_netdev,nofail 0 0
```

Key benefits of these options:
- noauto,x-systemd.automount: Mounts only when you try to open the folder.
- x-systemd.idle-timeout=300: Unmounts after 5 mins of inactivity (saves battery/prevents hangs).
- x-systemd.mount-timeout=10: Stops the system from freezing if the server is offline.
- _netdev: Ensures the system waits for network before attempting the mount.

Finalize and Activate:<br />
Run these commands to tell systemd to process your new fstab entry and start the automount trigger.

Reload systemd:<br />
`sudo systemctl daemon-reload`

Start the automount trigger:<br />
`sudo systemctl restart remote-fs.target`

Testing the Setup:<br />
Check status:<br />
`systemctl status mnt-cwwk.automount` should show active (waiting).

Verify it's NOT mounted yet:<br />
`mount | grep cwwk` should return nothing.

Access the share:<br />
`ls /mnt/cwwk`

Verify it IS mounted now:<br />
`mount | grep cwwk` should now show the connection.

For robust WiFi setup for the SMB mount:<br />
This ensures your WiFi connects during the boot process (at the system level) rather than waiting for you to log in and unlock your KWallet.<br />

Replace "TheSSID" with your actual WiFi name (SSID). Run `nmcli connection show` to find it.<br />

Enable the service that waits for network before mounting:<br />
`sudo systemctl enable NetworkManager-wait-online.service`

Tell NetworkManager to store the password in the system config (psk-flags 0), and give it a high priority:<br />
`sudo nmcli connection modify "TheSSID" \
    wifi-sec.psk-flags 0 \
    connection.autoconnect-priority 10 \
    connection.wait-device-timeout 10`

Save your password into the system-level config file:<br />
`sudo nmcli connection modify "TheSSID" wifi-sec.psk "YOUR_ACTUAL_PASSWORD"`

Apply the changes:<br />
`sudo nmcli connection up "TheSSID"`

After running the commands above, verify that the flag is set to 0 (which means "store in the system files"):<br />
`nmcli -s connection show "TheSSID" | grep psk-flags`<br />
It should output: 802-11-wireless-security.psk-flags: 0

## Create a Dolphin “Places” bookmark
Replace /mnt/cwwk with whatever you named it above.<br />
Open Dolphin.<br />
Navigate to /mnt/cwwk.<br />
Press Ctrl+D (or Bookmarks → Add to Places).<br />
This adds a persistent sidebar entry called “cwwk” (you can rename it).<br />
Since the share is mounted and owned by your user, it loads immediately without hanging.

Optional: Create a .desktop shortcut<br />
If you want a clickable shortcut elsewhere (like on Desktop):<br />
Create ~/Desktop/TrueNAS Share.desktop with:
```
[Desktop Entry]
Type=Link
Name=TrueNAS Share
Icon=folder-remote
URL=file:///mnt/cwwk/
```
Make it executable so some desktop environments recognize it:<br />
`chmod +x ~/Desktop/TrueNAS\ Share.desktop`

Clicking it opens the mounted share in Dolphin immediately.

## macOS theming on KDE Plasma:
Recommendation: MacSequoia if you want the latest look, WhiteSur if you want the most stable.<br />
All three use the same stack.

Install the full stack:<br />
### Kvantum engine (required for proper widget styling)
`sudo pacman -S kvantum`

### Clone MacSequoia (or swap for WhiteSur/MacVentura)
`cd ~`<br />
`git clone https://github.com/vinceliuice/MacSequoia-kde`<br />
`cd MacSequoia-kde`<br />
`sudo ./install.sh`

### WhiteSur icon pack (works with all three themes)
`cd ~`<br />
`git clone https://github.com/vinceliuice/WhiteSur-icon-theme`<br />
`cd WhiteSur-icon-theme`<br />
`sudo ./install.sh`

### WhiteSur cursor
`cd ~`<br />
`git clone https://github.com/vinceliuice/WhiteSur-cursors`<br />
`cd WhiteSur-cursors`<br />
`sudo ./install.sh`

### Apply in KDE Settings
System Settings → Appearance → Global Theme → select MacSequoia<br />
System Settings → Appearance → Application Style → set to Kvantum, then open kvantummanager and select MacSequoia<br />
System Settings → Appearance → Icons → WhiteSur<br />
System Settings → Appearance → Cursors → WhiteSur<br />

For the dock (makes it really feel like macOS):<br />
`sudo pacman -S latte-dock`

GTK apps (Chrome, Firefox etc.):<br />
`cd ~`
`git clone https://github.com/vinceliuice/WhiteSur-gtk-theme`
`cd WhiteSur-gtk-theme`
`sudo ./install.sh`

This makes GTK apps match the KDE theme so everything looks consistent.

## How to update BIOS on Lenovo Yoga Pro 7 when running Linux
Lenovo support page for this model only provides "*.exe" installer for BIOS updates. There is no option in the BIOS itself to select a binary blob from USB stick, none whatsoever.

The way to do a BIOS update anyway below (2 ways):
### Booting with LiveCD/LiveUSB
- [Hiren's BootCD Preinstallation Environment](https://www.hirensbootcd.org/)
 4 GB USB stick
- [Ventoy](https://ventoy.net/en/index.html)
- The [BIOS update installer from Lenovo](https://pcsupport.lenovo.com/pl/en/products/laptops-and-netbooks/yoga-series/yoga-pro-7-14asp9/downloads/driver-list/component?name=BIOS%2FUEFI&id=5AC6A815-321D-440E-8833-B07A93E0428C). Make sure you pick the one for your specific machine!

The steps are as follows:
- Install Ventoy on the USB stick
- Copy over the BootCD's iso onto Ventoy partition
- Copy over the BIOS update onto Ventoy partition
- Boot from Ventoy USB stick
- Find the BIOS update installer on the portable (aka LiveUSB) Windows and run it.

### Flash from within Linux (not tried yet)
You don't actually need WinPE, Hiren's BootCD PE or weird hack tools for any of this, you can use `fwupd` just fine:
- Download the "BIOS Updater" Windows executable file from Lenovo's support website. [BIOS update installer from Lenovo](https://pcsupport.lenovo.com/pl/en/products/laptops-and-netbooks/yoga-series/yoga-pro-7-14asp9/downloads/driver-list/component?name=BIOS%2FUEFI&id=5AC6A815-321D-440E-8833-B07A93E0428C). Make sure you pick the one for your specific machine!
- Unzip that executable file with either 7z or a desktop archive manager (Ark works)
- Get the ~34MiB .fd file, this is the actual firmware image
- Look up your system firmware device ID: `doas fwupdtool get-devices | grep -A 1 "System Firmware"`
- Prepare the firmware flash process with: `doas fwupdtool install-blob [filename].fd [system firmware device ID]`

When the tool asks you to reboot, let it do so.
The laptop will update the firmware first using H2OFFT and then the internal flashing utility ( it will restart twice).

Once everything's done, you're back to GRUB/rEFInd
