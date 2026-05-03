# Smart Transport Platform - Flutter Architecture

## 🏗️ Architecture Overview

This document provides a technical deep-dive into the architecture of the Smart Transport Platform mobile app.

## 📊 Layer Architecture

```
┌─────────────────────────────────────┐
│      Presentation Layer             │
│  (Screens & UI Components)          │
├─────────────────────────────────────┤
│      Business Logic Layer           │
│  (Providers, Validators, Utils)     │
├─────────────────────────────────────┤
│      Data Layer                     │
│  (API Client, Local Storage)        │
├─────────────────────────────────────┤
│      Backend API                    │
│  (Django REST Framework)            │
└─────────────────────────────────────┘
```

## 🎯 Design Patterns Used

### 1. **Model-View-ViewModel (MVVM) - Ready**
The app is structured to support MVVM pattern:
- **View**: `LoginScreen`, `SignupScreen`
- **ViewModel**: Controllers (ready for Provider implementation)
- **Model**: API response models (to be created)

### 2. **Stateful/Stateless Widgets**
- **Stateless**: `AuthInputField`, `GradientButton`, `TransportIllustration`
- **Stateful**: `LoginScreen`, `SignupScreen` (manage form state)

### 3. **Component Composition**
UI is built from reusable, testable components:
```
LoginScreen
├── TransportIllustration
├── AuthInputField (Email)
├── AuthInputField (Password)
├── GradientButton
└── Navigation Links
```

### 4. **Separation of Concerns**
```
lib/
├── screens/          → UI logic and layouts
├── widgets/          → Reusable components
└── utils/            → Business logic, constants, validators
```

## 🔄 Data Flow Architecture

### Login Flow
```
User Input
    ↓
Form Validation (Validators)
    ↓
Authentication API Call
    ↓
Token Storage
    ↓
Navigation to Home Screen
```

### State Management Strategy

**Current**: Provider pattern ready (see `pubspec.yaml`)

**Recommended Implementation**:
```dart
// Create a provider for auth state
class AuthProvider with ChangeNotifier {
  String? _token;
  User? _user;
  bool _isLoading = false;

  bool get isAuthenticated => _token != null;

  Future<void> login(String email, String password) async {
    _isLoading = true;
    notifyListeners();
    
    try {
      final response = await _apiClient.login(email, password);
      _token = response.token;
      _user = response.user;
    } finally {
      _isLoading = false;
      notifyListeners();
    }
  }
}
```

## 🎨 Component Architecture

### 1. **AuthInputField Component**
**Location**: `lib/widgets/auth_input_field.dart`

**Responsibilities**:
- Text input rendering
- Validation message display
- Icon prefix rendering
- Password visibility toggle
- Focus state management
- Shadow effects

**Props**:
- `hintText` (String)
- `label` (String)
- `icon` (IconData)
- `isPassword` (bool)
- `validator` (Function)

**State Management**:
- Private `_obscureText` for password visibility
- Private `_isFocused` for focus state
- Local `FocusNode` for tracking focus

### 2. **GradientButton Component**
**Location**: `lib/widgets/gradient_button.dart`

**Responsibilities**:
- Gradient rendering
- Animation on tap
- Loading state indicator
- Shadow effects

**Features**:
- Scale animation (0.95x on tap)
- Customizable gradient
- Loading spinner overlay
- Disabled state during loading

### 3. **TransportIllustration Component**
**Location**: `lib/widgets/transport_illustration.dart`

**Responsibilities**:
- Custom paint rendering
- Scene composition (bus, taxi, person, map)

**Custom Paint Elements**:
- Bus: Rectangle body + circular wheels + windows
- Taxi: Yellow vehicle + windows + wheels
- Person: Head + jacket + pants + backpack
- Phone: Dark body + white screen with map elements
- Trees: Circular foliage + rectangular trunk
- Clouds: Multiple circles arranged as cloud shape
- Map: Green paths + location pins (red, blue, yellow)

## 🔌 API Integration Architecture

### Current State
- API endpoints defined in `constants.dart`
- HTTP calls placeholder in screens (TODO comments)

### Recommended HTTP Client Setup

