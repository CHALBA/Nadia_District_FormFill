# Nadia District FormFill

![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=flat&logo=windows)
![AutoHotkey](https://img.shields.io/badge/AutoHotkey-v2.0-334455?style=flat)
![Status](https://img.shields.io/badge/Remote%20Control-Enabled-brightgreen?style=flat)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat)

An **AutoHotkey v2.0** automation script designed to parse structured WhatsApp field-reporting messages and auto-fill Google Forms accurately for **Nadia District** operations. It includes built-in **remote ON/OFF service control** powered by GitHub.

---

## ✨ Key Features

- **Smart Non-IHB Auto-Fill (`Home`)**: Extracts Name, Phone Number, Location, Block, Associate Dealer, and Associate Retailer for Mason, Engineer, Contractor, Retailer, and Dealer entries.
- **Full IHB Form Auto-Fill (`Numpad 8`)**: Parses 28 fields including construction status, steel requirements (MT), current brand, lifting details, and multi-line remarks.
- **Instant Reset (`F9`)**: Clears clipboard/state, plays a reset tone, and reloads the active form tab (`Ctrl + R`).
- **Remote Service Toggle**: Checks an online `status.json` file before execution so the administrator can enable or disable the tool globally in seconds.
- **Intelligent Field Parsing**: Handles extra formatting characters, bullet points, hyphens, and multi-line remarks cleanly.

---

## ⌨️ Hotkeys & Controls

| Hotkey | Action | Description |
| :--- | :--- | :--- |
| `Home` | **Non-IHB Fill** | Fills Mason / Engineer / Contractor / Retailer / Dealer fields |
| `Numpad 8` | **IHB Full Fill** | Fills the complete 28-field IHB Google Form |
| `F9` | **Full Reset** | Resets script state, clears clipboard, and refreshes the page |

---

## ⚙️ Remote ON / OFF Control

This script reads the remote configuration from `status.json` before running any hotkey:

```json
{
  "enabled": true
}
