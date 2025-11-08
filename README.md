# Deep Radio

 

A modern Android radio streaming application built with **Kotlin** and **Jetpack Compose**. Deep Radio brings a clean, adaptive user experience to internet radio with real-time song metadata, custom station support, and seamless playback across all Android versions from API 26 to API 35.

 

## Features

 

### Core Playback

- Stream audio from internet radio stations with stable, uninterrupted playback

- Real-time song and artist metadata fetching

- Smart pause logic—shows only station name when paused (no stale metadata)

- Lock screen and external device integration via MediaSession

 

### User Interface

- **Jetpack Compose** native UI with adaptive layout design

- Multiple station display options: card, grid, and list layouts

- Dynamic accent colors that match station artwork palettes

- Smooth extended player panel with gradient backgrounds and adaptive shadows

- Mini player bar for quick access to playback controls

 

### Station Management

- Browse and play from a curated list of radio stations

- Filter stations by music genre (POP, ROCK, EDM, and more)

- Add custom radio stations via stream URL

- Mark favorite stations for quick access

 

### Notification & Control

- Rich media notification with playback controls

- MediaSession integration for proper lock screen controls

- Play, Pause, Next, Add to Favorites, and HD quality toggle buttons in notifications

- Marquee text support for long song titles in notification and player bar

- Foreground service for stable background playback

 

### System Integration

- **Bluetooth audio** device detection and automatic switching

- Network state monitoring with automatic reconnection

- Voice action support via Google Assistant

- Background playback compliance with modern Android requirements

- Notifications permission handling with user education dialogs

 

### Settings & Customization

- App preferences and playback options

- Version checker for tracking app updates

- Privacy policy access

- Settings screen with test toggles for development

 

### Feedback & Support

- In-app feedback system with two types: general suggestions and station reports

- Simplified feedback form with automatic email formatting

- Direct communication channel for user suggestions

 

## Technical Details

 

### Architecture

- Built with **Kotlin** and **Jetpack Compose** for modern, reactive UI

- MVVM pattern with ViewModel and Repository layers

- Service-based architecture for reliable background playback

- MediaBrowserService integration for system-level controls

 

### Compatibility

- Minimum API Level: 26 (Android 8.0)

- Target API Level: 35 (Android 15)

- Tested and verified on Android 8–16

- Full support for modern permission models and foreground service requirements

 

### Key Technologies

- **Jetpack Compose** — Modern declarative UI framework

- **MediaSession & MediaBrowserService** — System audio integration

- **Foreground Service** — Background playback with notifications

- **Bluetooth Audio Management** — Device switching and audio focus handling

- **Network Monitoring** — Automatic connection management

 

## Permissions

 

The app requires the following permissions:

- **INTERNET** — Network streaming

- **FOREGROUND_SERVICE & FOREGROUND_SERVICE_MEDIA_PLAYBACK** — Background playback

- **BLUETOOTH_CONNECT** — Bluetooth device integration

- **ACCESS_NETWORK_STATE** — Network monitoring

- **POST_NOTIFICATIONS** — Notification display

- **MODIFY_PHONE_STATE** — Audio focus management

 

## Getting Started

 

1. Clone the repository

2. Open in Android Studio

3. Build and run the application on your device or emulator

4. Grant necessary permissions when prompted

5. Browse stations, select one, and start listening

 

## Status

 

✅ **Stable Release**

- 100% feature complete

- 0 known bugs

- Full MediaSession compliance

- Smooth Compose UI with adaptive design

- Stable background playback across all supported Android versions

 

## Development History

 

For an overview of the development journey, early prototypes, and evolution of the Android and Kotlin ecosystem in this project, see [evolution.md in the DeepRadio-Android repository](https://github.com/Vados2343/DeepRadio-Android/blob/main/evolution.md).

 

## Support

 

Found a bug or have a suggestion? Use the in-app feedback system to report issues or suggest new stations.