**Create `lib/services/api_client.dart`**:
```dart
import 'package:dio/dio.dart';

class ApiClient {
  late Dio _dio;
  static const String baseUrl = 'http://localhost:8000/api';

  ApiClient() {
    _dio = Dio(BaseOptions(baseUrl: baseUrl));
    _dio.interceptors.add(LoggingInterceptor());
    _dio.interceptors.add(AuthInterceptor());
  }

  Future<LoginResponse> login(String email, String password) async {
    final response = await _dio.post(
      '/auth/login/',
      data: {'email': email, 'password': password},
    );
    return LoginResponse.fromJson(response.data);
  }

  Future<SignupResponse> register(RegistrationData data) async {
    final response = await _dio.post('/auth/register/', data: data.toJson());
    return SignupResponse.fromJson(response.data);
  }
}
```

### Token Management

**Create `lib/services/token_storage.dart`**:
```dart
import 'package:flutter_secure_storage/flutter_secure_storage.dart';

class TokenStorage {
  static const _storage = FlutterSecureStorage();
  static const _accessTokenKey = 'access_token';
  static const _refreshTokenKey = 'refresh_token';

  static Future<void> saveTokens(String access, String refresh) async {
    await _storage.write(key: _accessTokenKey, value: access);
    await _storage.write(key: _refreshTokenKey, value: refresh);
  }

  static Future<String?> getAccessToken() =>
      _storage.read(key: _accessTokenKey);

  static Future<String?> getRefreshToken() =>
      _storage.read(key: _refreshTokenKey);

  static Future<void> clearTokens() async {
    await _storage.delete(key: _accessTokenKey);
    await _storage.delete(key: _refreshTokenKey);
  }
}
```

## 🧪 Testing Architecture

### Unit Tests for Validators
```dart
// test/utils/validators_test.dart
void main() {
  group('Email Validator', () {
    test('should accept valid email', () {
      expect(Validators.validateEmail('test@example.com'), isNull);
    });

    test('should reject invalid email', () {
      expect(Validators.validateEmail('invalid-email'), isNotNull);
    });
  });
}
```

### Widget Tests
```dart
// test/widgets/auth_input_field_test.dart
void main() {
  group('AuthInputField', () {
    testWidgets('renders input field correctly', (WidgetTester tester) async {
      await tester.pumpWidget(
        MaterialApp(
          home: Scaffold(
            body: AuthInputField(
              label: 'Email',
              hintText: 'Enter email',
              icon: Icons.email,
            ),
          ),
        ),
      );

      expect(find.byType(TextField), findsOneWidget);
      expect(find.text('Email'), findsOneWidget);
    });
  });
}
```

## 📱 Screen Architecture

### LoginScreen Structure
```
LoginScreen (Stateful)
├── Body: SingleChildScrollView
│   └── Container (gradient background)
│       ├── Title Section
│       │   ├── "Smart Transport" (gradient text)
│       │   └── "Platform" (green text)
│       ├── TransportIllustration
│       └── Form
│           ├── AuthInputField (Email)
│           ├── AuthInputField (Password)
│           ├── Remember Me & Forgot Password
│           ├── GradientButton (Login)
│           ├── Social Login Buttons
│           └── Sign Up Link
└── Floating UI Elements
    └── SnackBar (feedback)
```

### Stateful Widget Lifecycle
```
initState()
  ↓ Create controllers & listeners
build() → Called multiple times
  ↓ Renders UI based on state
setState() → Triggers rebuild
  ↓ Updates state variable
dispose()
  ↓ Clean up resources
```

## 🔐 Security Architecture

### Form Validation Flow
```
User Input → onChange event → Validator function → Error message displayed
```

### Password Security
- Never log passwords
- Use `obscureText: true` for password fields
- Implement certificate pinning for HTTPS
- Store tokens in secure storage (not SharedPreferences)

### CORS & Backend Integration
```
Client Request
  ↓
Django CORS Middleware (allow origin)
  ↓
Backend API
  ↓
Response with token
  ↓
Store token securely
  ↓
Include token in future requests (Authorization header)
```

## 🎨 Theme Architecture

### Global Theme Configuration
**Location**: `lib/main.dart`

**Theme Elements**:
- Color scheme (primary, secondary, error)
- Typography (app bar, body text, button text)
- Component themes (button, text field, checkbox)
- Shape and padding defaults

### Dynamic Theme Support (Future Enhancement)
```dart
// Future: Support light/dark themes
ThemeData _getTheme(bool isDarkMode) {
  return ThemeData(
    useMaterial3: true,
    brightness: isDarkMode ? Brightness.dark : Brightness.light,
    // ...
  );
}
```

