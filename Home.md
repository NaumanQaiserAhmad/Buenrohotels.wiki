**Welcome to the Buenrohotels wiki!**
**1. Overview**

This project is a hotel booking application built using Flutter, designed to allow users to browse hotels, view detailed information, and mark favorites. The app features intuitive navigation with persistent storage for favorites.

**2. Features**
Hotel Listings: Displays hotel name, image, price per night, and rating.
Favorites Management: Add/remove hotels from favorites with persistent storage.
Multi-tab Navigation: Organized tabs for Overview, Hotels, Favorites, and Account.

**3. Project Structure**
The project follows a layered architecture for maintainability:

Presentation Layer: User interface components.
Domain Layer: Core business logic and entities.
Data Layer: Data models, repositories, and storage.
For more details, refer to the [Project Structure](https://github.com/NaumanQaiserAhmad/Buenrohotels/wiki/_new#).

**4. Prerequisites**
Before running the project, ensure you have the following installed:

Flutter SDK (v3.19.6 or above)
Dart SDK
Android Studio or Xcode (for Android/iOS development)
CocoaPods (for iOS)

5. How to Run the Project
Step 1: Clone the Repository

Step 2: Install Dependencies

Step 3: Set Up the Environment
Android:
Ensure Android Studio is installed and configured.

iOS:
pod install

Step 4: Run the Application
To run on Android Emulator:
flutter run -d <emulator_id>
To run on iOS Simulator:
flutter run -d <simulator_id>