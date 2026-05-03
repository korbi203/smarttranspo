# Firebase + Google Sign-In + Phone Auth Setup Guide

## 🚀 Complete Production Setup for Smart Transport Flut

ter App

This guide walks you through setting up Firebase, Google Sign-In, and Phone Authentication for your Flutter app.

---

## ✅ Step 1: Firebase Project Setup

### 1.1 Create Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click **"Create a project"**
3. Enter project name: `smart-transport`
4. Enable Google Analytics (optional but recommended)
5. Click **"Create project"** and wait for initialization

### 1.2 Enable Required Services

After project creation, go to **Build** section and enable:

- **Authentication**: Click **"Authentication"** > **"Get started"** > Enable:
  - Email/Password
  - Google
  - Phone

- **Firestore Database** (optional for future use)

---

## 📱 Step 2: Android Setup

### 2.1 Register Android App in Firebase

1. In Firebase Console, click **"Your apps"** or **"Add app"**
2. Select **Android**
3. Enter:
   - **Package name**: `com.example.smarttransport`
   - **App nickname**: `Smart Transport Android`
4. Click **"Register app"**
5. **Download** `google-services.json`
6. Place it in: `android/app/google-services.json`

### 2.2 Configure Android Gradle

1. Open `android/build.gradle.kts`:

```gradle
buildscript {
    repositories {
        google()
        mavenCentral()
    }
    dependencies {
        classpath 'com.google.gms:google-services:4.4.0'
    }
}
```

2. Open `android/app/build.gradle.kts`:

```gradle
plugins {
    id 'com.android.application'
    id 'kotlin-android'
    id 'com.google.gms.google-services'  // Add this line
}

android {
    compileSdk 34  // Update to latest
    
    defaultConfig {
        minSdk 21  // Phone auth requires SDK 21+
        targetSdk 34
    }
}

dependencies {
    implementation 'com.google.firebase:firebase-auth-ktx:22.3.1'
    implementation 'com.google.android.gms:play-services-auth:20.7.0'
    implementation platform('com.google.firebase:firebase-bom:32.7.0')
}
```

### 2.3 Android Manifest Configuration

Open `android/app/src/main/AndroidManifest.xml`:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <!-- Required permissions -->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    
    <application>
        <!-- ... existing configuration ... -->
        
        <!-- Google Sign-In Configuration (auto-added by Firebase) -->
        <activity
            android:name="com.google.android.gms.auth.api.signin.internal.SignInHubActivity"
            android:theme="@android:style/Theme.Translucent.NoTitleBar"
            android:exported="false" />
    </application>
</manifest>
```

---

## 🍎 Step 3: iOS Setup

### 3.1 Register iOS App in Firebase

1. In Firebase Console, click **"Add app"**
2. Select **iOS**
3. Enter:
   - **Bundle ID**: `com.example.smartTransport`
   - **App Store ID**: (leave empty for now)
   - **Team ID**: (optional)
4. Click **"Register app"**
5. **Download** `GoogleService-Info.plist`
6. Open Xcode and add it to your project:
   - Open `ios/Runner.xcworkspace`
   - Right-click **"Runner"** folder
   - Select **"Add Files to Runner..."**
   - Select `GoogleService-Info.plist`
   - ✅ Check **"Copy items if needed"**
   - Select **"Runner"** as target

### 3.2 Update iOS Podfile

Open `ios/Podfile` and ensure:

```ruby
post_install do |installer|
  installer.pods_project.targets.each do |target|
    flutter_additional_ios_build_settings(target)
    target.build_configurations.each do |config|
      config.build_settings['GCC_PREPROCESSOR_DEFINITIONS'] ||= [
        '$(inherited)',
        'FIREBASE_CORE_VERSION_MAJOR=10',
      ]
    end
  end
end
```

### 3.3 Update iOS Info.plist

Open `ios/Runner/Info.plist` and add:

```xml
<key>CFBundleURLTypes</key>
<array>
  <dict>
    <key>CFBundleTypeRole</key>
    <string>Editor</string>
    <key>CFBundleURLSchemes</key>
    <array>
      <string>com.googleusercontent.apps.YOUR_REVERSED_CLIENT_ID</string>
    </array>
  </dict>
</array>
<key>CFBundleURLTypes</key>
<array>
  <dict>
    <key>CFBundleTypeRole</key>
    <string>Editor</string>
    <key>CFBundleURLName</key>
    <string>firebase</string>
    <key>CFBundleURLSchemes</key>
    <array>
      <string>com.googleusercontent.apps.YOUR_REVERSED_CLIENT_ID</string>
    </array>
  </dict>
