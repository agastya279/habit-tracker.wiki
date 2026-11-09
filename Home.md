# Habit Tracker Wiki

Welcome to the Habit Tracker project documentation. This project is a privacy-first habit tracker that works across multiple platforms without requiring an account or cloud sync.

## Overview

Habit Tracker helps users create routines, track daily progress, and reflect on long-term consistency. The project includes:

- A responsive, installable website
- An Android APK
- A lightweight Python desktop app

All app versions store data locally on the user’s own device, making the experience private, simple, and independent from centralized services.

---

## Project Goals

- Track daily habits without creating an account
- Keep user data private and offline by default
- Support multiple platforms with similar functionality
- Offer a simple and intuitive user experience
- Maintain lightweight, local-first storage

---

## Features

- Create custom habits or routines
- Log daily completions
- View progress over time
- Track streaks and consistency
- Responsive design for mobile and desktop
- Installable web app experience
- Local-only storage with no cloud synchronization
- Cross-platform usage across web, Android, and desktop

---

## Architecture

The project is designed as a multi-platform application with shared behavior and device-local persistence.

### 1. Website

- Runs in the browser
- Responsive and mobile-friendly
- Installable as a Progressive Web App (PWA)
- Appropriate for quick daily tracking on any device

### 2. Android APK

- Native Android distribution
- Built for mobile users who want a dedicated app experience
- Stores data on the device

### 3. Python Desktop App

- Lightweight desktop application
- Ideal for users who prefer local desktop tracking
- Works without external infrastructure

---

## User Experience

Users can:

1. Create a routine or habit
2. Add a name, category, or custom details
3. Mark the habit as completed each day
4. Review streaks and overall consistency
5. Maintain a private record of personal progress

This design emphasizes simplicity and self-tracking over social or cloud-based features.

---

## Privacy and Data Model

Habit Tracker is built with a privacy-first model:

- No login required
- No cloud sync
- No account management
- Local data only
- Data stays on the same device where it was created

This means the app works well for users who want complete ownership of their personal routine data.

### Key Privacy Principles

- User data remains on-device
- No remote storage or central database
- No account recovery dependencies
- Reduced exposure to third-party tracking or cloud services

---

## Getting Started

### Requirements

Depending on the platform you want to use:

- Modern browser for the website
- Android device or emulator for the APK
- Python environment for the desktop app
- Optional dependencies based on the app version

---

## Running the Website

1. Clone the repository
2. Open the project folder
3. Start the web app using the project’s local setup instructions
4. Open the app in a browser
5. Use the interface to create and track habits

### Recommended workflow

- Use the website for a fast, responsive experience
- Install it as a PWA for a near-app-like experience

---

## Installing the Android APK

1. Build the Android project from source
2. Install the generated APK on an Android device or emulator
3. Launch the app
4. Begin tracking habits locally

### Notes

- APK builds are intended for local, device-side use
- Data remains stored on the device and is not synchronized to the cloud

---

## Running the Python Desktop App

1. Ensure Python is installed
2. Install any required dependencies
3. Run the app entry point
4. Use the app to track daily routines

### Example setup

```bash
python --version
pip install -r requirements.txt
python app.py
```

> Adjust the command based on the actual project structure and dependency setup.

---

## Core User Flow

### Creating a Habit

- Choose a habit name
- Set a recurrence or routine pattern
- Save it locally

### Completing a Habit

- Mark the habit as complete for the current day
- Use the interface to update progress
- Continue across multiple days

### Reviewing Progress

- Check streaks
- View completed days
- Review long-term consistency

---

## Development Notes

### Technology Stack

This repository contains a mix of frontend and desktop technologies:

- HTML
- CSS
- JavaScript
- Python

The app is organized around a simple multi-platform approach rather than a single backend-driven system.

### Why this structure?

- Frontend web experience is lightweight and responsive
- Android app provides mobile-native support
- Python desktop app offers a local-first fallback experience

---

## Project Structure

A typical project layout may look similar to:

```text
habit-tracker/
├── web/
│   ├── index.html
│   ├── styles.css
│   ├── script.js
│   └── assets/
├── android/
│   ├── app/
│   ├── src/
│   └── build/
├── desktop/
│   ├── app.py
│   ├── ui/
│   └── data/
├── docs/
│   └── wiki/
├── README.md
└── LICENSE
```

> Actual structure may differ depending on the implementation.

---

## Contribution Guide

Contributions are welcome if they improve usability, reliability, or privacy.

### Good contribution ideas

- Improve habit tracking logic
- Enhance the UI for mobile responsiveness
- Fix usability issues
- Improve installation instructions
- Add accessibility improvements
- Refine local data handling

### Contribution workflow

1. Fork the repository
2. Create a feature branch
3. Make changes
4. Test locally
5. Submit a pull request with a clear explanation

---

## Roadmap

Potential future improvements include:

- Improved habit analytics
- Better reporting and trend summaries
- Data export/import options
- Enhanced desktop and Android features
- Better accessibility support
- More customization for routines

---

## FAQ

### Is this app cloud-based?

No. Habit Tracker is designed to store data locally on the device.

### Do I need an account?

No. The app works without an account.

### Can I sync data between devices?

Not by default. The project is intentionally local-first and does not include cloud sync.

### Is there a backend?

This project is designed to avoid central cloud infrastructure. Most functions are local to the app environment.

---

## Troubleshooting

### App won’t load

- Check whether required dependencies are installed
- Confirm you are running the correct environment for the selected app version
- Verify the project files are intact

### Data is not persisting

- Check local storage permissions
- Confirm the app is writing to the expected storage path
- Verify the device or environment supports the required storage mechanism

### Android build issues

- Ensure Android SDK dependencies are installed
- Verify the project configuration matches the target Android version
- Rebuild after updating dependencies

---

## Security and Privacy Summary

Habit Tracker focuses on local-first personal data handling:

- No user accounts
- No remote data store
- No cloud synchronization
- Local-only habit history
- User control over personal information

This makes the project especially suitable for users who value privacy and self-hosted data control.

---

## Conclusion

Habit Tracker is a simple, privacy-first habit tracking platform built to work across a website, Android app, and Python desktop app. It prioritizes local control, simplicity, and personal accountability without requiring accounts or cloud services.

For more information, explore the repository files and project-specific guides, and feel free to contribute improvements to the app experience.

---

## Quick Start Summary

- Website: run in the browser
- Android: install the APK
- Desktop: run the Python app locally
- Privacy: local-only, no account, no cloud sync

This project is best understood as a personal, device-local tracking tool designed for everyday routine building and habit consistency.
