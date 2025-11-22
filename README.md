# Tap Game - Flutter + Flame Engine

A beginner-friendly one-touch tap challenge game built with Flutter and Flame Engine. Jump to avoid obstacles and survive as long as possible!

## 🎮 Game Features

- **Simple One-Touch Controls**: Tap anywhere to jump
- **Physics-Based Gameplay**: Realistic gravity and jump mechanics
- **Progressive Difficulty**: Game speed and obstacle frequency increase over time
- **Score Tracking**: Real-time score display with best score persistence
- **Smooth Animations**: Player animations, screen transitions, and visual effects
- **Collision Effects**: Screen shake and flash effects on game over
- **Monetization Ready**: Integrated AdMob with banner, interstitial, and rewarded ads
- **Responsive Design**: Works on all screen sizes and aspect ratios
- **Clean Architecture**: Well-organized code with comments

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Flutter SDK** (3.0.0 or higher)
  - Download from: https://flutter.dev/docs/get-started/install
- **Android Studio** or **VS Code** with Flutter extensions
- **Android SDK** (for Android builds)
- **Xcode** (for iOS builds - Mac only)
- **Git** (for version control)

## 🚀 Getting Started

### 1. Clone or Download the Project

```bash
cd tap_game
```

### 2. Install Dependencies

```bash
flutter pub get
```

### 3. Add Game Assets (Optional)

The game currently uses programmatically drawn graphics. To add custom sprites:

1. Replace placeholder files in `assets/images/`:
   - `player.png` - 50x50 pixel player sprite
   - `obstacle.png` - 40x80 pixel obstacle sprite
   - `background.png` - 800x1600 pixel background image

2. Update the code to load sprites instead of drawing shapes

### 4. Run the Game

#### On Android Emulator/Device:
```bash
flutter run
```

#### On iOS Simulator/Device (Mac only):
```bash
flutter run
```

#### On Chrome (for testing):
```bash
flutter run -d chrome
```

## 📱 Building for Production

### Android APK

1. **Build APK**:
```bash
flutter build apk --release
```

2. **Build App Bundle** (recommended for Play Store):
```bash
flutter build appbundle --release
```

The output files will be in:
- APK: `build/app/outputs/flutter-apk/app-release.apk`
- Bundle: `build/app/outputs/bundle/release/app-release.aab`

### iOS App

1. **Build iOS App**:
```bash
flutter build ios --release
```

2. Open `ios/Runner.xcworkspace` in Xcode
3. Configure signing and provisioning
4. Archive and upload to App Store

## 💰 AdMob Configuration

### Current Setup (Test Ads)

The game is currently configured with Google's test ad IDs. These are safe to use during development and testing.

### Switching to Real Ads

1. **Create AdMob Account**:
   - Go to https://admob.google.com
   - Create an account and register your app

2. **Get Your Ad Unit IDs**:
   - Create ad units for:
     - Banner Ad
     - Interstitial Ad
     - Rewarded Ad

3. **Update Ad IDs in Code**:

   Open `lib/ads/admob_service.dart` and replace test IDs:

   ```dart
   // Replace these with your real ad unit IDs
   static const String bannerAdUnitId = 'YOUR_BANNER_AD_ID';
   static const String interstitialAdUnitId = 'YOUR_INTERSTITIAL_AD_ID';
   static const String rewardedAdUnitId = 'YOUR_REWARDED_AD_ID';
   ```

4. **Update AndroidManifest.xml**:

   Open `android/app/src/main/AndroidManifest.xml` and replace:

   ```xml
   <meta-data
       android:name="com.google.android.gms.ads.APPLICATION_ID"
       android:value="YOUR_ADMOB_APP_ID"/>
   ```

5. **Update Info.plist (iOS)**:

   Open `ios/Runner/Info.plist` and add:

   ```xml
   <key>GADApplicationIdentifier</key>
   <string>YOUR_ADMOB_APP_ID</string>
   ```

## 🎯 Game Controls

- **Tap anywhere** on the screen to make the player jump
- **Avoid obstacles** by timing your jumps
- **Survive as long as possible** to increase your score

## 📊 Scoring System

- Score increases automatically based on survival time
- 10 points per second
- Best score is saved locally and persists across sessions
- Difficulty increases every 100 points