## 📦 Dependency Injection

### Current State
- Manually instantiated in widgets
- Constants centralized in one file

### Recommended (Future)
```dart
// Use Provider for dependency injection
final apiClientProvider = Provider((ref) => ApiClient());
final authProvider = Provider((ref) => AuthProvider(ref.watch(apiClientProvider)));
```

## 🔄 Navigation Architecture

### Current Navigation
- Direct `Navigator.push()` for navigation
- No named routes yet

### Recommended Navigation Strategy
```dart
// Define named routes in main.dart
routes: {
  '/login': (context) => const LoginScreen(),
  '/signup': (context) => const SignupScreen(),
  '/home': (context) => const HomeScreen(),
  '/profile': (context) => const ProfileScreen(),
},

// Use named routes for navigation
Navigator.pushNamed(context, '/home');
Navigator.pushReplacementNamed(context, '/login');
```

## 📊 Performance Optimization

### Image Optimization
- Use `CustomPaint` for illustrations (scalable, small file size)
- Cache network images with `cached_network_image`
- Use `ListView.builder` for scrollable lists

### Build Optimization
- Use `const` constructors (already implemented)
- Split large widgets into smaller components
- Use `RepaintBoundary` for expensive custom paint

### Memory Management
```dart
@override
void dispose() {
  _emailController.dispose();      // Free memory
  _focusNode.dispose();             // Remove listeners
  _animationController.dispose();   // Stop animations
  super.dispose();
}
```

## 🚀 Deployment Architecture

### Build Configuration

**Android**: `android/app/build.gradle`
- Min SDK: 21
- Target SDK: 34
- App signing configuration

**iOS**: `ios/Podfile` & `ios/Runner.xcodeproj`
- Min deployment target: 11.0
- Code signing certificates

### Release Build
```bash
# Android
flutter build apk --release
flutter build appbundle --release

# iOS
flutter build ios --release
```

## 📈 Scalability Roadmap

### Phase 1: Current
- ✅ Authentication UI
- ✅ Form validation
- ✅ Navigation between screens

### Phase 2: API Integration
- [ ] HTTP client setup
- [ ] Token management
- [ ] Error handling & retry logic
- [ ] Provider state management

### Phase 3: Feature Screens
- [ ] Bus booking screen
- [ ] Taxi ride request
- [ ] Real-time tracking (WebSocket)
- [ ] User profile management

### Phase 4: Advanced Features
- [ ] Push notifications
- [ ] Offline mode (local storage)
- [ ] Payment integration
- [ ] Analytics tracking

## 🔗 Backend Integration Points

```dart
// API Endpoints (to be updated)
ApiEndpoints.authLogin      → POST /api/auth/login/
ApiEndpoints.authRegister   → POST /api/auth/register/
ApiEndpoints.tokenRefresh   → POST /api/token/refresh/
ApiEndpoints.userProfile    → GET /api/users/profile/

// Expected Response Format
{
  "access": "jwt_token_here",
  "refresh": "refresh_token_here",
  "user": {
    "id": 1,
    "email": "user@example.com",
    "name": "John Doe",
    "role": "user"
  }
}
```

## 📝 Architecture Decisions

### Why CustomPaint for Illustration?
- ✅ Scalable without loss of quality
- ✅ Lightweight compared to images
- ✅ Full control over rendering
- ✅ Easy to customize colors/sizes

### Why Separate Utils Module?
- ✅ Reusable validation logic
- ✅ Centralized constants
- ✅ Easy to test
- ✅ Single source of truth for styling

### Why Stateful Widgets for Forms?
- ✅ Direct access to controller state
- ✅ Straightforward parameter binding
- ✅ Easy debugging
- ✅ Later can be refactored to Provider/Riverpod

## 🎯 Future Architecture Improvements

1. **State Management**: Implement Provider for centralized state
2. **Dependency Injection**: Use get_it or Provider for DI
3. **Navigation**: Implement named routes and deep linking
4. **Testing**: Add comprehensive unit and widget tests
5. **Analytics**: Integrate Firebase Analytics
6. **Offline Support**: Implement local database with Hive/Sqflite

---

**Ready to extend?** The architecture is modular and designed for easy expansion. Each layer can be enhanced independently without affecting others.
