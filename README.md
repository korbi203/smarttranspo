# Smart Transport Platform - Flutter Mobile App

A beautiful, professional mobile application for the Smart Transport Platform. Built with Flutter, featuring a modern login/signup system with gradient UI, custom illustrations, and form validation.

## 📱 Screenshots Preview

### Pages Included
- ✅ **Login Screen** - Beautiful gradient design with custom transport illustration
- ✅ **Signup Screen** - Comprehensive registration form with validation
- ✅ **Custom Animation Components** - Smooth transitions and interactive elements

## 🎯 Features

### Design Excellence
- 🎨 Modern gradient UI (Blue + Green)
- 📐 Clean, minimal design with professional shadows and spacing
- 🎭 Custom hand-painted transport illustration (bus, taxi, map, user)
- 📱 Fully responsive for all mobile screen sizes
- ✨ Smooth animations and transitions

### Authentication UI
- 📧 Email input with validation
- 🔐 Password input with show/hide toggle
- ✅ Real-time form validation
- 🔑 Remember me checkbox
- 🔗 Forgot password link
- 📝 Sign up navigation
- 🔄 Social login buttons (Google, Phone)

### Components
- **AuthInputField** - Reusable input field with icon, validation, and focus effects
- **GradientButton** - Animated gradient button with loading state
- **TransportIllustration** - Custom painted transport scene
- **Form Validation** - Email, password, phone, name validators

### Architecture
- 🏗️ Clean separation of concerns
- 📦 Reusable widget components
- 🎯 Utility classes for constants, validators, themes
- 🔌 Ready for API integration
- 📝 Well-documented code with comments

## 📁 Project Structure

```
mobile/
├── lib/
│   ├── main.dart                          # App entry point, theme setup
│   ├── components_reference.dart          # Usage examples and reference
│   │
│   ├── screens/
│   │   ├── login_screen.dart             # Login page (450+ lines)
│   │   └── signup_screen.dart            # Registration page (400+ lines)
│   │
│   ├── widgets/
│   │   ├── auth_input_field.dart         # Reusable input field widget
│   │   ├── gradient_button.dart          # Animated gradient button
│   │   └── transport_illustration.dart   # Custom painted illustration
│   │
│   └── utils/
│       ├── constants.dart                # Colors, typography, styles, API endpoints
│       └── validators.dart               # Email, password, phone validation
│
├── pubspec.yaml                          # Dependencies configuration
├── README.md                             # This file
├── SETUP_GUIDE.md                        # Installation & setup instructions
└── ARCHITECTURE.md                       # Technical architecture details
```

## 🎨 Design System

### Color Palette
```dart
// Primary (Blue Gradient)
primaryBlue: #0066CC
accentCyan: #00A8CC
primaryGreen: #00B4A6

// Light backgrounds
lightBlue: #E3F2FD
lightGreen: #E0F7F6

// Text
textDark: #1A1A1A
textGrey: #666666
textLight: #999999

// Status
successGreen: #4CAF50
errorRed: #FF4444
warningOrange: #FFA500
```

### Typography
- **Font**: Poppins (Google Fonts)
- **Heading 1**: 32pt Bold
- **Heading 2**: 28pt Bold
- **Body**: 14pt Regular
- **Labels**: 14pt SemiBold

### Spacing System
- `xs`: 4px
- `sm`: 8px
- `md`: 16px (most common)
- `lg`: 24px
- `xl`: 32px

### Border Radius
- Small: 8px
- Medium: 12px
- Large: 16px (inputs, buttons)
- Extra Large: 24px

## 🚀 Getting Started

### Prerequisites
```bash
# Flutter SDK 3.0.0 or higher
flutter --version

# Required for running on device/emulator
flutter doctor
```

### Installation

1. **Clone/Navigate to project**
```bash
cd c:\Users\HP\Desktop\PPG\SmartTransport\mobile
```

2. **Install dependencies**
```bash
flutter pub get
```

3. **Run the app**
```bash
# On emulator or connected device
flutter run

# Or specify device
flutter run -d <device_id>
```

4. **Run in release mode**
```bash
flutter run --release
```

## 📚 Usage Examples

### Example 1: Login Form Submission
```dart
// In LoginScreen
Future<void> _handleLogin() async {
  if (!_formKey.currentState!.validate()) {
    return;
  }

  setState(() => _isLoading = true);

  try {
    // TODO: Call backend API
    // final response = await http.post(
    //   Uri.parse(ApiEndpoints.authLogin),
    //   body: json.encode({
    //     'email': _emailController.text,
    //     'password': _passwordController.text,
    //   }),
    // );

    // Navigate to home on success
    Navigator.of(context).pushReplacementNamed('/home');
  } finally {
    setState(() => _isLoading = false);
  }
}
```

### Example 2: Custom Input Validation
```dart
AuthInputField(
  label: 'Email',
  hintText: 'Enter your email',
  icon: Icons.email_outlined,
  controller: emailController,
  validator: Validators.validateEmail,
  onChanged: (value) {
    print('Email changed: $value');
  },
),
```

### Example 3: Gradient Button with Loading
```dart
GradientButton(
  text: 'Continue',
  onPressed: () => _handleSubmit(),
  isLoading: isProcessing,
  gradient: AppColors.primaryGradient,
)
```

## 🔗 API Integration

### Connecting to Backend

The app is ready to connect to your Django backend. Update these files:

1. **API Endpoints** (`lib/utils/constants.dart`)
```dart
class ApiEndpoints {
  static const String baseUrl = 'http://YOUR_SERVER:8000/api';
  static const String authLogin = '$baseUrl/auth/login/';
  static const String authRegister = '$baseUrl/auth/register/';
}
```

