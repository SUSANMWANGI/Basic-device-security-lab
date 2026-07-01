# Cisco Packet Tracer Lab 2 – Basic Device Configuration and Password Security

## Overview

This lab focuses on configuring basic settings on Cisco routers and switches while implementing password security. The exercise introduces device naming, privileged EXEC mode security, password encryption, and saving device configurations.

## Objectives

- Configure hostnames for network devices.
- Configure privileged EXEC mode passwords.
- Enable password encryption.
- Configure an encrypted enable secret password.
- Verify password encryption in the running configuration.
- Save the running configuration to startup configuration.

## Network Topology

The network consists of:

- 1 Cisco 2911 Router (R1)
- 1 Cisco 2960 Switch (SW1)
- 3 PCs connected to the switch

## Tasks Performed

### 1. Configure Device Hostnames

Configured appropriate hostnames:

- Router → **R1**
- Switch → **SW1**

---

### 2. Configure Enable Password

Configured the privileged EXEC password:

```
enable password CCNA
```

---

### 3. Verify Password Access

Exited privileged mode and confirmed that the configured password successfully granted access.

---

### 4. Verify Running Configuration

Displayed the running configuration to observe how the password was stored before encryption.

```
show running-config
```

---

### 5. Encrypt Passwords

Enabled password encryption to secure all current and future plaintext passwords.

```
service password-encryption
```

---

### 6. Verify Encryption

Confirmed that passwords were now stored in encrypted format within the running configuration.

---

### 7. Configure Enable Secret

Configured a stronger encrypted privileged password.

```
enable secret Cisco
```

---

### 8. Test Privileged Access

Exited privileged EXEC mode and re-entered using the configured credentials.

Observed that the **enable secret** password takes precedence over the **enable password**.

---

### 9. Compare Password Encryption

Verified the encryption types used by:

- enable password
- enable secret

Observed that:

- **enable password** uses **Type 7 encryption**
- **enable secret** uses **Type 5 (or stronger depending on IOS version)** hashing

---

### 10. Save Configuration

Saved the running configuration to NVRAM.

```
copy running-config startup-config
```

---


## Skills Demonstrated

- Cisco IOS CLI navigation
- Router configuration
- Switch configuration
- Hostname configuration
- Privileged EXEC security
- Password encryption
- Configuration verification
- Saving configurations
- Basic Cisco device administration

---

## Files Included

```
Basic Device Security lab.pkt
README.md
Topology.png
```

---

## Key Concepts Learned

- Difference between **enable password** and **enable secret**
- Importance of encrypting passwords
- Using **service password-encryption**
- Viewing and verifying configurations
- Saving configurations permanently

---

## Technologies Used

- Cisco Packet Tracer
- Cisco IOS
- Cisco 2911 Router
- Cisco Catalyst 2960 Switch

---

## Learning Outcome

After completing this lab, I can confidently:

- Configure Cisco routers and switches using the CLI.
- Secure privileged EXEC mode with passwords.
- Encrypt device passwords.
- Verify configurations using Cisco IOS commands.
- Save configurations to prevent loss after reboot.

---

## Author

**Susan Mwangi**
Aspiring Network Security Specialist | CCNA Student | Passionate about Cybersecurity and Computer Networking
