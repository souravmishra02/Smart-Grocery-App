# Smart Grocery App

A cross-platform mobile application built with Flutter, Dart, and Firebase for managing grocery lists, orders, and deliveries.

## Features

- 🔐 User Authentication (Firebase Auth)
- 🛒 Shopping Cart Management
- 📦 Order Management
- 🚚 Delivery Tracking
- 🔍 In-app Search
- 📸 Cloud Storage for Product Images
- 🔄 Real-time Data Synchronization
- 🧪 Unit and Widget Testing
- 🚀 CI/CD with GitHub Actions

## Prerequisites

- Flutter SDK (>=3.0.0)
- Dart SDK (>=3.0.0)
- Firebase project setup
- Android Studio / Xcode (for mobile development)

## Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd flutter
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Firebase Setup**
   - Create a Firebase project at [Firebase Console](https://console.firebase.google.com/)
   - Add Android and iOS apps to your Firebase project
   - Download `google-services.json` (Android) and `GoogleService-Info.plist` (iOS)
   - Place them in `android/app/` and `ios/Runner/` respectively
   - Enable Authentication, Firestore, and Storage in Firebase Console
   - Configure Firestore security rules and Storage rules
   - Optionally, run `flutterfire configure` to generate `firebase_options.dart`

4. **Configure Firestore Collections**
   - Create collections: `users`, `products`, `orders`, `carts`
   - Set up appropriate security rules

5. **Run the app**
   ```bash
   flutter run
   ```

## Project Structure

```
lib/
├── main.dart                 # App entry point
├── core/
│   ├── constants/           # App constants
│   ├── theme/               # App theme configuration
│   └── utils/               # Utility functions (validators, etc.)
├── data/
│   ├── models/              # Data models
│   └── services/            # Firebase services (Auth, Firestore, Storage)
├── presentation/
│   ├── providers/           # State management (Provider)
│   ├── screens/             # App screens
│   │   ├── auth/           # Authentication screens
│   │   ├── home/           # Home screen
│   │   ├── product/        # Product detail screen
│   │   ├── cart/           # Cart screen
│   │   ├── checkout/       # Checkout screen
│   │   ├── orders/         # Orders list screen
│   │   ├── order/          # Order detail screen
│   │   └── profile/        # Profile screen
│   └── widgets/             # Reusable widgets
└── test/                    # Unit and widget tests
```

## Architecture

The app follows a clean architecture pattern with:
- **Data Layer**: Models and services for Firebase integration
- **Presentation Layer**: UI screens, widgets, and state management
- **Core Layer**: Constants, theme, and utilities

## State Management

The app uses the Provider package for state management with separate providers for:
- Authentication
- Products
- Cart
- Orders

## Key Features Implementation

### Authentication
- Email/Password authentication using Firebase Auth
- User profile management
- Secure session handling

### Products
- Real-time product listing from Firestore
- Category filtering
- Search functionality
- Product details with images

### Shopping Cart
- Add/remove items
- Update quantities
- Real-time cart synchronization
- Cart persistence

### Orders
- Order creation from cart
- Order history
- Order status tracking
- Delivery status updates

## Testing

Run tests with:
```bash
flutter test
```

Run tests with coverage:
```bash
flutter test --coverage
```

## CI/CD

The project includes GitHub Actions workflow (`.github/workflows/ci.yml`) for:
- Code quality checks (`flutter analyze`)
- Running tests (`flutter test`)
- Code formatting checks
- Build verification

## Firebase Security Rules

Make sure to configure appropriate security rules for:
- Firestore collections
- Firebase Storage
- Authentication

Example Firestore rules:
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    match /products/{productId} {
      allow read: if true;
      allow write: if request.auth != null;
    }
    match /orders/{orderId} {
      allow read, write: if request.auth != null && 
        request.auth.uid == resource.data.userId;
    }
    match /carts/{userId}/{document=**} {
      allow read, write: if request.auth != null && 
        request.auth.uid == userId;
    }
  }
}
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests and ensure they pass
5. Submit a pull request

## License

This project is licensed under the MIT License.

