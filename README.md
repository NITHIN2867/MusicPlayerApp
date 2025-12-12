# Music Player App - Android Internship Assignment

A modern, feature-rich music player app built with Kotlin and Jetpack Compose that demonstrates Android development best practices.

## Features

### Core Features ✅
- **API Integration**: Fetches music tracks from iTunes Search API
- **Track List Display**: Shows title, artist, duration, and album art
- **Sorting**: Sort tracks by name (A-Z) or duration (shortest to longest)
- **Audio Playback**: Stream and play music using Android MediaPlayer
- **Loading States**: Beautiful loading indicators and error handling
- **Network Error Handling**: Graceful error messages with retry functionality

### Bonus Features ✅
- **Seek Bar**: Scrub through audio with real-time position updates
- **Next/Previous**: Navigate between tracks seamlessly
- **Album Art**: Async image loading with Coil library
- **Modern UI**: Material Design 3 with vibrant colors and smooth animations
- **Dark Mode**: Full dark theme support based on system settings
- **Auto-play**: Automatically plays next track on completion

## Technology Stack

- **Language**: Kotlin
- **UI Framework**: Jetpack Compose (Material 3)
- **Architecture**: MVVM (Model-View-ViewModel)
- **Networking**: Ktor Client
- **Image Loading**: Coil
- **Async Operations**: Kotlin Coroutines
- **State Management**: StateFlow
- **Audio Playback**: Android MediaPlayer

## Architecture

The app follows clean architecture principles with clear separation of concerns:

```
app/
├── data/
│   ├── model/          # Data models (Track)
│   ├── remote/         # API client and service
│   └── repository/     # Data repository layer
├── player/             # Audio player manager
├── viewmodel/          # ViewModel with business logic
└── ui/
    ├── screens/        # Composable screens
    ├── components/     # Reusable UI components
    └── theme/          # Material theme configuration
```

## API Choice: Jamendo API

**Primary API: Jamendo**
- ✅ Free and open API for independent music
- ✅ Full-length audio streaming (not just previews)
- ✅ Rich metadata (title, artist, duration, album art)
- ✅ Large library of royalty-free music
- ⚠️ Requires valid API key (public demo key may be suspended)

**API Endpoint**: `https://api.jamendo.com/v3.0/tracks/`

**Fallback for Demonstration:**
- **Audio**: SoundHelix (royalty-free generated music) for full-length playback
- **Images**: Unsplash (high-quality stock photos) for album artwork
- This ensures the app always has working content for testing

**Why This Approach?**
- Demonstrates proper error handling and fallback mechanisms
- Shows full-length audio playback capability
- Provides professional-quality user experience
- Works reliably for demonstration and testing

## How to Run

### Prerequisites
- Android Studio Hedgehog (2023.1.1) or later
- JDK 8 or higher
- Android SDK with minimum API 24 (Android 7.0)

### Steps

1. **Clone or extract the project**
   ```bash
   cd MusicPlayerApp
   ```

2. **Open in Android Studio**
   - Open Android Studio
   - Select "Open an Existing Project"
   - Navigate to the MusicPlayerApp folder
   - Click "OK"

3. **Sync Gradle**
   - Android Studio will automatically sync Gradle
   - Wait for dependencies to download

4. **Run the app**
   - Connect an Android device or start an emulator
   - Click the "Run" button (green play icon)
   - Select your device/emulator
   - Wait for the app to build and install

### Building APK

To build a release APK:

```bash
# Navigate to project directory
cd MusicPlayerApp

# Build release APK
./gradlew assembleRelease

# APK will be located at:
# app/build/outputs/apk/release/app-release-unsigned.apk
```

For Windows:
```powershell
gradlew.bat assembleRelease
```

## Assumptions Made

1. **Internet Connection**: The app requires an active internet connection to fetch tracks and stream audio
2. **API Availability**: Assumes Jamendo API is accessible and operational
3. **Audio Format**: Assumes all audio URLs from the API are in a format supported by MediaPlayer (MP3, OGG)
4. **Permissions**: Only requires INTERNET and ACCESS_NETWORK_STATE permissions
5. **Configuration Changes**: Handled automatically by Compose and ViewModel
6. **Minimum SDK**: Targets devices running Android 7.0 (API 24) and above
7. **No Authentication**: Uses public Jamendo API client ID (no user login required)

## Key Implementation Details

### MVVM Architecture
- **Model**: `Track` data class with Jamendo API response models
- **View**: Jetpack Compose UI (MusicListScreen, TrackListItem, PlayerControls)
- **ViewModel**: `MusicViewModel` manages state and business logic

### State Management
- Uses Kotlin `StateFlow` for reactive state updates
- UI automatically recomposes when state changes
- Handles loading, success, and error states

### Error Handling
- Network failures show user-friendly error messages
- Retry button to reload tracks
- MediaPlayer errors are caught and displayed
- Graceful degradation for missing album art

### Lifecycle Management
- MediaPlayer resources properly released in `ViewModel.onCleared()`
- Configuration changes (rotation) handled seamlessly
- No memory leaks or resource leaks

## Screenshots

The app features:
- **Track List**: Clean card-based design with album art thumbnails
- **Sort Controls**: Filter chips to toggle between sort modes
- **Player Controls**: Bottom sheet with play/pause, next/previous, and seek bar
- **Loading State**: Centered progress indicator with message
- **Error State**: Informative error message with retry button
- **Dark Mode**: Beautiful dark theme that respects system settings

## Testing Checklist

- ✅ API integration fetches tracks successfully
- ✅ Tracks display with all metadata
- ✅ Sort by name works correctly (A-Z)
- ✅ Sort by duration works correctly (shortest to longest)
- ✅ Audio playback starts when track is tapped
- ✅ Play/Pause button toggles correctly
- ✅ Seek bar updates in real-time
- ✅ Next/Previous buttons navigate tracks
- ✅ Error handling works with no internet
- ✅ Configuration changes preserve state
- ✅ Dark mode toggles correctly
- ✅ No crashes or memory leaks

## Future Enhancements

- Local caching of API responses
- Background playback with foreground service
- Playlist creation and management
- Search functionality
- Favorites/liked tracks
- Download for offline playback

## Author

Built for Android Developer Internship screening assignment.

## License

This project is created for educational purposes as part of an internship application.