## 🎨 Customization

### Adjusting Game Difficulty

Edit `lib/utils/constants.dart`:

```dart
// Make game easier
static const double gravity = 800.0;  // Lower = slower fall
static const double jumpVelocity = -500.0;  // Higher = higher jump
static const double initialGameSpeed = 150.0;  // Lower = slower obstacles

// Make game harder
static const double gravity = 1200.0;  // Higher = faster fall
static const double jumpVelocity = -350.0;  // Lower = lower jump
static const double initialGameSpeed = 250.0;  // Higher = faster obstacles
```

### Changing Colors

Edit `lib/utils/constants.dart`:

```dart
static const Color primaryColor = Color(0xFF2196F3);  // Blue
static const Color backgroundColor = Color(0xFF1A1A2E);  // Dark
```

### Adjusting Ad Frequency

Edit `lib/utils/constants.dart`:

```dart
// Show interstitial ad every N game overs
static const int interstitialAdFrequency = 3;  // Change to 5, 10, etc.
```

## 📁 Project Structure

```
lib/
├── main.dart                    # App entry point
├── game/
│   ├── tap_game.dart           # Main game engine
│   ├── player.dart             # Player component
│   ├── obstacle.dart           # Obstacle component
│   └── background.dart         # Background component
├── screens/
│   ├── home_screen.dart        # Home screen UI
│   ├── game_screen.dart        # Game screen wrapper
│   └── game_over_screen.dart   # Game over UI
├── ads/
│   └── admob_service.dart      # AdMob integration
└── utils/
    ├── constants.dart          # Game configuration
    └── score_manager.dart      # Score persistence
```

## 🐛 Troubleshooting

### Issue: Ads not showing

**Solution**: 
- Ensure you have internet connection
- Test ads may take a few seconds to load
- Check console for error messages
- Verify AdMob is initialized in `main.dart`

### Issue: Game runs slowly

**Solution**:
- Test on a physical device instead of emulator
- Reduce particle effects or visual complexity
- Lower the frame rate cap if needed

### Issue: Build fails on Android

**Solution**:
- Ensure minSdkVersion is 21 or higher in `android/app/build.gradle.kts`
- Run `flutter clean` then `flutter pub get`
- Check that all dependencies are compatible

### Issue: Black screen on iOS

**Solution**:
- Add camera and photo library permissions to Info.plist if needed
- Ensure proper signing configuration in Xcode
- Check console for error messages

## 📝 Publishing to Google Play Store

1. **Prepare App**:
   - Replace test ad IDs with real ones
   - Update app name and package ID
   - Create app icon and screenshots
   - Write app description

2. **Build Release**:
   ```bash
   flutter build appbundle --release
   ```

3. **Create Play Store Listing**:
   - Go to https://play.google.com/console
   - Create new app
   - Fill in all required information
   - Upload app bundle
   - Set up pricing and distribution

4. **Submit for Review**:
   - Complete all required sections
   - Submit app for review
   - Wait for approval (usually 1-3 days)

## 📝 Publishing to Apple App Store

1. **Prepare App**:
   - Configure signing in Xcode
   - Update bundle identifier
   - Create app icon and screenshots

2. **Build Release**:
   ```bash
   flutter build ios --release
   ```

3. **Archive in Xcode**:
   - Open `ios/Runner.xcworkspace`
   - Product > Archive
   - Upload to App Store Connect

4. **Create App Store Listing**:
   - Go to https://appstoreconnect.apple.com
   - Fill in all required information
   - Submit for review

## 🔮 Future Improvements

- [ ] Add sound effects and background music
- [ ] Implement power-ups (shields, slow-motion)
- [ ] Add multiple character skins
- [ ] Create global leaderboards with Firebase
- [ ] Add achievements system
- [ ] Implement day/night mode
- [ ] Add particle effects and trails
- [ ] Create tutorial for first-time players
- [ ] Add difficulty modes (Easy, Normal, Hard)
- [ ] Implement different obstacle types

## 📄 License

This project is open source and available for educational purposes.

## 🤝 Contributing

Feel free to fork this project and add your own features!

## 📧 Support

If you encounter any issues or have questions, please check the troubleshooting section above.

---

**Happy Gaming! 🎮**