</array>
```

**Get YOUR_REVERSED_CLIENT_ID from GoogleService-Info.plist:**
- Find the key `REVERSED_CLIENT_ID`
- Copy its value and paste above

---

## 🔑 Step 4: Google Sign-In Configuration

### 4.1 Get Google OAuth Credentials

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Select your Firebase project
3. Go to **"Credentials"** (in left sidebar)
4. Click **"Create Credentials"** > **"OAuth 2.0 Client IDs"**
5. Select **"Android"** or **"iOS"**

**For Android:**
- Get SHA-1 fingerprint: Run `./gradlew signingReport` in `android/` folder
- Paste SHA-1 in Google Cloud Console
- Download the updated `google-services.json`

**For iOS:**
- Get Bundle ID: `com.example.smartTransport`
- Configure in Google Cloud Console

### 4.2 Configure google_sign_in Package

The package is already configured. Just ensure your app is properly signed.

---

## ☎️ Step 5: Phone Authentication Setup

### 5.1 Enable Phone Auth in Firebase Console

1. Go to **Authentication** > **Sign-in method**
2. Click **"Phone"**
3. Toggle **"Enable"**
4. Click **"Save"**

### 5.2 Add Test Phone Numbers (Development Only)

1. In **Authentication** > **Phone**tab
2. Scroll to **"Phone numbers for testing"**
3. Click **"Add phone number"**
4. Example:
   - Phone: `+1 555-0100`
   - Code: `123456`

### 5.3 Android Phone Auth Setup

Add to `android/app/build.gradle.kts`:

```gradle
dependencies {
    implementation 'com.google.firebase:firebase-auth-ktx:22.3.1'
    implementation 'com.google.android.gms:play-services-auth-api-phone:18.0.2'
}
```

### 5.4 iOS Phone Auth Setup

Ensure `GoogleService-Info.plist` is added. Phone auth works automatically after.

---

## 🔧 Step 6: Update Firebase Credentials

### 6.1 Update `lib/firebase_options.dart`

Open `lib/firebase_options.dart` and replace placeholder values:

**For Android** (from `google-services.json`):
```dart
static const FirebaseOptions android = FirebaseOptions(
  apiKey: 'YOUR_ANDROID_API_KEY',  // From "current_key" in "api_key" array
  appId: '1:123456789012:android:abcd1234efgh5678ijkl9012',  // From "mobilesdk_app_id"
  messagingSenderId: '123456789012',  // From "project_number"
  projectId: 'your-firebase-project-id',  // From "project_id"
  storageBucket: 'your-firebase-project-id.appspot.com',
);
```

**For iOS** (from `GoogleService-Info.plist`):
```dart
static const FirebaseOptions ios = FirebaseOptions(
  apiKey: 'YOUR_iOS_API_KEY',  // From "API_KEY"
  appId: '1:123456789012:ios:zyxwvutsrqpo9876543210fe',  // From "GOOGLE_APP_ID"
  messagingSenderId: '123456789012',  // From "GCM_SENDER_ID"
  projectId: 'your-firebase-project-id',  // From "PROJECT_ID"
  storageBucket: 'your-firebase-project-id.appspot.com',  // From "STORAGE_BUCKET"
  iosBundleId: 'com.example.smartTransport',  // From "BUNDLE_ID"
);
```

---

## 🚀 Step 7: Build & Test

### 7.1 Clean and Get Dependencies

```bash
flutter clean
flutter pub get
cd android && ./gradlew clean
cd ..
```

### 7.2 Build for Android

```bash
flutter build apk --release
# or for development
flutter run -d android
```

### 7.3 Build for iOS

```bash
flutter build ios --release
# or for development
flutter run -d ios
```

### 7.4 Test Authentication Flows

**Email/Password Login:**
- Use your test email account
- Should navigate to HomeScreen

**Google Sign-In:**
- Click "Google" button
- Sign in with test Google account
- Should navigate to HomeScreen

**Phone Authentication:**
- Click "Phone" button
- Enter test phone number (from Step 5.2)
- Enter test code (from Step 5.2, default: `123456`)
- Should navigate to HomeScreen

---

## 🔍 Troubleshooting

### Issue: "Build failed for Android"

**Solution:**
1. Update `minSdk` to 21 in `android/app/build.gradle.kts`
2. Ensure `google-services.json` is in `android/app/`
3. Run `./gradlew clean && ./gradlew build`

### Issue: "GoogleSignIn fails on iOS"

**Solution:**
1. Verify `GoogleService-Info.plist` is added to Xcode project
2. Check Bundle ID matches Firebase Console
3. Verify `REVERSED_CLIENT_ID` in Info.plist

### Issue: "Phone auth not working"

**Solution:**
1. Verify phone auth is enabled in Firebase Console
2. For testing, use test phones added in Step 5.2
3. Production requires SMS delivery (costs apply)

### Issue: "SHA-1 fingerprint error on Android"

**Solution:**
```bash
cd android
./gradlew signingReport
# Copy SHA-1 from output and add to Google Cloud Console
```

---

## 📋 Checklist

- [ ] Firebase project created
- [ ] Android app registered in Firebase
- [ ] iOS app registered in Firebase
- [ ] `google-services.json` downloaded and placed in `android/app/`
- [ ] `GoogleService-Info.plist` downloaded and added to Xcode
- [ ] Android Gradle configured with Google Services plugin
- [ ] iOS Podfile updated
- [ ] Info.plist updated with URL schemes
- [ ] Google OAuth credentials created
- [ ] Phone auth enabled in Firebase Console
- [ ] Test phone numbers added
- [ ] `firebase_options.dart` updated with real credentials
- [ ] App tested on Android
- [ ] App tested on iOS
- [ ] All authentication flows working

---

## 📚 Additional Resources

- [Firebase Documentation](https://firebase.google.com/docs)
- [FlutterFire Getting Started](https://firebase.flutter.dev/docs/overview)
- [Google Sign-In Documentation](https://pub.dev/packages/google_sign_in)
- [Phone Authentication](https://firebase.google.com/docs/auth/flutter/phone-auth)

---

**Version:** 1.0  
**Last Updated:** 2026-04-13  
**Status:** Production Ready ✅
