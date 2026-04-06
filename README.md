# 💾 SwiftUI @AppStorage Example

A SwiftUI demo showing how to persist simple user preferences across app launches using `@AppStorage` — the SwiftUI wrapper around `UserDefaults`.

---

## 🤔 What this is

This project demonstrates `@AppStorage` for lightweight persistence: saving and reading strings, booleans, and integers from `UserDefaults` directly from SwiftUI views. It covers how `@AppStorage` triggers view re-renders when values change, making it a drop-in replacement for `@State` when you need persistence.

## ✅ Why you'd use it

- **@AppStorage** — persists values across app launches with a one-line property wrapper
- **UserDefaults bridge** — shows the relationship between `@AppStorage` keys and `UserDefaults`
- **Reactive updates** — the view automatically re-renders when stored values change
- **Dark mode toggle, name fields, onboarding flags** — practical use-case examples

## 📺 Watch on YouTube

[![Watch on YouTube](https://img.shields.io/badge/YouTube-Watch%20the%20Tutorial-red?style=for-the-badge&logo=youtube)](https://youtu.be/ioKgvLOGuK8)

> This project was built for the [NoahDoesCoding YouTube channel](https://www.youtube.com/@NoahDoesCoding97).

---

## 🚀 Getting Started

### 1. Clone the Repo
```bash
git clone https://github.com/NDCSwift/SwiftUI-AppStorageExample.git
cd SwiftUI-AppStorageExample
```

### 2. Open in Xcode
- Double-click `AppStorageExample.xcodeproj`

### 3. Set Your Development Team
In Xcode: **TARGET → Signing & Capabilities → Team**

### 4. Update the Bundle Identifier
Change `com.example.MyApp` to a unique identifier (e.g., `com.yourname.AppStorageExample`).

---

## 🛠️ Notes

- `@AppStorage` is great for small preference values; use SwiftData or Core Data for structured/relational data.
- If you see a code signing error, check that Team and Bundle ID are set.

## 📦 Requirements

- iOS 16+
- Xcode 15+
- Swift 5.9+

---

📺 [Watch the guide on YouTube](https://youtu.be/ioKgvLOGuK8)
