# Google Lens Clone - Android App

A student-friendly Android app that mimics Google Lens functionality using camera capture, ML Kit labeling, image upload, and SerpAPI (Google Lens/Shopping) search.

## Features
- 📷 Camera capture using Android Intent (no complex camera implementation)
- 🔍 Similar image search via SerpAPI (Google Lens/Shopping)
- ☁️ Image upload to imgbb to obtain a public URL
- 🛍️ Direct redirect to Google Shopping for product results
- 🔑 API keys required: SerpAPI and imgbb
- 📱 Minimum Android 5.0 (API 21) support

## Quick Setup (5 minutes)

### Prerequisites
- Android Studio Narwhal 2025.1.3+ 
- JDK 21 LTS installed
- Android device with camera (emulator camera may not work reliably)

### Steps
1. **Open Project**
   - Extract this ZIP file
   - Open Android Studio
   - Select "Open an existing Android Studio project"
   - Navigate to the extracted `GoogleLensClone` folder

2. **Sync Project**
   - Android Studio will automatically sync Gradle
   - If prompted, install missing SDK components
   - Wait for indexing to complete

3. **Enable Device Testing**
   - On your Android device: Settings → About Phone → Tap "Build Number" 7 times
   - Go back to Settings → Developer Options → Enable "USB Debugging"
   - Connect device via USB and authorize computer

4. **Run App**
   - Select your device from the device dropdown
   - Click the green "Run" button or press Shift+F10
   - Grant camera permission when prompted

## How It Works

1. **Camera Capture**: Uses Android's built-in camera Intent (no custom camera code)
2. **Image Processing**: Compresses and resizes images for upload
3. **Search API**: Queries SerpAPI (Google Lens or Google Shopping) with image URL/text
4. **Results Display**: Shows product matches and redirects to Google Shopping

## Project Structure

```
app/src/main/java/com/student/googlelensclone/
├── MainActivity.java       # Main entry point
├── CameraActivity.java     # Camera capture logic
├── ResultsActivity.java    # Search results display
├── SerpApiService.java     # SerpAPI integration (Google Lens/Shopping)
├── ImageUploader.java      # Uploads image to imgbb and returns URL
├── ImageProcessor.java     # Image compression utilities  
└── ErrorHandler.java       # Error handling and logging
```

## Key Components

### Camera Implementation
- Uses `MediaStore.ACTION_IMAGE_CAPTURE` Intent
- File provider for secure image storage
- Automatic permission handling

### Image Search
- SerpAPI (Google Lens/Shopping) for search results
- imgbb for temporary image hosting (converts captured file to URL)
- Requires API keys for both services (configure in code)

### Error Handling
- Network timeout handling
- Permission denial scenarios
- Image processing failures
- Comprehensive logging for debugging

## Troubleshooting

### Common Issues

**"No camera app found"**
- Install a camera app from Google Play Store
- Test camera app works independently

**"Image capture failed"**
- Check storage permissions
- Ensure device has available storage space
- Try restarting the app

**"Network error"**
- Check internet connection
- Disable VPN if active
- Try switching between WiFi and mobile data

**"No search results"**
- SerpAPI may be temporarily unavailable or quota may be exceeded
- Try again after a few minutes
- Check Logcat for detailed error messages

### Debugging with Logcat

1. Open Android Studio → View → Tool Windows → Logcat
2. Filter by app: `com.student.googlelensclone`  
3. Filter by tags: `CameraActivity`, `SerpApiService`, `ImageProcessor`
4. Look for ERROR level messages for critical issues

## Customization

### Change Search Provider
Edit `SerpApiService.java` to use a different search provider or engine:
- Bing Visual Search (requires Azure account)
- Google Custom Search (100 free queries/day)
- TinEye API (limited free tier)

### Modify UI
- Edit layout files in `app/src/main/res/layout/`
- Update colors in `app/src/main/res/values/colors.xml`
- Change strings in `app/src/main/res/values/strings.xml`

### Add Features
- Image gallery selection
- Offline image recognition with ML Kit
- Advanced image filters
- Product price comparison

## Build Variants

### Debug Build (Development)
```bash
./gradlew assembleDebug
```
Output: `app/build/outputs/apk/debug/app-debug.apk`

### Release Build (Distribution)  
```bash
./gradlew assembleRelease
```
Output: `app/build/outputs/apk/release/app-release-unsigned.apk`

## Technical Specifications

- **Target SDK**: Android 15 (API 35) - Google Play requirement
- **Compile SDK**: Android 16 (API 36) - Latest available
- **Min SDK**: Android 5.0 (API 21) - CameraX compatibility
- **Language**: Java 21 LTS
- **Dependencies**: OkHttp, Gson, ML Kit, AppCompat, Material Design

## Cost & Keys

- SerpAPI: API key required; costs depend on plan/quota.
- imgbb: API key required; may offer free tiers subject to limits.
- Android development tools: free.
- Google Play Developer Account: $25 one-time (optional for publishing).

## Learning Objectives

This project demonstrates:
- Android camera integration patterns
- HTTP API consumption with OkHttp
- JSON parsing and error handling
- File provider usage for security
- Material Design UI implementation
- Background thread management
- Permission handling best practices

## Next Steps

1. **Test thoroughly** on multiple Android devices
2. **Add unit tests** for core functionality
3. **Implement ML Kit** for offline image analysis
4. **Create app icon** and play store graphics
5. **Add crash reporting** with Firebase Crashlytics
6. **Optimize performance** with ProGuard

## Block Diagram

Text-only architecture flow:

```
[MainActivity]
   - UI: "📷 START CAMERA" button
   - Navigates to Camera

        |
        v

[CameraActivity]
   - Shows capture UI
   - Prepares temp file via FileProvider
   - Launches camera Intent

        |
        v

[Android Camera Intent]
   - Captures photo
   - Returns image URI to app

        |
        v

[FileProvider]
   - Grants secure URI for image file
   - Paths in res/xml/provider_paths.xml

        |
        v

[ImageProcessor]
   - Compresses/resizes bitmap
   - Prepares upload-friendly payload

        |
        v

[SerpApiService (OkHttp)]
   - Queries SerpAPI (Google Lens/Shopping)
   - Receives and parses JSON results

        |
        v

[Result Parsing]
   - Extracts product/title/links
   - Maps to list items

        |
        v

[ResultsActivity]
   - Displays list in ListView
   - Tap opens Google Shopping
```

Key files: `MainActivity.java`, `CameraActivity.java`, `ResultsActivity.java`, `SerpApiService.java`, `ImageUploader.java`, `ImageProcessor.java`, `res/xml/provider_paths.xml`.

## Configuration

Set API keys directly in code (for quick testing), or externalize them for production:
- `app/src/main/java/com/student/googlelensclone/SerpApiService.java`: set `API_KEY`.
- `app/src/main/java/com/student/googlelensclone/ImageUploader.java`: set `IMGBB_API_KEY`.

Note: Hardcoding keys is not recommended for production. Consider using BuildConfig fields or secure storage.


## Support

- Check `ErrorHandler.java` for comprehensive error messages
- Use Logcat filtering for debugging
- Review Android documentation for camera and permissions
- Test on real devices (emulator camera limitations)

## License

This project is created for educational purposes. Feel free to modify and distribute.

---

**Happy Coding! 🚀**

*Built for students learning Android development with focus on simplicity and zero costs.*