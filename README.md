# Project Structure

```
├── app
│   ├── src
│   │   ├── main
│   │   │   ├── java
│   │   │   │   └── com.example.app
│   │   │   │       ├── MainActivity.kt        // Entry point for the app
│   │   │   │       ├── di                     // Dependency Injection modules (e.g., Hilt/Koin)
│   │   │   │       │   └── AppModule.kt
│   │   │   │       ├── data                   // Data Layer
│   │   │   │       │   ├── local              // Local data sources (e.g., Room)
│   │   │   │       │   ├── remote             // Remote data sources (e.g., Retrofit)
│   │   │   │       │   └── repository         // Repository implementation
│   │   │   │       ├── domain                 // Domain Layer (optional, for complex logic)
│   │   │   │       │   ├── model              // Domain models
│   │   │   │       │   └── usecase            // Use cases (business logic)
│   │   │   │       └── ui                     // UI Layer
│   │   │   │           ├── screenName         // Package for a specific screen or feature
│   │   │   │           │   ├── ScreenNameScreen.kt   // Composable for the screen
│   │   │   │           │   └── ScreenNameViewModel.kt // ViewModel for the screen
│   │   │   │           ├── components         // Reusable composables
│   │   │   │           ├── navigation         // Navigation graphs and routes
│   │   │   │           └── theme              // App theme, colors, and typography
```

---

### 📂 Layers Explanation

* **di/** → Dependency injection setup (Hilt, Koin, etc.)
* **data/** → Handles data sources (local DB, remote API) and repositories
* **domain/** → Business logic layer with models and use cases
* **ui/** → Composables, ViewModels, navigation, and theming
