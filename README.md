# CCTV & Surveillance Systems: Installation, Configuration & Maintenance

[![Vendor](https://img.shields.io/badge/Vendor-Hikvision-red)](https://www.hikvision.com)
[![Category](https://img.shields.io/badge/Category-IT%20Infrastructure-blue)](#)
[![Status](https://img.shields.io/badge/Status-Hands--on%20Experience-green)](#)

This repository documents the installation, configuration, and maintenance of IP-based surveillance systems, based on hands-on work with Hikvision IP cameras and Network Video Recorders (NVRs). It is written as a practical reference that follows a deployment from start to finish: network planning, physical installation, camera activation, NVR setup, verification, and ongoing maintenance.

<p align="center">
  <img src="images/deployment-steps.svg" width="90%" alt="CCTV deployment: six steps from network planning to a verified system">
  <br>
  <em>The six deployment stages, from network planning (Step 1) to a verified, running system (Step 6)</em>
</p>

---

## Contents

- [Scope](#scope)
- [Prerequisites](#prerequisites)
- [Network Planning](#network-planning)
- [Physical Installation](#physical-installation)
- [Camera Configuration](#camera-configuration)
- [NVR Configuration](#nvr-configuration)
- [Testing and Verification](#testing-and-verification)
- [Maintenance](#maintenance)
- [Security Best Practices](#security-best-practices)
- [Troubleshooting](#troubleshooting)
- [Lessons Learned](#lessons-learned)
- [Contributing](#contributing)
- [License](#license)

---

## Scope

This guide covers the following work:

- Physical installation and positioning of IP cameras
- Structured network cabling and connectivity
- IP addressing and camera activation
- NVR configuration and camera integration
- Testing and monitoring of live and recorded footage
- Routine maintenance of IP-based surveillance systems

## Prerequisites

### Hardware

| Component | Description |
|---|---|
| IP cameras | Hikvision IP cameras, such as the DS-2CD series |
| NVR | Hikvision NVR with PoE ports, or an external PoE switch |
| Storage | Surveillance-grade HDD(s), recognized by the NVR |
| Network switch | Managed or unmanaged PoE switch, required if the NVR lacks PoE ports |
| Cabling | Cat5e or Cat6 Ethernet with RJ45 connectors |
| Monitor | HDMI or VGA display for local NVR setup |
| Input device | USB mouse for navigating the NVR interface |
| Power | Camera power supplies (for non-PoE cameras) and the NVR power supply |

### Software and Tools

- **SADP Tool** (Search Active Devices Protocol): discovers and activates devices on the local network
- **Web browser** or the Hikvision web plugin, for direct camera access
- **iVMS-4200** (optional): centralized desktop management
- **Hik-Connect** (optional): mobile remote viewing

## Network Planning

Planning the network before installing hardware prevents most problems that appear later. A clear addressing scheme makes configuration faster and makes faults easier to trace.

Place the cameras, the NVR, and the monitoring workstation on a dedicated VLAN or subnet, separate from general office or home traffic. The table below shows an example layout.

| Device | Example IP address |
|---|---|
| Router / gateway | 192.168.1.1 |
| NVR | 192.168.10.2 |
| Camera 1 | 192.168.10.11 |
| Camera 2 | 192.168.10.12 |
| Camera 3 | 192.168.10.13 |
| Camera 4 | 192.168.10.14 |

Before proceeding, confirm the following:

- [ ] The chosen subnet does not overlap with existing networks
- [ ] A static address range is reserved for cameras and the NVR
- [ ] The PoE budget covers total camera power draw plus overhead
- [ ] Storage capacity matches the required retention period, bitrate, and camera count
- [ ] Every cable run is under 100 m (328 ft)

## Physical Installation

### Camera Placement

Good placement determines how useful the footage will be, so it is worth taking time over. Survey the site first and identify entry points, blind spots, and areas that need coverage.

Mount each camera at a height of about 2.5 to 3.5 m (8 to 11 ft). This range gives good coverage while keeping the camera out of easy reach. Avoid pointing cameras directly at the sun or at reflective surfaces unless the camera supports WDR (Wide Dynamic Range). Angle the lens downward by roughly 15 to 30 degrees to capture more detail at the level of people and vehicles.

Before fixing a mount permanently, power the camera and check the live feed to confirm the field of view.

![Camera placement](images/camera-placement.jpg)

### Cabling

Run Cat5e or Cat6 cable from each camera location to the switch or NVR. Terminate both ends using the T568B standard, unless your environment already follows T568A consistently. Test every cable with a cable tester before connecting any equipment, and label both ends with the camera number and location. Where possible, keep power and data cables separated to reduce interference.

### Connecting Equipment

1. Connect the NVR to the network switch.
2. Connect each camera to a PoE port on the NVR or the PoE switch.
3. Connect the NVR to a monitor using HDMI or VGA.
4. Power on the NVR and confirm that the storage drive is detected.

## Camera Configuration

Hikvision cameras with recent firmware must be **activated** before first use. Activation sets an administrator password that meets the device's security policy.

### Step 1: Discover the Camera

1. Connect a laptop to the same network segment as the camera.
2. Open **SADP Tool** and click **Refresh**.
3. Locate the device. An unconfigured camera typically uses the default address **192.168.1.64**.

### Step 2: Activate the Camera

1. Select the inactive device in SADP.
2. Enter a strong password of at least 8 characters, combining uppercase and lowercase letters, digits, and special characters.
3. Confirm the password and click **Activate**.
4. Store the password in a credential manager.

### Step 3: Assign a Static IP Address

1. Select the activated camera in SADP.
2. Enter the planned IP address, subnet mask, and gateway.
3. Enter the administrator password to confirm the change.
4. Click **Modify**. The camera reboots and is available at its new address.

### Step 4: Verify Access

1. Open a browser and go to `http://192.168.10.11`, or the address you assigned.
2. Log in with the administrator account.
3. Confirm that the live view displays correctly.
4. Under **Time** settings, synchronize the clock with an NTP server.

### Step 5: Configure Video Settings

Navigate to **Configuration → Video/Audio → Video** and apply the settings below. These values are a sensible starting point for 1080p monitoring.

| Setting | Recommended value | Notes |
|---|---|---|
| Stream type | Main stream for recording, sub stream for preview | The sub stream reduces bandwidth for live view |
| Video encoding | H.265+ or H.264+ | H.265 saves storage; confirm the NVR supports it |
| Resolution | 1080p (2 MP) or as required | Higher resolution increases storage use |
| Frame rate | 15 to 25 fps | Lower values reduce bandwidth and storage |
| Bitrate type | Variable (VBR) | Balances image quality and storage |
| Maximum bitrate | 2048 to 4096 Kbps for 1080p | Adjust for scene complexity |

## NVR Configuration

This section walks through setting up a Hikvision NVR, from first boot to recording, remote access, and backup. Menu names and default ports vary by model and firmware, so check them against your device.

### Step 1: First Boot and Setup Wizard

1. Power on the NVR and wait for startup to complete.
2. When prompted, set a strong administrator password.
3. Add a security question or recovery email, if the device offers it.
4. Complete the Setup Wizard, which covers:
   - Language and time zone
   - Date and time format
   - Network settings, or configure these later
   - HDD initialization, if prompted
5. Click **Finish** to reach the live view.

### Step 2: Initialize the Storage Drive

A new hard drive must be initialized before the NVR can record to it.

1. Go to **Menu → HDD Management** (or **Storage → HDD**).
2. Select the drive and click **Init**.
3. Confirm the action. **Initialization erases all data on the drive.**
4. Wait until the status changes to **Normal**.

### Step 3: Configure Network Settings

1. Go to **Menu → Configuration → Network → TCP/IP**.
2. Set the **NIC Type** to Auto. If auto-negotiation causes connection problems, select a fixed speed such as 1000M Self-Adaptive.
3. Choose **DHCP** or **Static**. For a static address, enter the NVR's IP address (for example, 192.168.10.2), the subnet mask, the default gateway, and a DNS server.
4. Confirm the service ports: **HTTP** 80, **RTSP** 554, and **Server** 8000.
5. Click **Save** and wait for the network services to restart.

### Step 4: Set Date and Time

1. Go to **Menu → System → General → Date and Time**.
2. Set the time zone, date format, and system time.
3. Enable **NTP** and enter a server, such as `pool.ntp.org` or a local NTP server.
4. Click **Save**.

Accurate timestamps matter for evidence and for correlating events across cameras, so verify them before moving on.

### Step 5: Add Cameras

There are two ways to add cameras, depending on how they are connected.

**Option A: Plug-and-Play (PoE NVR)**

Use this option when cameras are plugged directly into the NVR's PoE ports.

1. Go to **Menu → Camera → Camera Management**.
2. Confirm that **Plug-and-Play** is enabled.
3. Wait for the connected cameras to appear with the status **Online**.
4. Click **Save**.

**Option B: Manual Add (non-PoE or remote camera)**

Use this option for cameras on the network that are not connected to the NVR's PoE ports.

1. Go to **Menu → Camera → Camera Management**.
2. Click **Search** to scan the network.
3. Select the camera. If it is not yet activated, activate it here by setting a password.
4. Enter the camera's IP address, port **8000**, the username **admin**, and its password.
5. Click **Add** and confirm that the status reads **Online**.

After adding each camera, check the following: a live image appears in the preview window, the status indicator shows as online, and the stream type (main or sub) is correct for that channel.

![NVR setup](images/nvr-setup.jpg)

### Step 6: Configure Recording Schedules

1. Go to **Menu → Storage → Schedule** (or **Record → Schedule**).
2. Select a channel.
3. Choose a record type:
   - **Continuous** records at all times.
   - **Motion** records only when motion is detected.
   - **Alarm** records when a sensor or alarm is triggered.
4. Drag across the weekly grid to define the schedule.
5. Use **Copy** to apply the same schedule to other channels.
6. Click **Save**.

A practical baseline is continuous recording at entry points and motion-triggered recording in interior and low-traffic areas.

### Step 7: Configure Motion Detection (Optional)

1. Go to **Menu → Event → Motion Detection**.
2. Select a channel and enable motion detection.
3. Draw the detection area, leaving out zones with constant movement such as trees or passing traffic.
4. Set the sensitivity. A value of 50 to 60 is a reasonable starting point, which you can adjust after testing.
5. Set the arming schedule to match operating hours.
6. Choose the linkage action: recording, notification, or an alarm output.
7. Click **Save**.

### Step 8: Configure User Accounts

Give each person their own account rather than sharing the administrator login.

1. Go to **Menu → System → User Management**.
2. Click **Add** and enter a username and a strong password.
3. Assign a role:
   - **Operator** can view live footage and play back recordings.
   - **Administrator** has full configuration access.
4. Avoid using the default `admin` account for daily operation.
5. Click **OK**.

### Step 9: Configure Remote Access (Optional)

**Option A: Hik-Connect (recommended)**

1. Go to **Menu → Configuration → Network → Platform Access**.
2. Enable the service and note the verification code.
3. Install the Hik-Connect app on a mobile device.
4. Add the NVR by scanning the QR code, or by entering its serial number and verification code.

**Option B: Port Forwarding (advanced)**

Port forwarding exposes the NVR to the internet, so use it only with strong security controls in place.

1. Reserve a static IP address for the NVR.
2. Forward the required ports on the router, such as HTTP 80, Server 8000, and RTSP 554.
3. Restrict access to known public IP addresses where possible.
4. Change default ports and passwords before exposing any service.

### Step 10: Back Up the Configuration

1. Go to **Menu → System → Maintenance → Backup**.
2. Insert a USB drive.
3. Export the configuration file.
4. Store the backup securely, labeled with the date and the NVR's serial number.

## Testing and Verification

Run these checks after installation and after any configuration change. Once every check passes, the system is up and fully running.

![System up and fully running](images/system-running.jpg)

| Test | Expected result |
|---|---|
| Live view (all channels) | Each camera shows a clear, correctly framed image |
| Recording status | Each channel records during its scheduled periods |
| Playback search | Footage plays back with correct timestamps |
| Motion detection | Walking through the detection zone logs an event |
| Remote access | Live view works from a mobile device outside the local network |
| Power loss recovery | Cameras reconnect and recording resumes after a power cycle |
| Storage retention | The oldest footage is overwritten when the drive is full |
| Time sync | NVR and camera timestamps match |

## Maintenance

### Routine Schedule

**Weekly**
- Confirm that all cameras show as online
- Spot-check recorded footage on several channels
- Review event and alarm logs

**Monthly**
- Clean lenses and housings
- Inspect for water ingress, condensation, and physical damage
- Check storage health and remaining capacity
- Verify that firmware is current

**Quarterly**
- Review user accounts and remove any that are no longer needed
- Test restoring a configuration backup
- Inspect cable runs and PoE switch health

### Firmware Updates

1. Download firmware from the official Hikvision website, matching your exact model.
2. Verify the checksum, if one is provided.
3. Back up the configuration before updating.
4. Perform the update during a planned maintenance window.
5. Verify all channels and recording afterward.

## Security Best Practices

- Change all default passwords during activation.
- Place cameras and the NVR on a separate VLAN.
- Disable UPnP on the router unless it is required.
- Do not expose the NVR directly to the internet. Use a VPN or a secure remote access service instead.
- Keep firmware up to date.
- Use individual role-based accounts rather than a shared administrator account.
- Disable unused services and ports.
- Log out of the web interface after configuration.

## Troubleshooting

| Symptom | Likely cause | Resolution |
|---|---|---|
| Camera not found in SADP | Different subnet or cable fault | Connect to the same network segment and test the cable |
| Camera shows Offline on the NVR | IP conflict or incorrect credentials | Verify the IP address and password, and check for duplicate addresses |
| Status is Online but there is no live view | Stream type or codec mismatch | Switch to the sub stream or adjust the video encoding |
| Gaps in recording | Storage full or HDD fault | Check HDD status and retention settings |
| Incorrect timestamps | NTP not configured | Set the time zone and NTP server on the NVR and cameras |
| PoE camera has no power | Insufficient PoE budget or faulty port | Check the switch's PoE budget and try another port |
| Poor image quality | Dirty lens, backlighting, or low bitrate | Clean the lens, enable WDR, or increase the bitrate |

## Lessons Learned

- **Plan the network before handling hardware.** Most issues trace back to addressing or subnet mismatches.
- **Activate and document every device immediately.** Unactivated cameras are a security risk and are hard to locate later.
- **Test camera placement on a live feed** before mounting permanently.
- **Calculate storage early.** Retention depends on bitrate, resolution, camera count, and drive capacity.
- **Keep configuration backups current.** A failed NVR can be restored in minutes when a recent backup exists.

## Contributing

Corrections and suggestions are welcome. Please open an issue or submit a pull request.

## License

This documentation is provided for educational purposes. Always check procedures against the official Hikvision documentation for your specific model and firmware version.# CCTV & Surveillance Systems: Installation, Configuration & Maintenance

[![Vendor](https://img.shields.io/badge/Vendor-Hikvision-red)](https://www.hikvision.com)
[![Category](https://img.shields.io/badge/Category-IT%20Infrastructure-blue)](#)
[![Status](https://img.shields.io/badge/Status-Hands--on%20Experience-green)](#)

This repository documents the installation, configuration, and maintenance of IP-based surveillance systems, based on hands-on work with Hikvision IP cameras and Network Video Recorders (NVRs). It is written as a practical reference that follows a deployment from start to finish: network planning, physical installation, camera activation, NVR setup, verification, and ongoing maintenance.

<p align="center">
  <img src="images/deployment-steps.svg" width="90%" alt="CCTV deployment: six steps from network planning to a verified system">
  <br>
  <em>The six deployment stages, from network planning (Step 1) to a verified, running system (Step 6)</em>
</p>

---

## Contents

- [Scope](#scope)
- [Prerequisites](#prerequisites)
- [Network Planning](#network-planning)
- [Physical Installation](#physical-installation)
- [Camera Configuration](#camera-configuration)
- [NVR Configuration](#nvr-configuration)
- [Testing and Verification](#testing-and-verification)
- [Maintenance](#maintenance)
- [Security Best Practices](#security-best-practices)
- [Troubleshooting](#troubleshooting)
- [Lessons Learned](#lessons-learned)
- [Contributing](#contributing)
- [License](#license)

---

## Scope

This guide covers the following work:

- Physical installation and positioning of IP cameras
- Structured network cabling and connectivity
- IP addressing and camera activation
- NVR configuration and camera integration
- Testing and monitoring of live and recorded footage
- Routine maintenance of IP-based surveillance systems

## Prerequisites

### Hardware

| Component | Description |
|---|---|
| IP cameras | Hikvision IP cameras, such as the DS-2CD series |
| NVR | Hikvision NVR with PoE ports, or an external PoE switch |
| Storage | Surveillance-grade HDD(s), recognized by the NVR |
| Network switch | Managed or unmanaged PoE switch, required if the NVR lacks PoE ports |
| Cabling | Cat5e or Cat6 Ethernet with RJ45 connectors |
| Monitor | HDMI or VGA display for local NVR setup |
| Input device | USB mouse for navigating the NVR interface |
| Power | Camera power supplies (for non-PoE cameras) and the NVR power supply |

### Software and Tools

- **SADP Tool** (Search Active Devices Protocol): discovers and activates devices on the local network
- **Web browser** or the Hikvision web plugin, for direct camera access
- **iVMS-4200** (optional): centralized desktop management
- **Hik-Connect** (optional): mobile remote viewing

## Network Planning

Planning the network before installing hardware prevents most problems that appear later. A clear addressing scheme makes configuration faster and makes faults easier to trace.

Place the cameras, the NVR, and the monitoring workstation on a dedicated VLAN or subnet, separate from general office or home traffic. The table below shows an example layout.

| Device | Example IP address |
|---|---|
| Router / gateway | 192.168.1.1 |
| NVR | 192.168.10.2 |
| Camera 1 | 192.168.10.11 |
| Camera 2 | 192.168.10.12 |
| Camera 3 | 192.168.10.13 |
| Camera 4 | 192.168.10.14 |

Before proceeding, confirm the following:

- [ ] The chosen subnet does not overlap with existing networks
- [ ] A static address range is reserved for cameras and the NVR
- [ ] The PoE budget covers total camera power draw plus overhead
- [ ] Storage capacity matches the required retention period, bitrate, and camera count
- [ ] Every cable run is under 100 m (328 ft)

## Physical Installation

### Camera Placement

Good placement determines how useful the footage will be, so it is worth taking time over. Survey the site first and identify entry points, blind spots, and areas that need coverage.

Mount each camera at a height of about 2.5 to 3.5 m (8 to 11 ft). This range gives good coverage while keeping the camera out of easy reach. Avoid pointing cameras directly at the sun or at reflective surfaces unless the camera supports WDR (Wide Dynamic Range). Angle the lens downward by roughly 15 to 30 degrees to capture more detail at the level of people and vehicles.

Before fixing a mount permanently, power the camera and check the live feed to confirm the field of view.

![Camera placement](images/camera-placement.jpg)

### Cabling

Run Cat5e or Cat6 cable from each camera location to the switch or NVR. Terminate both ends using the T568B standard, unless your environment already follows T568A consistently. Test every cable with a cable tester before connecting any equipment, and label both ends with the camera number and location. Where possible, keep power and data cables separated to reduce interference.

### Connecting Equipment

1. Connect the NVR to the network switch.
2. Connect each camera to a PoE port on the NVR or the PoE switch.
3. Connect the NVR to a monitor using HDMI or VGA.
4. Power on the NVR and confirm that the storage drive is detected.

## Camera Configuration

Hikvision cameras with recent firmware must be **activated** before first use. Activation sets an administrator password that meets the device's security policy.

### Step 1: Discover the Camera

1. Connect a laptop to the same network segment as the camera.
2. Open **SADP Tool** and click **Refresh**.
3. Locate the device. An unconfigured camera typically uses the default address **192.168.1.64**.

### Step 2: Activate the Camera

1. Select the inactive device in SADP.
2. Enter a strong password of at least 8 characters, combining uppercase and lowercase letters, digits, and special characters.
3. Confirm the password and click **Activate**.
4. Store the password in a credential manager.

### Step 3: Assign a Static IP Address

1. Select the activated camera in SADP.
2. Enter the planned IP address, subnet mask, and gateway.
3. Enter the administrator password to confirm the change.
4. Click **Modify**. The camera reboots and is available at its new address.

### Step 4: Verify Access

1. Open a browser and go to `http://192.168.10.11`, or the address you assigned.
2. Log in with the administrator account.
3. Confirm that the live view displays correctly.
4. Under **Time** settings, synchronize the clock with an NTP server.

### Step 5: Configure Video Settings

Navigate to **Configuration → Video/Audio → Video** and apply the settings below. These values are a sensible starting point for 1080p monitoring.

| Setting | Recommended value | Notes |
|---|---|---|
| Stream type | Main stream for recording, sub stream for preview | The sub stream reduces bandwidth for live view |
| Video encoding | H.265+ or H.264+ | H.265 saves storage; confirm the NVR supports it |
| Resolution | 1080p (2 MP) or as required | Higher resolution increases storage use |
| Frame rate | 15 to 25 fps | Lower values reduce bandwidth and storage |
| Bitrate type | Variable (VBR) | Balances image quality and storage |
| Maximum bitrate | 2048 to 4096 Kbps for 1080p | Adjust for scene complexity |

## NVR Configuration

This section walks through setting up a Hikvision NVR, from first boot to recording, remote access, and backup. Menu names and default ports vary by model and firmware, so check them against your device.

### Step 1: First Boot and Setup Wizard

1. Power on the NVR and wait for startup to complete.
2. When prompted, set a strong administrator password.
3. Add a security question or recovery email, if the device offers it.
4. Complete the Setup Wizard, which covers:
   - Language and time zone
   - Date and time format
   - Network settings, or configure these later
   - HDD initialization, if prompted
5. Click **Finish** to reach the live view.

### Step 2: Initialize the Storage Drive

A new hard drive must be initialized before the NVR can record to it.

1. Go to **Menu → HDD Management** (or **Storage → HDD**).
2. Select the drive and click **Init**.
3. Confirm the action. **Initialization erases all data on the drive.**
4. Wait until the status changes to **Normal**.

### Step 3: Configure Network Settings

1. Go to **Menu → Configuration → Network → TCP/IP**.
2. Set the **NIC Type** to Auto. If auto-negotiation causes connection problems, select a fixed speed such as 1000M Self-Adaptive.
3. Choose **DHCP** or **Static**. For a static address, enter the NVR's IP address (for example, 192.168.10.2), the subnet mask, the default gateway, and a DNS server.
4. Confirm the service ports: **HTTP** 80, **RTSP** 554, and **Server** 8000.
5. Click **Save** and wait for the network services to restart.

### Step 4: Set Date and Time

1. Go to **Menu → System → General → Date and Time**.
2. Set the time zone, date format, and system time.
3. Enable **NTP** and enter a server, such as `pool.ntp.org` or a local NTP server.
4. Click **Save**.

Accurate timestamps matter for evidence and for correlating events across cameras, so verify them before moving on.

### Step 5: Add Cameras

There are two ways to add cameras, depending on how they are connected.

**Option A: Plug-and-Play (PoE NVR)**

Use this option when cameras are plugged directly into the NVR's PoE ports.

1. Go to **Menu → Camera → Camera Management**.
2. Confirm that **Plug-and-Play** is enabled.
3. Wait for the connected cameras to appear with the status **Online**.
4. Click **Save**.

**Option B: Manual Add (non-PoE or remote camera)**

Use this option for cameras on the network that are not connected to the NVR's PoE ports.

1. Go to **Menu → Camera → Camera Management**.
2. Click **Search** to scan the network.
3. Select the camera. If it is not yet activated, activate it here by setting a password.
4. Enter the camera's IP address, port **8000**, the username **admin**, and its password.
5. Click **Add** and confirm that the status reads **Online**.

After adding each camera, check the following: a live image appears in the preview window, the status indicator shows as online, and the stream type (main or sub) is correct for that channel.

![NVR setup](images/nvr-setup.jpg)

### Step 6: Configure Recording Schedules

1. Go to **Menu → Storage → Schedule** (or **Record → Schedule**).
2. Select a channel.
3. Choose a record type:
   - **Continuous** records at all times.
   - **Motion** records only when motion is detected.
   - **Alarm** records when a sensor or alarm is triggered.
4. Drag across the weekly grid to define the schedule.
5. Use **Copy** to apply the same schedule to other channels.
6. Click **Save**.

A practical baseline is continuous recording at entry points and motion-triggered recording in interior and low-traffic areas.

### Step 7: Configure Motion Detection (Optional)

1. Go to **Menu → Event → Motion Detection**.
2. Select a channel and enable motion detection.
3. Draw the detection area, leaving out zones with constant movement such as trees or passing traffic.
4. Set the sensitivity. A value of 50 to 60 is a reasonable starting point, which you can adjust after testing.
5. Set the arming schedule to match operating hours.
6. Choose the linkage action: recording, notification, or an alarm output.
7. Click **Save**.

### Step 8: Configure User Accounts

Give each person their own account rather than sharing the administrator login.

1. Go to **Menu → System → User Management**.
2. Click **Add** and enter a username and a strong password.
3. Assign a role:
   - **Operator** can view live footage and play back recordings.
   - **Administrator** has full configuration access.
4. Avoid using the default `admin` account for daily operation.
5. Click **OK**.

### Step 9: Configure Remote Access (Optional)

**Option A: Hik-Connect (recommended)**

1. Go to **Menu → Configuration → Network → Platform Access**.
2. Enable the service and note the verification code.
3. Install the Hik-Connect app on a mobile device.
4. Add the NVR by scanning the QR code, or by entering its serial number and verification code.

**Option B: Port Forwarding (advanced)**

Port forwarding exposes the NVR to the internet, so use it only with strong security controls in place.

1. Reserve a static IP address for the NVR.
2. Forward the required ports on the router, such as HTTP 80, Server 8000, and RTSP 554.
3. Restrict access to known public IP addresses where possible.
4. Change default ports and passwords before exposing any service.

### Step 10: Back Up the Configuration

1. Go to **Menu → System → Maintenance → Backup**.
2. Insert a USB drive.
3. Export the configuration file.
4. Store the backup securely, labeled with the date and the NVR's serial number.

## Testing and Verification

Run these checks after installation and after any configuration change. Once every check passes, the system is up and fully running.

![System up and fully running](images/system-running.jpg)

| Test | Expected result |
|---|---|
| Live view (all channels) | Each camera shows a clear, correctly framed image |
| Recording status | Each channel records during its scheduled periods |
| Playback search | Footage plays back with correct timestamps |
| Motion detection | Walking through the detection zone logs an event |
| Remote access | Live view works from a mobile device outside the local network |
| Power loss recovery | Cameras reconnect and recording resumes after a power cycle |
| Storage retention | The oldest footage is overwritten when the drive is full |
| Time sync | NVR and camera timestamps match |

## Maintenance

### Routine Schedule

**Weekly**
- Confirm that all cameras show as online
- Spot-check recorded footage on several channels
- Review event and alarm logs

**Monthly**
- Clean lenses and housings
- Inspect for water ingress, condensation, and physical damage
- Check storage health and remaining capacity
- Verify that firmware is current

**Quarterly**
- Review user accounts and remove any that are no longer needed
- Test restoring a configuration backup
- Inspect cable runs and PoE switch health

### Firmware Updates

1. Download firmware from the official Hikvision website, matching your exact model.
2. Verify the checksum, if one is provided.
3. Back up the configuration before updating.
4. Perform the update during a planned maintenance window.
5. Verify all channels and recording afterward.

## Security Best Practices

- Change all default passwords during activation.
- Place cameras and the NVR on a separate VLAN.
- Disable UPnP on the router unless it is required.
- Do not expose the NVR directly to the internet. Use a VPN or a secure remote access service instead.
- Keep firmware up to date.
- Use individual role-based accounts rather than a shared administrator account.
- Disable unused services and ports.
- Log out of the web interface after configuration.

## Troubleshooting

| Symptom | Likely cause | Resolution |
|---|---|---|
| Camera not found in SADP | Different subnet or cable fault | Connect to the same network segment and test the cable |
| Camera shows Offline on the NVR | IP conflict or incorrect credentials | Verify the IP address and password, and check for duplicate addresses |
| Status is Online but there is no live view | Stream type or codec mismatch | Switch to the sub stream or adjust the video encoding |
| Gaps in recording | Storage full or HDD fault | Check HDD status and retention settings |
| Incorrect timestamps | NTP not configured | Set the time zone and NTP server on the NVR and cameras |
| PoE camera has no power | Insufficient PoE budget or faulty port | Check the switch's PoE budget and try another port |
| Poor image quality | Dirty lens, backlighting, or low bitrate | Clean the lens, enable WDR, or increase the bitrate |

## Lessons Learned

- **Plan the network before handling hardware.** Most issues trace back to addressing or subnet mismatches.
- **Activate and document every device immediately.** Unactivated cameras are a security risk and are hard to locate later.
- **Test camera placement on a live feed** before mounting permanently.
- **Calculate storage early.** Retention depends on bitrate, resolution, camera count, and drive capacity.
- **Keep configuration backups current.** A failed NVR can be restored in minutes when a recent backup exists.

## Contributing

Corrections and suggestions are welcome. Please open an issue or submit a pull request.

## License

This documentation is provided for educational purposes. Always check procedures against the official Hikvision documentation for your specific model and firmware version.
