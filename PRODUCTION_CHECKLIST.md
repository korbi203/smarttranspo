# 🚀 Production-Ready Firebase Setup - Complete Checklist

## Quick Start Timeline

**Estimated Time:** 30-45 minutes per platform

---

## 📋 Pre-Setup Checklist

- [ ] Firebase account created (https://console.firebase.google.com/)
- [ ] New Firebase project created (`smart-transport`)
- [ ] Flutter project ready in VS Code
- [ ] All dependencies installed (`flutter pub get`)

---

## 🔥 Phase 1: Firebase Project Configuration (5-10 min)

### Create Firebase Project
1. [ ] Go to [Firebase Console](https://console.firebase.google.com/)
2. [ ] Click **"Create a project"**
3. [ ] Project name: `smart-transport`
4. [ ] Enable Google Analytics (optional)
5. [ ] Finish project creation

### Enable Firebase Services
1. [ ] Go to **Build > Authentication**
2. [ ] Click **"Get started"**
3. [ ] Enable these sign-in methods:
   - [ ] Email/Password
   - [ ] Google
   - [ ] Phone

4. [ ] Go to **Build > Firestore Database** (optional)
5. [ ] Start in test mode

---

## 📱 Phase 2: Android Setup (10-15 min)

### 2.1 Register Android App
1. [ ] In Firebase Console, click **"Add app"**
2. [ ] Select **Android**
3. [ ] Package name: `com.example.smarttransport.smart_transport`
4. [ ] App nickname: `Smart Transport Android`
5. [ ] Click **"Register app"**
6. [ ] **Download `google-services.json`**
7. [ ] Place in: `android/app/google-services.json`

### 2.2 Configure Gradle Files
1. [ ] Open `android/build.gradle.kts`
2. [ ] Add Google Services plugin:
   ```kotlin
   plugins {
       id("com.google.gms.google-services") version "4.4.0" apply false
   }
   ```

3. [ ] Open `android/app/build.gradle.kts`
4. [ ] Add plugin:
   ```kotlin
   id("com.google.gms.google-services")
   ```

5. [ ] Set minSdk to 21:
   ```kotlin
   minSdk = 21
   ```

6. [ ] Add dependencies:
   ```kotlin
   dependencies {
       implementation(platform("com.google.firebase:firebase-bom:32.7.0"))
       implementation("com.google.firebase:firebase-auth-ktx")
       implementation("com.google.firebase:firebase-core-ktx")
       implementation("com.google.android.gms:play-services-auth:20.7.0")
   }
   ```

### 2.3 Update AndroidManifest.xml
1. [ ] Open `android/app/src/main/AndroidManifest.xml`
2. [ ] Add permissions:
   ```xml
   <uses-permission android:name="android.permission.INTERNET" />
   <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
   ```

3. [ ] Add Google Sign-In activity (inside `<application>`):
   ```xml
   <activity
       android:name="com.google.android.gms.auth.api.signin.internal.SignInHubActivity"
       android:theme="@android:style/Theme.Translucent.NoTitleBar"
       android:exported="false" />
   ```

### 2.4 Get SHA-1 Fingerprint
1. [ ] Open terminal in `android/` folder
2. [ ] Run: `./gradlew signingReport`
3. [ ] Copy SHA-1 from output
4. [ ] Go to Firebase Console > Project Settings > Your app (Android)
5. [ ] Paste SHA-1 in SHA certificate fingerprints
6. [ ] Click **Save**
7. [ ] Download updated `google-services.json`

---

## 🍎 Phase 3: iOS Setup (10-15 min)

### 3.1 Register iOS App
1. [ ] In Firebase Console, click **"Add app"**
2. [ ] Select **iOS**
3. [ ] Bundle ID: `com.example.smartTransport`
4. [ ] App nickname: `Smart Transport iOS`
5. [ ] Click **"Register app"**
6. [ ] **Download `GoogleService-Info.plist`**

### 3.2 Add GoogleService-Info.plist to Xcode
1. [ ] Open `ios/Runner.xcworkspace` (NOT .xcodeproj)
2. [ ] Right-click "Runner" folder
3. [ ] Click **"Add Files to 'Runner'..."**
4. [ ] Select `GoogleService-Info.plist`
5. [ ] ✅ Check **"Copy items if needed"**
6. [ ] Select **"Runner"** as target
7. [ ] Click **"Add"**

### 3.3 Update Info.plist
1. [ ] Open `ios/Runner/Info.plist`
2. [ ] Find `REVERSED_CLIENT_ID` in `GoogleService-Info.plist`
3. [ ] Add URL scheme to Info.plist:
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
   ```

4. [ ] Replace `YOUR_REVERSED_CLIENT_ID` with actual value from `GoogleService-Info.plist`

### 3.4 Update Podfile
1. [ ] Open `ios/Podfile`
2. [ ] Set minimum platform version:
   ```ruby
   platform :ios, '11.0'
   ```

3. [ ] Ensure `post_install` block exists:
   ```ruby
   post_install do |installer|
     installer.pods_project.targets.each do |target|
       flutter_additional_ios_build_settings(target)
     end
   end
   ```

4. [ ] Run pod install:
   ```bash
   cd ios && pod install && cd ..
   ```

---

## 🔑 Phase 4: Google Sign-In Configuration (5-10 min)

### 4.1 Create OAuth Credentials
1. [ ] Go to [Google Cloud Console](https://console.cloud.google.com/)
2. [ ] Select your project
3. [ ] Go to **Credentials** (left sidebar)
4. [ ] Click **"Create Credentials"** > **"OAuth 2.0 Client IDs"**
5. [ ] For **Android**:
   - [ ] Select "Android"
   - [ ] Package name: `com.example.smarttransport.smart_transport`
   - [ ] SHA-1: (from Phase 2.4)
   - [ ] Click "Create"
   - [ ] Download updated `google-services.json`

6. [ ] For **iOS**:
   - [ ] Select "iOS"
   - [ ] Bundle ID: `com.example.smartTransport`
   - [ ] Click "Create"

---

## ☎️ Phase 5: Phone Authentication (5 min)

### 5.1 Enable Phone Auth
1. [ ] Go to Firebase Console > **Authentication**
2. [ ] Click **"Phone"** tab
3. [ ] Toggle **"Enable"**
4. [ ] Click **"Save"**

### 5.2 Add Test Phone Numbers (Development)
1. [ ] Scroll to **"Phone numbers for testing"**
2. [ ] Click **"Add phone number"**
3. [ ] Add test numbers:
   - [ ] Phone: `+1 555-0100`
   - [ ] Code: `123456`
   - [ ] Phone: `+1 555-0101`
   - [ ] Code: `123456`

---

## 🔐 Phase 6: Firebase Credentials Update (5 min)

### 6.1 Update firebase_options.dart

Open `lib/firebase_options.dart` and update:

**For Android** (from `google-services.json`):

Find "api_key" array and look for entry with "current_key":
- Copy "api_key" value into `apiKey` field
- Find "client_info" > "mobilesdk_app_id" and copy to `appId`
- Find "project_number" and copy to `messagingSenderId`
- Find "project_id" and copy to `projectId`
- Construct storageBucket as: `{projectId}.appspot.com`

**Example:**
```dart
static const FirebaseOptions android = FirebaseOptions(
  apiKey: 'AIzaSyDo-ZLJqWYq3KXPjbQzHLh6o-xR8O3mZ8I',
  appId: '1:123456789012:android:abcd1234efgh5678ijkl9012',
  messagingSenderId: '123456789012',
  projectId: 'smart-transport-demo',
  storageBucket: 'smart-transport-demo.appspot.com',
);
```

**For iOS** (from `GoogleService-Info.plist`):

- Copy "API_KEY" to `apiKey`
- Copy "GOOGLE_APP_ID" to `appId`
- Copy "GCM_SENDER_ID" to `messagingSenderId`
- Copy "PROJECT_ID" to `projectId`
- Copy "STORAGE_BUCKET" to `storageBucket`
- Copy "BUNDLE_ID" to `iosBundleId`

**Example:**
```dart
static const FirebaseOptions ios = FirebaseOptions(
  apiKey: 'AIzaSyCT2ZW8r7JfXZmL-7qQ5J2V7c9Z0c7P8q9Q',
  appId: '1:123456789012:ios:zyxwvutsrqpo9876543210fe',
  messagingSenderId: '123456789012',
  projectId: 'smart-transport-demo',
  storageBucket: 'smart-transport-demo.appspot.com',
  iosBundleId: 'com.example.smartTransport',
);
```

---

## ✅ Phase 7: Testing & Verification (10 min)

### 7.1 Clean and Rebuild

```bash
flutter clean
flutter pub get
flutter pub get --no-offline
```

### 7.2 Android Testing

```bash
flutter run -d android
# or
flutter build apk --release
```

Test these flows:
- [ ] Email/Password login
- [ ] Google Sign-In
- [ ] Phone authentication with test number

### 7.3 iOS Testing

```bash
flutter run -d ios
# or on:
flutter build ios --release
```

Test these flows:
- [ ] Email/Password login
- [ ] Google Sign-In
- [ ] Phone authentication (requires physical device)

---

## 🐛 Common Issues & Fixes

| Issue | Solution |
|-------|----------|
| "Build failed: google-services plugin not found" | Update `android/build.gradle.kts` with Google Services plugin |
| "minSdk too low for phone auth" | Set `minSdk = 21` in `android/app/build.gradle.kts` |
| "GoogleService-Info.plist missing" | Add to Xcode project and **Copy Bundle Resources** build phase |
| "Invalid Bundle ID" | Update `ios/Runner/Info.plist` `CFBundleIdentifier` |
| "Pod install fails" | Run `pod repo update && pod install` |
| "Google Sign-In fails" | Verify `REVERSED_CLIENT_ID` in iOS Info.plist |
| "Phone OTP not working" | Add test phone numbers in Firebase Console |
| "SHA-1 fingerprint errors" | Run `./gradlew signingReport` in `android/` folder |

---

## 📚 Reference Files

| File | Purpose | Status |
|------|---------|--------|
| `lib/firebase_options.dart` | Firebase configuration | ✅ Ready |
| `lib/screens/login_screen.dart` | Email/Password + Google Sign-In | ✅ Ready |
| `lib/screens/phone_auth_screen.dart` | Phone OTP authentication | ✅ Ready |
| `lib/main.dart` | Firebase initialization | ✅ Ready |
| `android/app/google-services.json` | Android Firebase config | ⏳ Need to add |
| `ios/Runner/GoogleService-Info.plist` | iOS Firebase config | ⏳ Need to add |
| `FIREBASE_SETUP_GUIDE.md` | Detailed setup guide | ✅ Ready |
| `iOS_SETUP_GUIDE.md` | iOS-specific guide | ✅ Ready |

---

## 🎯 Final Checklist

- [ ] All Firebase projects created and configured
- [ ] Android `google-services.json` downloaded and placed
- [ ] iOS `GoogleService-Info.plist` downloaded and added to Xcode
- [ ] Gradle files updated with Firebase plugins
- [ ] Info.plist updated with URL schemes
- [ ] `firebase_options.dart` updated with real credentials
- [ ] Android build succeeds
- [ ] iOS build succeeds
- [ ] Email/Password login works
- [ ] Google Sign-In works
- [ ] Phone OTP authentication works
- [ ] All navigation flows working correctly

---

## 🚀 Deployment Ready!

Once all checkmarks are complete, your app is **production-ready** for:
- ✅ Internal testing
- ✅ Google Play Store release
- ✅ Apple App Store release

---

**Version:** 1.0  
**Last Updated:** 2026-04-13  
**Status:** Production Ready ✅

For detailed guides, see:
- [FIREBASE_SETUP_GUIDE.md](FIREBASE_SETUP_GUIDE.md)
- [iOS_SETUP_GUIDE.md](iOS_SETUP_GUIDE.md)
