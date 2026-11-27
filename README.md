# Reviews App <a name="about-project"></a>

Android application built with Kotlin and Jetpack Compose that demonstrates consuming a REST API using Retrofit and Kotlin Serialization. The application allows users to create, view, update, and delete reviews through a modern multi-screen interface powered by Jetpack Compose Navigation, ViewModel, Repository pattern, and StateFlow.

## 🛠️ Built With

- **Language:** Kotlin
- **UI Toolkit:** Jetpack Compose
- **Architecture:** MVVM (Model-View-ViewModel)
- **Navigation:** Navigation Compose
- **Networking:** Retrofit 3
- **Serialization:** Kotlinx Serialization
- **State Management:** StateFlow & Compose State
- **Dependency Pattern:** Repository Pattern
- **Design System:** Material Design 3
- **Development Environment:** Android Studio
- **SDK:** Android SDK (Minimum SDK 26)

---

### Key Features <a name="key-features"></a>

- ✅ Load reviews from a remote REST API
- ✅ Create new reviews
- ✅ Edit existing reviews
- ✅ Delete reviews with confirmation dialog
- ✅ View all reviews in a scrollable list
- ✅ Real-time UI updates using StateFlow
- ✅ MVVM architecture with Repository layer
- ✅ Retrofit integration for networking
- ✅ JSON serialization using Kotlinx Serialization
- ✅ Navigation between multiple screens
- ✅ Material Design 3 user interface
- ✅ Error handling for network and API failures

---

## 💻 Getting Started <a name="getting-started"></a>

To get a local copy up and running, follow these steps.

### Prerequisites

Before running this project, make sure you have:

- Android Studio installed
- Android SDK configured
- Kotlin support enabled
- Android Emulator or a physical Android device
- Internet connection
- JDK 11 or later

### Setup

Clone this repository:

```sh
git clone https://github.com/AbigiyaTY/reviewsapp.git
```

Navigate to the project directory:

```sh
cd reviewsapp
```

### Install

Open the project in Android Studio:

```text
File → Open → Select Project Folder
```

Allow Android Studio to synchronize and download all required Gradle dependencies.

### Dependencies

The project uses Jetpack Compose, Navigation Compose, Retrofit, and Kotlin Serialization:

```kotlin
implementation("androidx.lifecycle:lifecycle-viewmodel-compose")
implementation("androidx.navigation:navigation-compose:2.9.6")

implementation("com.squareup.retrofit2:retrofit:3.0.0")
implementation("com.squareup.retrofit2:converter-kotlinx-serialization:3.0.0")

implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:1.8.0")
```

### Permissions

The application requires Internet access permission in `AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

### API Endpoint

The application communicates with the Reviews API:

```text
https://utbreviewsapi.azurewebsites.net/
```

Available operations:

- GET all reviews
- GET review by ID
- POST new review
- PUT update review
- DELETE review

### Project Structure

```text
com.example.reviewsapp
│
├── data
│   ├── model
│   │   └── Review.kt
│   │
│   ├── remote
│   │   ├── ReviewApi.kt
│   │   └── RetrofitInstance.kt
│   │
│   └── repository
│       └── ReviewRepository.kt
│
├── ui
│   ├── navigation
│   │   └── ReviewNavHost.kt
│   │
│   ├── screen
│   │   ├── reviewlist
│   │   │   └── ReviewListScreen.kt
│   │   │
│   │   └── reviewform
│   │       └── ReviewFormScreen.kt
│   │
│   ├── viewmodel
│   │   ├── ReviewViewModel.kt
│   │   └── ReviewViewModelFactory.kt
│   │
│   └── theme
│
└── MainActivity.kt
```

### Usage

This project demonstrates:

- Consuming REST APIs in Android applications
- JSON serialization and deserialization
- Creating a networking layer with Retrofit
- Implementing Repository Pattern
- Managing UI state with StateFlow
- Building reactive user interfaces with Jetpack Compose
- Navigating between screens using Navigation Compose
- CRUD (Create, Read, Update, Delete) operations
- MVVM architecture best practices
- Material Design 3 components

### Application Flow

```text
App Launch
    ↓
Review List Screen
    ↓
Load Reviews From API
    ↓
View Existing Reviews
    ↓
Add New Review / Edit Existing Review
    ↓
Save Changes
    ↓
Refresh Review List
```

---

## 🤝 Contributing <a name="contributing"></a>

Contributions, issues, and feature requests are welcome!

Feel free to fork this repository and submit a pull request.
