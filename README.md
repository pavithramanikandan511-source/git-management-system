# WEBspyder Git Management System 🕷️

![Logo](WERspy.png)

> **Status:** ACTIVE  
> **Theme:** CyberMeka (High-Contrast Cyberpunk)  
> **Version:** 2.0

## 📋 Overview
**WEBspyder** is a high-performance, Python-based Graphical User Interface (GUI) for managing Git repositories. Built with **PyQt5** and **GitPython**, it wraps standard Git operations in a futuristic, "Hacker/Sci-Fi" aesthetic designed for developers who want speed and style.

The application features the custom **CyberMeka** theme (Neon Cyan & Green on Void Black) and provides a command-center experience for version control.

## 🚀 Features

### 🖥️ 1. Command Center
- **Real-time Scanning:** Instantly detects modified and untracked files.
- **One-Click Commit:** Stage all files and commit with a secure payload message.
- **Visual Feedback:** Color-coded status updates (Red = Offline/Error, Green = Online/Success).

### 🌿 2. Branch Control
- **Timeline Management:** View all local branches.
- **Switch:** Hot-swap between branches instantly.
- **Create/Delete:** Initialize new branches or destroy old ones with safeguard prompts.

### 📡 3. Network Uplink
- **Push & Pull:** dedicated buttons to sync with remote repositories (Origin/Master).
- **Status Logging:** Visual feedback on network transmission success or failure.

### 📜 4. Data Logs
- **History Viewer:** View the last 50 commits including Hash ID, Author, and Message.
- **Auto-Refresh:** Logs update automatically after commits.

---

## 🛠️ Prerequisites

Before running WEBspyder, ensure you have the following installed:

1.  **Python 3.x**
2.  **Git** (Installed on your system path)

### Required Libraries
Run the following command in your terminal to install the dependencies:

```bash
pip install PyQt5 GitPython
