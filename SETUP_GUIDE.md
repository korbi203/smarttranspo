# Smart Transport Platform - Flutter Setup Guide

Complete step-by-step guide to set up and run the Flutter mobile application.

## ⚙️ Prerequisites

### System Requirements
- Windows 10/11, macOS 10.15+, or Linux
- 4GB RAM minimum (8GB recommended)
- 2GB disk space
- Git installed

### Software Requirements
- Flutter SDK 3.0.0 or higher
- Dart SDK (included with Flutter)
- Android Studio (for Android development)
- Xcode (for iOS development on macOS)
- Visual Studio Code (recommended IDE)

## 📋 Step-by-Step Installation

### Step 1: Install Flutter SDK

#### On Windows
```bash
# 1. Download Flutter from https://flutter.dev/docs/get-started/install/windows
# 2. Extract to a location (e.g., C:\flutter)
# 3. Add Flutter to PATH:
#    - Right-click "This PC" → Properties
#    - Advanced system settings → Environment Variables
#    - Add C:\flutter\bin to PATH
# 4. Restart terminal/IDE

# Verify installation
flutter --version
dart --version
```

#### On macOS
```bash
# Using Homebrew (recommended)
brew install flutter

# Or manually download and extract
# Then add to PATH in ~/.zshrc or ~/.bash_profile
export PATH="$PATH:/path/to/flutter/bin"

# Verify
flutter --version
```

#### On Linux
```bash
# Download from https://flutter.dev/docs/get-started/install/linux
# Extract and add to PATH
export PATH="$PATH:~/path/to/flutter/bin"

# Verify
flutter --version
```

### Step 2: Set Up Development Environment

```bash
# Run doctor to check setup
flutter doctor

# Install missing dependencies
# Follow the flutter doctor instructions

# For Android development
flutter doctor --android-licenses  # Accept all licenses

# For iOS development (macOS only)
cd ios
pod install
cd ..
```

### Step 3: Install IDE Extensions

**Visual Studio Code**:
1. Open Extensions (Ctrl+Shift+X / Cmd+Shift+X)
2. Install "Flutter" extension by Dart Code
3. Install "Dart" extension (automatically included)

**Android Studio**:
1. Plugins → Marketplace
2. Search "Flutter"
3. Install "Flutter" plugin (Dart plugin included)

### Step 4: Create/Clone Project

```bash
# Navigate to Smart Transport project
cd c:\Users\HP\Desktop\PPG\SmartTransport\mobile

# Or initialize a new project (skip if already exists)
flutter create .
```

### Step 5: Install Project Dependencies

```bash
# Get all dependencies
flutter pub get

# Update dependencies (optional)
flutter pub upgrade

# Check for issues
flutter analyze
```

## 🚀 Running the Application

### Option 1: Run on Emulator (Android)

#### Setup Emulator
```bash
# List available emulators
flutter emulators

# Create new emulator (if needed)
flutter emulators --create --name Pixel5

# Launch emulator
flutter emulators --launch Pixel5

# Wait for emulator to fully boot (1-2 minutes)
```

#### Run App
```bash
# Run in debug mode
flutter run

# Run with specific device
flutter run -d emulator-5554

# Run in verbose mode (for debugging)
flutter run -v
```

### Option 2: Run on Physical Device (Android)

#### Setup Device
```bash
# Enable Developer Mode
# - Settings → About Phone → Tap Build Number 7 times
# - Settings → Developer Options → Enable USB Debugging

# Connect device via USB
# Allow USB Debugging prompts on device

# Verify connection
flutter devices

# Should see: emulator/device name
```

#### Run App
```bash
flutter run
```

### Option 3: Run on iOS (macOS)

#### Setup
```bash
# Install pods
cd ios
pod install
cd ..

# Build and run on simulator
flutter run
```

#### Run on Device
```bash
# Open Xcode
open ios/Runner.xcworkspace

# Select device at top
# Configure signing in Xcode
# Build and run (Cmd+R)
```

### Option 4: Run Web (Development)

```bash
# Enable web support
flutter config --enable-web

# Run on web
flutter run -d chrome

# Or specify port
flutter run -d chrome --web-port 5000
```

## 🔧 Configuration

### Update Backend URL

**File**: `lib/utils/constants.dart`

```dart
class ApiEndpoints {
  static const String baseUrl = 'http://YOUR_SERVER:8000/api';
  static const String authLogin = '$baseUrl/auth/login/';
  static const String authRegister = '$baseUrl/auth/register/';
  // ... other endpoints
}
```

### Customize Branding

**Colors**: `lib/utils/constants.dart` → `AppColors` class
**Fonts**: Update in `pubspec.yaml`
**API Endpoints**: Update in `ApiEndpoints` class

## 📦 Build for Production

### Android Release Build

```bash
# Build APK (installable)
flutter build apk --release

# Output: build/app/outputs/apk/release/app-release.apk

# Build App Bundle (for Play Store)
flutter build appbundle --release

# Output: build/app/outputs/bundle/release/app-release.aab
```

### iOS Release Build

```bash
# Build iOS app
flutter build ios --release

# Open in Xcode for distribution
open ios/Runner.xcworkspace

# Archive and submit to App Store
```

### Web Release Build

```bash
flutter build web --release

# Output: build/web/
# Deploy contents to web server
```

