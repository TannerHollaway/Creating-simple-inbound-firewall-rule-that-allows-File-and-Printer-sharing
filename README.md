# Creating a Simple Inbound Firewall Rule for File and Printer Sharing

This lab demonstrates how to create a simple inbound firewall rule that allows file and printer sharing on a trusted private network while maintaining security by blocking the same traffic on public, untrusted networks.

---

## Tools Used
- Windows Server 2022
- Windows Defender Firewall

---

Verify Windows Defender Firewall Status

Before creating any firewall rules, Windows Defender Firewall must be enabled and correctly configured.

In this step, the firewall state is verified to ensure:
- Windows Defender Firewall is active
- The **Private** network profile firewall is enabled

<img src="https://github.com/user-attachments/assets/e4ce22cc-12be-4182-9ea7-5a06cf3e63b1" alt="Verify Firewall Status" width="900">

Ensuring the firewall is active confirms that any rules created will be enforced as intended.

---

##  Create the Inbound Firewall Rule

An inbound firewall rule is created to allow **File and Printer Sharing** traffic.

<img src="https://github.com/user-attachments/assets/6f3d01d3-7622-4edf-b471-76f93bb27091" alt="Create Inbound Firewall Rule" width="900">

The rule is configured to apply only to the **Private** network profile.

---

## What This Configuration Does

This configuration allows file and printer sharing **only on trusted private networks**, such as internal LAN environments, while continuing to block the same traffic on **public networks**.

By restricting the rule to the private profile:
- File and printer sharing remains accessible where appropriate
- Exposure on untrusted or public networks is prevented
- The system maintains a secure default posture

---

## Result

File and printer sharing is successfully enabled for private network connections without reducing security on public networks.
