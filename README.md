# 💸 Masarify — Personal Expense Manager

![Flutter](https://img.shields.io/badge/Flutter-%2302569B.svg?style=for-the-badge&logo=Flutter&logoColor=white)
![Dart](https://img.shields.io/badge/dart-%2300B4AB.svg?style=for-the-badge&logo=dart&logoColor=white)
![SQLite](https://img.shields.io/badge/sqlite-%23003B57.svg?style=for-the-badge&logo=sqlite&logoColor=white)
![GetX](https://img.shields.io/badge/GetX-8A2BE2?style=for-the-badge)

> **A fully offline, smart, and secure personal finance and expense tracker built with Flutter.**

**Masarify** is an all-in-one financial management solution designed to help users track daily expenses, manage monthly budgets, and analyze spending habits with total privacy and zero internet dependency.

---

## 🌟 Key Features

* **🔐 100% Offline & Secure:** Local registration and login with zero data transmission over the internet.
* **📊 Smart Budget Management:** Dynamic progress indicators and multi-tier alert systems for effective budget tracking.
* **📂 Categorized Expense Tracking:** 8 predefined categories with real-time search, sorting, and filtering capabilities.
* **🎨 Modern Material 3 UI:** Seamless animations, custom dark theme, and bespoke charting visuals.
* **💾 Persistent Storage:** Fast, reliable, and secure local SQLite database integration.

---

## 🛠️ Tech Stack & Libraries

* **Framework:** [Flutter](https://flutter.dev/) (Dart)
* **State Management & Routing:** [GetX](https://pub.dev/packages/get)
* **Local Database:** SQLite (`sqflite`)
* **Design System & Typography:** Material Design 3 / Google Fonts (Cairo)
* **Animations:** `flutter_animate`

---

## 📱 Application Screenshots

Below are the screenshots of the main interfaces, stored locally in the `screens/` directory of the project:

| Splash Screen | Login Screen | Home Screen |
| --- | --- | --- |
| ![Splash](screens/splash.png) | ![Login](screens/login.png) | ![Home](screens/home.png) |

| Add Expense | Budget Overview | Analytics |
| --- | --- | --- |
| ![Add Expense](screens/add_expenses.png) | ![Budget](screens/budget.png) | ![Analytics](screens/budget2.png) |

---

## 👤 My Contributions

As a core contributor to this collaborative project, I was responsible for designing and implementing the following key modules:

### 🗄️ Database Layer

* Added 5 advanced SQL queries to `DatabaseService` for statistics: `getExpensesByCategories`, `getMonthlyExpenses`, `getTopExpenses`, `getCurrentMonthTotal`, and `getTotalExpenses`.
* Utilized `rawQuery` with `GROUP BY` and `SUM()` aggregations for category distribution and monthly expense analytics.
* Implemented budget persistence table (`budgets`) complete with `saveBudget` and `getBudget` operations.
* Applied `Future.wait()` to execute 6 database queries in parallel inside `StatisticsController` for optimal startup performance.

### 🧠 Business Logic

* Built `StatisticsController` to aggregate and transform raw DB records into chart-ready models (`ChartDataPoint`) for Pie and Bar charts.
* Built `BudgetController` featuring a 4-level smart alert system: `safe` / `warning` / `danger` / `over`.
* Implemented spending projection logic: daily average computation, month-end forecast, and days remaining calculations.
* Utilized `FutureBuilder` combined with `Obx` to handle Loading, Error, and Success states cleanly across `HomeScreen`.

### 🎨 UI & Design Systems

* Built `HomeScreen` leveraging `FutureBuilder` for async state handling, alongside a Bottom Navigation Bar and profile bottom sheet.
* Designed the Statistics screen with two custom charts (**Donut Pie Chart** and **Bar Chart**) using `CustomPainter` and `Canvas` — completely free of third-party chart dependencies.
* Built the Budget screen featuring an animated progress bar that dynamically updates its color based on the current alert level.
* Designed the full **Dark Theme** ecosystem using Material 3 with custom color tokens and **Google Fonts (Cairo)** integration.
* Built the `SplashScreen` enhanced with `flutter_animate` entrance sequences.
* Configured all app routes and navigation mechanics using `GetX named routes` and page transitions.

---

## 🧠 Design Patterns & Engineering Concepts

* ✅ **Architecture:** Clean Architecture & MVC Core Pattern
* ✅ **State Management:** Reactive Programming using GetX (`.obs`)
* ✅ **Dependency Injection:** GetX Binding Setup
* ✅ **Design Patterns:** Repository Pattern & Singleton Pattern
* ✅ **Performance Optimization:** Parallel Queries via `Future.wait()`
* ✅ **Custom UI Rendering:** Native Low-Level Drawing with `CustomPainter` & `Canvas`

---

## 🗄️ Database Schema

### 👤 `Users` Table

| Column | Type | Description |
| --- | --- | --- |
| `id` | `INTEGER` | Primary Key |
| `name` | `TEXT` | Unique Username |
| `password` | `TEXT` | Hashed Password |

### 💳 `Expenses` Table

| Column | Type | Description |
| --- | --- | --- |
| `id` | `INTEGER` | Primary Key |
| `user_id` | `INTEGER` | Foreign Key referencing Users |
| `title` | `TEXT` | Expense Title / Description |
| `amount` | `REAL` | Monetary Value |
| `date` | `TEXT` | ISO 8601 Date String |
| `category` | `TEXT` | Expense Category |

### 📊 `Budgets` Table

| Column | Type | Description |
| --- | --- | --- |
| `id` | `INTEGER` | Primary Key |
| `user_id` | `INTEGER` | Foreign Key referencing Users |
| `amount` | `REAL` | Total Monthly Budget Limit |
| `month` | `TEXT` | Target Budget Month/Year |

---

## 🚀 Getting Started

Follow these steps to set up and run the project locally:

1. **Clone the repository:**
```bash
git clone [https://github.com/RzanBash/expense_manager.git](https://github.com/RzanBash/expense_manager.git)

```

2. **Navigate to the project directory:**

```bash
cd expense_manager

```

3. **Install dependencies:**

```bash
flutter pub get

```

4. **Run the application:**

```bash
flutter run

```

---

## 📜 License

This project is distributed under the MIT License. See `LICENSE` for more information.

---

## 👨‍💻 Developer

* **Rzan Salem**
* **GitHub:** [@RzanBash](https://github.com/RzanBash)

---

```

```