## 🛠️ Development Workflow

### Hot Reload
```bash
# Make code changes, then press 'r' in terminal
r       # Hot reload
R       # Hot restart
q       # Quit
```

### Debugging

#### Print Debugging
```dart
print('Debug message here');
debugPrint('Flutter debug message');
```

#### UI Debugging
```bash
flutter run
# Then press:
# 'd' - Detach debugger
# 'i' - Toggle widget inspector
# 'p' - Toggle debug painting
```

#### Dart DevTools
```bash
flutter pub global activate devtools
flutter pub global run devtools

# Then run app with:
flutter run --observatory-port=XXXX
```

## 📱 Device Configuration

### Android Device Settings

**Target Android API**: 34 (Android 14)
**Minimum Android API**: 21 (Android 5.0)

Edit `android/app/build.gradle`:
```gradle
android {
    compileSdk 34
    
    defaultConfig {
        minSdkVersion 21
        targetSdkVersion 34
    }
}
```

### iOS Device Settings

**Target iOS**: iOS 11.0+
**Swift Version**: 5.0+

Edit `ios/Podfile`:
```ruby
target 'Runner' do
  platform :ios, '11.0'
end
```

## 🧪 Testing

### Run Unit Tests
```bash
flutter test

# Run specific test file
flutter test test/utils/validators_test.dart

# Run with coverage
flutter test --coverage
```

### Run Widget Tests
```bash
flutter test test/widgets/
```

### Run Integration Tests
```bash
flutter test integration_test/
```

## 📊 Project Structure Verification

After setup, verify structure:

```bash
mobile/
├── android/          # Android specific code
├── ios/              # iOS specific code
├── lib/
│   ├── main.dart
│   ├── screens/
│   ├── widgets/
│   └── utils/
├── test/             # Unit tests
├── pubspec.yaml
└── README.md
```

## ⚠️ Troubleshooting

### Issue: "Flutter command not found"
```bash
# Verify Flutter installation
flutter doctor

# Add to PATH if needed
export PATH="$PATH:/path/to/flutter/bin"
```

### Issue: "Gradle build failed"
```bash
# Clean and rebuild
flutter clean
flutter pub get
flutter run
```

### Issue: "Kotlin compilation error"
```bash
# Update build.gradle
# File: android/build.gradle
ext.kotlin_version = '1.7.20'
```

### Issue: "Pod install error" (iOS)
```bash
cd ios
rm Podfile.lock
pod deintegrate
pod install
cd ..
flutter run
```

### Issue: "Device not found"
```bash
# Check connected devices
flutter devices

# If empty, restart adb (Android)
adb kill-server
adb start-server

# Or disconnect/reconnect device
```

### Issue: "Not enough disk space"
```bash
# Check disk usage
flutter clean          # ~500MB freed
flutter pub cache clean  # ~100MB freed
```

### Issue: "Certificate/SDK issues"
```bash
# Accept Android licenses
flutter doctor --android-licenses

# Update Java/Gradle
flutter doctor -v  # Check for outdated components
```

## ✅ Verification Checklist

After setup, verify:

- [ ] `flutter --version` outputs 3.0.0+
- [ ] `flutter doctor` shows all green (or expected colors)
- [ ] Can run on emulator/device
- [ ] Hot reload works (press 'r')
- [ ] No console errors on startup
- [ ] Login screen displays correctly
- [ ] Form inputs accept text
- [ ] Buttons respond to taps
- [ ] Navigation works (sign up link)

## 🔄 Update Dependencies

```bash
# Check outdated packages
flutter pub outdated

# Update all packages
flutter pub upgrade

# Update specific package
flutter pub upgrade package_name

# Get specific version
flutter pub add package_name:version_number
```

## 📞 Quick Reference Commands

```bash
# Check setup
flutter doctor

# Get dependencies
flutter pub get

# Run app
flutter run

# Hot reload
r (in terminal while running)

# Build APK
flutter build apk --release

# Clean project
flutter clean

# Analyze code
flutter analyze

# Format code
flutter format lib/

# Run tests
flutter test

# Get app size
flutter build appbundle --release
ls -lh build/app/outputs/bundle/release/
```

## 🎯 Next Steps

1. **Verify Installation**: Run `flutter doctor` and resolve any issues
2. **Run App**: `flutter run` on emulator/device
3. **Test UI**: Navigate through login/signup screens
4. **Connect Backend**: Update API endpoints in `constants.dart`
5. **Implement API Calls**: Add HTTP calls in screen files
6. **Add Navigation**: Implement routes to home screen
7. **Deploy**: Build and submit to app stores

## 📚 Additional Resources

- **Flutter Documentation**: https://flutter.dev/docs
- **Dart Documentation**: https://dart.dev/guides
- **Flutter Youtube Channel**: https://www.youtube.com/flutterdev
- **Stack Overflow**: Tag with `flutter` or `dart`
- **GitHub Issues**: flutter/flutter repository

## 🆘 Getting Help

If you encounter issues:

1. Check Flutter documentation
2. Run `flutter doctor -v` for detailed diagnostics
3. Search Flutter issues on GitHub
4. Ask on Stack Overflow with `[flutter]` tag
5. Check ARCHITECTURE.md for design decisions

---

**All set!** You're ready to develop. Start by running `flutter run` and exploring the app! 🚀
