# 🛒 Shopping List App

A clean and practical grocery shopping list app built with Flutter. Add items with categories and quantities, remove what you've picked up, and never lose your list — everything is stored live on Firebase!

---

## 🎬 Demo

https://github.com/user-attachments/assets/886e8b72-25ec-40e3-a231-43956821030f

---

## ✨ Features

* ➕ Add grocery items with a name, quantity, and category
* 🗑️ Remove items by swiping
* 🏷️ Items are color-coded by category (Vegetables, Dairy, Meat, etc.)
* ☁️ Real-time data persistence via **Firebase Realtime Database**
* 🔄 Data is fetched fresh from Firebase on every app launch
* 📋 Clean list view showing item name, category, and quantity

---

## 🏗️ Project Structure

```
lib/
├── main.dart                    # App entry point
├── data/
│   ├── categories.dart          # Predefined grocery categories with colors
│   └── secrets.dart             # Firebase URL (gitignored — not pushed to GitHub)
├── models/
│   ├── category.dart            # Category model (name + color)
│   └── grocery_item.dart        # Grocery item model (id, name, quantity, category)
└── widgets/
    ├── grocery_list.dart        # Main screen — list view, Firebase fetch & delete
    └── new_item.dart            # Add item form — name, quantity, category picker
```

---

## 🔥 Firebase Setup

This app uses **Firebase Realtime Database** via HTTP requests (no Firebase SDK).

1. Go to [Firebase Console](https://console.firebase.google.com/) and create a project
2. Enable **Realtime Database** and set rules to allow read/write
3. Copy your database URL (e.g., `https://your-project-default-rtdb.firebaseio.com/`)
4. Replace the database URL in `grocery_list.dart` and `new_item.dart`:
   ```dart
   final url = Uri.https('your-project-default-rtdb.firebaseio.com', 'shopping-list.json');
   ```

---

## 🛠️ Built With

* [Flutter](https://flutter.dev/) — cross-platform UI framework
* [Dart](https://dart.dev/) — programming language
* [Firebase Realtime Database](https://firebase.google.com/products/realtime-database) — cloud data storage
* [http](https://pub.dev/packages/http) package — for REST API calls to Firebase

---

> *Your groceries, always in sync.* 🛍️
