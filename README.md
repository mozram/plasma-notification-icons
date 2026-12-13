# Plasma Notification App Icons

An Android-style notification app icon widget for **KDE Plasma 6**.

![alt text](assets/zoom.png)

## Overview

Desktop notifications are easy to miss. Many desktop environments, including Windows, macOS, and KDE Plasma, collect them behind a single system-tray icon; GNOME may indicate them with a small dot. On mobile, iOS can leave the same frustration: it is not always clear at a glance which apps have something waiting.

Android and BlackBerry offer a more glanceable approach by showing the app icon associated with each outstanding notification. This plasmoid brings that idea to KDE Plasma: it keeps the icons of apps with notifications visible in the panel, making it easier to see what was missed and decide what needs attention first. The goal is to make notifications useful again by making them easier to notice and prioritize.

## Features

* **Android-Style Panel Row:** Displays deduplicated application icons for notifications directly on your panel.
* **Custom Idle Icon:** Choose the panel icon shown when there are no notifications, or hide it completely when idle.
* **Interactive Popup:** Clicking the icon row opens a fully interactive popup matching native KDE notifications (complete with rich text, action buttons, quick reply, and Do Not Disturb controls).
* **Quick Dismissal:** Middle-click any panel icon to instantly clear that app's notifications, or click the individual close buttons in the popup.
* **Useful Tooltip:** Uses Plasma's widget tooltip to show the hovered app name and notification count, with no generic tooltip when no app icon is hovered.

## Gallery

![alt text](assets/desktop.png)

![alt text](assets/dropdown.png)

![alt text](assets/output.gif)

## Installation

### Method 1: Build and Install from Source
1. Clone the repository:
   ```bash
   git clone [https://github.com/YOUR_USERNAME/plasma-notification-icons.git](https://github.com/YOUR_USERNAME/plasma-notification-icons.git)
   cd plasma-notification-icons
   ```
2. Run `package.sh`
3. Install via `kpackagetool6 --type Plasma/Applet --install org.kde.notificationicons.plasmoid`
