# 📡 Home Wi-Fi Network & Security Setup (Cisco Packet Tracer)

A complete simulation of a secured Home Wi-Fi Network created using **Cisco Packet Tracer**. This project demonstrates configuring a Wireless Router, setting up Wi-Fi security (WPA2-PSK), hardware modification for end-devices (Wireless Cards), dynamic IP distribution via DHCP, and verifying network connectivity to an external server.

---

## 📸 Screenshots & Proof of Work

### 1. Network Topology
![Network Topology](topology.png)  
*(Complete workspace layout showing Router, Server, Laptop, PC, and Smartphone)*

### 2. Wi-Fi Security & Wireless Configuration
![Wi-Fi Security Setup](security_setup.png)  
*(Router GUI showing SSID configuration and WPA2-PSK passphrase settings)*

---

## 🛠️ Devices & Components Used

* **Wireless Router:** Linksys WRT300N (`Home-Router`)
* **External Server:** Dedicated Server (`Google-Server`)
* **End Devices:** 
  * Laptop (Upgraded with `WPC300N` Wireless Module)
  * PC (Upgraded with `WMP300N` Wireless Module)
  * Smart Device (Smartphone)
* **Cables:** Copper Straight-Through Cable (Connecting Router LAN Port to Server)

---

## ⚙️ Step-by-Step Implementation

### 1. External Server Configuration
![Assigned Static IP](Ip_configuration.png)


### 2. Wi-Fi SSID & WPA2 Security Setup (WRT300N)
* **DHCP:** Enabled by default on Router (`192.168.0.1`) to automatically assign IPs to connected devices.
* **SSID:** Changed default network name to `MyHomeWiFi`.
* **Security Protocol:** Configured `WPA2 Personal` (WPA2-PSK).
* **Encryption:** `AES`.
* **Passphrase:** `12345678`.

### 3. Hardware Modification & Wireless Connection
* **Laptop:** Powered OFF > Removed Ethernet card > Inserted **`WPC300N`** Wireless NIC > Powered ON > Connected via **PC Wireless** GUI.
* **PC:** Powered OFF > Removed Ethernet card > Inserted **`WMP300N`** Wireless NIC > Powered ON > Connected via **Wireless0** interface.
* **Smart Device:** Connected via **Config > Wireless0** using SSID `MyHomeWiFi` and passphrase `12345678`.

---

## 🧪 Testing & Verification (Ping Test)

To verify that wireless clients can communicate through the router to the external web server:
1. Opened **Command Prompt** on connected wireless devices (Smartphone/Laptop/PC).
2. Executed the ping command:
   ```bash
   ping 192.168.0.10