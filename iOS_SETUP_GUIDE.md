# iOS Firebase Configuration Guide

## 📱 Complete iOS Setup for Firebase + Google Sign-In + Phone Auth

This guide provides step-by-step instructions for configuring iOS with Firebase.

---

## ✅ Step 1: Add GoogleService-Info.plist to Xcode

### 1.1 Download GoogleService-Info.plist

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Select your project
3. Click **"Project Settings"** (gear icon)
4. Go to **"Your apps"** tab
5. Select **iOS** app
6. Click **"Download GoogleService-Info.plist"**

### 1.2 Add to Xcode

1. Open `ios/Runner.xcworkspace` (NOT Runner.xcodeproj)
2. Right-click **"Runner"** folder in Xcode
3. Click **"Add Files to 'Runner'..."**
4. Select `GoogleService-Info.plist` from your Downloads
5. ✅ Check **"Copy items if needed"**
6. Select **"Runner"** as the target
7. Click **"Add"**

---

## 🔧 Step 2: Update Info.plist

### 2.1 Edit `ios/Runner/Info.plist`

Add the following URL scheme configuration (required for Google Sign-In):

```xml
<key>CFBundleURLTypes</key>
<array>
  <dict>
    <key>CFBundleTypeRole</key>
    <string>Editor</string>
    <key>CFBundleURLName</key>
    <string>google</string>
    <key>CFBundleURLSchemes</key>
    <array>
      <string>com.googleusercontent.apps.YOUR_REVERSED_CLIENT_ID</string>
    </array>
  </dict>
</array>
<!-- For Firebase deep linking (optional) -->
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

### 2.2 Get YOUR_REVERSED_CLIENT_ID

1. Open `GoogleService-Info.plist` in a text editor
2. Find the key: `REVERSED_CLIENT_ID`
3. Copy its value (example: `com.googleusercontent.apps.123456789012-abcdefghijklmnopqrstuvwxyz12345.apps.googleusercontent.com`)
4. Replace `YOUR_REVERSED_CLIENT_ID` above with this value

---

## 📦 Step 3: Update Podfile

### 3.1 Edit `ios/Podfile`

Ensure the `post_install` block includes Firebase configuration:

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

### 3.2 Run Pod Install

```bash
cd ios
pod repo update
pod install
cd ..
```

---

## 🍎 Step 4: Update Deployment Settings

### 4.1 Minimum iOS Version

Open `ios/Podfile` and ensure minimum version is 11.0:

```ruby
platform :ios, '11.0'
```

### 4.2 Build Settings

In Xcode:
1. Select **Runner** project
2. Go to **Build Settings**
3. Search for **"iOS Deployment Target"**
4. Set to **11.0** or higher

---

## 🔐 Step 5: Configure Signing Certificate

### 5.1 Automatic Signing (Recommended for Development)

1. Select **Runner** project in Xcode
2. Go to **"Signing & Capabilities"** tab
3. Check **"Automatically manage signing"**
4. Select your **"Team"**

### 5.2 Manual Signing (For Production)

1. Uncheck **"Automatically manage signing"**
2. Select your signing certificate from **"Signing Certificate"**
3. Select your provisioning profile from **"Provisioning Profile"**

---

## 🌐 Step 6: Configure Google Sign-In for iOS

### 6.1 Add Custom URL Scheme

Already done in **Step 2** (Info.plist configuration).

### 6.2 Whitelist Google App

In Xcode, go to **Runner** > **Info** > **LSApplicationQueriesSchemes**

Add these schemes:
- `googleplus`
- `googlechrome`
- `googlechromes`
- `googlemap`

Or add to `Info.plist`:

```xml
<key>LSApplicationQueriesSchemes</key>
<array>
  <string>fb</string>
  <string>fbapi</string>
  <string>fbauth2</string>
  <string>fbshare</string>
  <string>fbapi20130352</string>
  <string>fbapi20100322</string>
  <string>fbapi20110322</string>
  <string>fbapi20100101</string>
  <string>fbapi20130418</string>
  <string>googleplus</string>
  <string>googlechrome</string>
  <string>googlechromes</string>
  <string>googlemap</string>
</array>
```

---

## ☎️ Step 7: Phone Authentication Setup

Phone authentication on iOS works automatically once Firebase is configured. No additional setup needed!

---

## 🧪 Step 8: Test on iOS Simulator

```bash
flutter run -d ios
```

Or test with physical device:

```bash
flutter run
# Select iOS device when prompted
```

---

## ✅ iOS Checklist

- [ ] `GoogleService-Info.plist` downloaded
- [ ] `GoogleService-Info.plist` added to Xcode project
- [ ] `REVERSED_CLIENT_ID` added to `Info.plist`
- [ ] URL schemes configured in `Info.plist`
- [ ] `Podfile` updated with Firebase configuration
- [ ] `pod install` completed successfully
- [ ] Minimum iOS deployment target is 11.0
- [ ] Signing certificate configured
- [ ] App builds successfully for iOS
- [ ] Google Sign-In works on simulator/device
- [ ] Phone authentication works on device (SMS requires real device)

---

## 🔍 Troubleshooting

### Issue: "Pod install fails"

**Solution:**
```bash
cd ios
rm -rf Pods
rm Podfile.lock
pod repo update
pod install
cd ..
```

### Issue: "GoogleService-Info.plist not found"

**Solution:**
1. Verify file is in Xcode project navigator
2. Check **Build Phases** > **Copy Bundle Resources**
3. Ensure **GoogleService-Info.plist** is listed there
4. If not, click **+** and add it

### Issue: "Google Sign-In dialog doesn't appear"

**Solution:**
1. Verify `REVERSED_CLIENT_ID` is correctly set in `Info.plist`
2. Check that URL scheme is properly configured
3. Ensure Xcode build succeeds without errors

### Issue: "Invalid Bundle ID"

**Solution:**
1. Check `ios/Runner/Info.plist` for `CFBundleIdentifier`
2. Verify it matches the iOS app Bundle ID in Firebase Console
3. Rebuild: `flutter clean && flutter run -d ios`

---

## 📚 Additional Resources

- [Firebase iOS Documentation](https://firebase.google.com/docs/ios/setup)
- [Google Sign-In for iOS](https://pub.dev/packages/google_sign_in)
- [FlutterFire iOS Guide](https://firebase.flutter.dev/docs/overview)

---

**Version:** 1.0  
**Last Updated:** 2026-04-13  
**Status:** Production Ready ✅
