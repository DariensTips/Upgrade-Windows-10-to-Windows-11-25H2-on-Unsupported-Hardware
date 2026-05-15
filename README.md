# Upgrade Windows 10 to Windows 11 25H2 on Unsupported Hardware

This repository accompanies the video:

**Upgrade Windows 10 to Windows 11 25H2 on Unsupported Hardware (Bypass CPU & TPM Blocks)**

This lab demonstrates how a Windows 10 22H2 system can be upgraded to Windows 11 25H2 even when Windows Setup blocks the upgrade because of unsupported hardware, such as a missing TPM 2.0 device or an unsupported CPU.

The demonstration uses Microsoft-provided Windows installation media and native Windows Setup components. It does not use a modified ISO, third-party tool, registry edit, or patched installer.

> **Important:** This is an educational lab demonstration. It is not a recommendation to deploy Windows 11 on unsupported hardware.

---

## Disclaimer

Microsoft does not recommend or support installing Windows 11 on devices that do not meet the official minimum hardware requirements.

Even if this process works today, future updates, drivers, security features, performance, or system stability are not guaranteed.

Before attempting anything shown here:

- Create a complete backup.
- Verify your restore plan.
- Save your BitLocker recovery key if BitLocker is enabled.
- For virtual machines, create a checkpoint or snapshot before testing.
- Do not use this process on production, business-critical, financial, safety, or life-critical systems.

For systems you rely on daily, the recommended path is to use hardware that officially supports Windows 11.

---

## Lab Scenario

In the video, the test system is a Windows 10 Professional 22H2 virtual machine without a virtual TPM installed.

Example lab configuration:

- Windows 10 Professional 22H2
- OS Build: 19045.6466
- Hyper-V Generation 2 virtual machine
- 32 GB RAM
- 16 virtual processor cores
- 127 GB virtual disk on NVMe storage
- No virtual TPM installed
- Not enrolled in Extended Security Updates

When attempting a normal Windows 11 25H2 upgrade, Windows Setup blocks the upgrade with messages such as:

- `The processor isn't supported for this version of Windows`
- `The PC must support TPM 2.0`

---

## Official Windows 11 Requirement Areas

Windows 11 setup normally checks for requirements such as:

- Supported CPU
- TPM 2.0
- UEFI firmware
- Secure Boot capability
- Minimum memory
- Minimum storage
- Compatible graphics
- Virtual machine requirements, where applicable

This lab focuses on observing how Windows Setup behaves when those checks block an in-place upgrade.

---

## Key Concept

A normal Windows 11 setup launch may block the upgrade:

```powershell
setup.exe
