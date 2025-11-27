# My Profile App

A simple and interactive Flutter UI that showcases a personal profile, built to demonstrate core Flutter concepts like widgets, layouts, and navigation.

## Screenshots

| Welcome Screen | Profile Screen | About Me Screen |
| :---: | :---: | :---: |
| ![Welcome](assets/welcome.png) | ![Profile](assets/profile.png) | ![About Me](assets/about.png) |

## Description

The app is structured into three distinct screens—Welcome, Profile, and About Me—to create a clear and logical user flow. The Welcome Screen uses a `LinearGradient` background and centered text to create an inviting and focused entry point.

The Profile Screen is built with a `Column` inside a `SingleChildScrollView` to ensure the layout is responsive and avoids overflow on smaller screens. A `CircleAvatar` provides a standard circular profile image, while a `Card` widget organizes contact details into a clean, easy-to-read section.

The About Me page utilizes a `ListView` to present structured information (Education, Skills, Hobbies). `Chip` widgets within a `Wrap` layout are used for skills, allowing them to flow dynamically based on screen size. Navigation is handled by standard Flutter widgets like `ElevatedButton` and `FloatingActionButton`, providing a familiar user experience.

## Getting Started

To get a local copy up and running, follow these simple steps.

### Prerequisites

* Flutter SDK: [https://flutter.dev/docs/get-started/install](https://flutter.dev/docs/get-started/install)

### Installation

1. Clone the repo
   ```sh
   git clone https://github.com/your_username/my_profile_app.git
   ```
2. Navigate to the project directory
   ```sh
   cd my_profile_app
   ```
3. Install dependencies
   ```sh
   flutter pub get
   ```
4. Run the app
   ```sh
   flutter run
   ```

## Project Structure

```
lib
└── main.dart       # Main application file containing all screens
pubspec.yaml        # Project dependencies and configuration
README.md           # This file
```

## Dependencies

* `flutter`
* `font_awesome_flutter`