2. **Login Implementation** (`lib/screens/login_screen.dart`)
```dart
// Uncomment and use actual API call
final response = await http.post(
  Uri.parse(ApiEndpoints.authLogin),
  headers: {'Content-Type': 'application/json'},
  body: json.encode({
    'email': _emailController.text,
    'password': _passwordController.text,
  }),
);
```

## 🔐 Security Features

- ✅ Form validation for email, password, phone
- ✅ Password visibility toggle
- ✅ Secure input handling (no logging of credentials)
- ✅ CSRF tokens ready (add when integrating backend)
- ✅ Token storage ready (use flutter_secure_storage)

## 📦 Dependencies

**Current dependencies in pubspec.yaml:**
- `provider: ^6.0.0` - State management
- `dio: ^5.3.1` - HTTP client
- `shared_preferences: ^2.2.0` - Local storage
- `google_maps_flutter: ^2.4.0` - Map integration
- `firebase_messaging: ^14.6.0` - Push notifications
- `web_socket_channel: ^2.4.0` - Real-time updates

**Install all:**
```bash
flutter pub get
```

## 🎯 Next Steps

### 1. Backend Integration
- [ ] Configure `ApiEndpoints.baseUrl` with your backend URL
- [ ] Implement HTTP calls in login/signup screens
- [ ] Add token storage using `flutter_secure_storage`
- [ ] Add error handling and retry logic

### 2. Additional Screens
- [ ] Home/Dashboard screen
- [ ] Bus booking screen
- [ ] Taxi ride request screen
- [ ] User profile screen
- [ ] Forgot password reset flow

### 3. Real-time Features
- [ ] WebSocket connection for live tracking
- [ ] Push notifications setup
- [ ] Location services integration

### 4. Testing
- [ ] Unit tests for validators
- [ ] Widget tests for UI components
- [ ] Integration tests for API calls

### 5. Deployment
- [ ] iOS: Configure signing and provisioning profiles
- [ ] Android: Configure app signing
- [ ] Store metadata and screenshots
- [ ] Submit to App Store and Google Play

## 🐛 Troubleshooting

### Build Issues
```bash
# Clean build
flutter clean
flutter pub get
flutter run

# For specific errors
flutter run -v  # Verbose logging
```

### Dependency Conflicts
```bash
# Update dependencies
flutter pub upgrade

# Or specific package
flutter pub upgrade package_name
```

### Hot Reload Issues
```bash
# Force restart
flutter clean
flutter run
```

## 📖 File Descriptions

### `lib/main.dart`
Application entry point with Material design theme configuration. Sets up color scheme, typography, shadows, and global styles.

### `lib/screens/login_screen.dart`
Complete login page with:
- Beautiful gradient title
- Custom transport illustration
- Email and password inputs
- Form validation
- Remember me & forgot password
- Social login buttons
- Navigation to signup

### `lib/screens/signup_screen.dart`
Complete registration page with:
- Name, email, phone inputs
- Password confirmation
- Terms & conditions agreement
- Form validation
- Navigation back to login

### `lib/widgets/auth_input_field.dart`
Reusable input field widget with:
- Icon prefix
- Show/hide password toggle
- Validation messages
- Focus effects and shadows
- Accessible error states

### `lib/widgets/gradient_button.dart`
Animated gradient button with:
- Scale animation on tap
- Loading state indicator
- Customizable gradient and colors
- Shadow effects

### `lib/widgets/transport_illustration.dart`
Custom painted transport scene with:
- Bus with windows and wheels
- Yellow taxi with details
- Phone with map and location pins
- Person with backpack and phone
- Trees, clouds, background circle
- All using CustomPaint for maximum control

### `lib/utils/constants.dart`
Centralized design system:
- Color definitions with opacity variants
- Typography styles (heading, body, label)
- Spacing constants
- Border radius values
- Shadow definitions
- API endpoints

### `lib/utils/validators.dart`
Form validation functions:
- `validateEmail()` - RFC 5322 compliant
- `validatePassword()` - Strength requirements
- `validateConfirmPassword()` - Match validation
- `validateName()` - Length and format
- `validatePhoneNumber()` - Digit validation
- `validateUrl()` - URL format validation

## 💡 Customization Guide

### Change Color Scheme
Edit `lib/utils/constants.dart`:
```dart
static const Color primaryBlue = Color(0xFF0066CC); // Change this
static const Color primaryGreen = Color(0xFF00B4A6); // And this
```

### Modify Typography
Edit font sizes in `AppTypography` class:
```dart
static const TextStyle heading1 = TextStyle(
  fontSize: 32, // Increase/decrease
  // ...
);
```

### Adjust Spacing
Edit `AppSpacing` class:
```dart
static const double md = 16.0; // Scale all spacing
```

## 📝 Comments & Documentation

Every major component includes:
- Clear function documentation
- Parameter descriptions
- TODO comments for integration points
- Usage examples in `lib/components_reference.dart`

## 🔄 Integration Checklist

- [ ] Update API endpoints in `constants.dart`
- [ ] Implement HTTP calls in `login_screen.dart`
- [ ] Add token storage for authentication
- [ ] Configure Firebase (optional, for notifications)
- [ ] Set up location permissions
- [ ] Test on real device
- [ ] Handle platform-specific issues
- [ ] Prepare for store submission

## 📞 Support

For questions or issues:
1. Check `components_reference.dart` for usage examples
2. Review inline code comments
3. Check Flutter documentation: https://flutter.dev
4. Review backend API documentation

## 📄 License

This project is part of the Smart Transport Platform.

---

**Ready to connect to backend?** See `ARCHITECTURE.md` for technical details on API integration and future enhancements.
