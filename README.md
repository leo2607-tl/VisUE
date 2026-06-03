# VisUE

VisUE is a mobile application designed to support visual assistance by allowing users to select or capture an image, send it to a remote API, and receive both a text description and an audio file.

## Overview

The application helps users understand image content through automatically generated captions and audio playback. The main goal is to provide a lightweight, accessible, and easy-to-use mobile experience.

## Features

- Select an image from the device library.
- Capture an image using the camera.
- Send the image to the `image2speech` API.
- Receive a text caption describing the image.
- Receive an audio file generated from the caption.
- Display the selected image together with its description.
- Save the audio file locally for playback when needed.

## Tech Stack

- Expo
- React Native
- Expo Router
- expo-image-picker
- expo-av
- expo-file-system
- twrnc

## Project Structure

```text
app/
├── index.tsx           # Landing page
├── (tabs)/
│   └── home.tsx        # Main image-to-speech workflow
assets/                 # Images, fonts, icons, and splash resources
constant/
└── Colors.ts           # Shared color definitions
package.json            # Scripts and dependencies
```

## Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Start the development server

```bash
npx expo start
```

### 3. Run on a platform

The project can be launched on:

- Android
- iOS
- Web
- Expo Go

## Available Scripts

```bash
npm run start
npm run android
npm run ios
npm run web
npm run lint
```

## API

The application currently uses the following remote endpoint:

```text
https://api.siu.edu.vn/retrieval_system_10/image2speech
```

## Notes

- Images are converted before being sent to the remote service.
- Audio files can be stored locally for playback.
- The main processing flow depends on the availability of the remote API.

## Expo Go Compatibility

If an Expo SDK mismatch error appears, the installed Expo Go version does not match the SDK version used by the project.

Example:

- The installed Expo Go version supports SDK 54.
- The project currently uses SDK 52.

To resolve this issue, use one of the following options:

1. Upgrade the project to a newer Expo SDK version.
2. Install a compatible Expo Go version for the SDK currently used by the project.

## Future Improvements

- Add built-in text-to-speech support.
- Improve loading and error handling.
- Add settings and usage history.
- Support more accessibility-focused interaction patterns.

## Goal

VisUE focuses on delivering a lightweight and accessible mobile experience for image description with audio feedback.
