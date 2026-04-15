# Weight Curve Tracker

A responsive weight tracking application for web and Android that helps users log daily weight entries, visualize progress, and understand BMI-based guidance.

## Features

- Daily weight entry logging in `kg` or `lb`
- Weight curve chart with normalized kilogram values
- BMI calculation based on saved height
- Ideal weight range based on BMI `18.5 - 24.9`
- Guidance on how much weight to lose or gain to reach the healthy range
- Edit and delete actions for saved entries
- Clean empty state when no entries have been added yet
- Android app packaging through Capacitor

## Tech Stack

- React 19
- Vite
- Capacitor Android
- Cloudflare Vite plugin

## Project Structure

- [src/App.jsx](/Users/ankita/Documents/weight-curve-tracker/src/App.jsx) - main UI and state management
- [src/lib/tracker.js](/Users/ankita/Documents/weight-curve-tracker/src/lib/tracker.js) - weight, BMI, and ideal-range calculations
- [src/components/LineChart.jsx](/Users/ankita/Documents/weight-curve-tracker/src/components/LineChart.jsx) - weight curve visualization
- [src/styles.css](/Users/ankita/Documents/weight-curve-tracker/src/styles.css) - responsive styling
- [android](/Users/ankita/Documents/weight-curve-tracker/android) - generated Android project

## Getting Started

### Prerequisites

- Node.js and npm
- Java JDK 21 recommended for Android builds
- Android SDK command-line tools for APK generation

### Install dependencies

```bash
npm install
```

### Run the web app locally

```bash
npm run dev
```

### Build the web app

```bash
npm run build
```

## Android Build

Sync the web build into the Android project:

```bash
npm run android:sync
```

Build a debug APK:

```bash
npm run android:apk
```

Expected debug APK output:

```text
android/app/build/outputs/apk/debug/app-debug.apk
```

## Release Notes

This repository currently includes a debug APK workflow for testing. A signed release APK would require your own Android signing keystore.

## Repository

GitHub repository:

[Ankita123-sys/weight-curve-tracker](https://github.com/Ankita123-sys/weight-curve-tracker)
