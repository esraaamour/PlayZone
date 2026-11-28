# PlayZone – PlayStation Games Store

> **Status:** In Progress

PlayZone is an Android application developed using Java and Android Studio. It provides a simple gaming store interface where users can browse video games, view game details, add games to their shopping cart, and manage cart items.

The project focuses on practicing Android development concepts such as Activities, Fragments, RecyclerView, Adapters, and managing shared data between different screens.

## Screenshots

| Home | Game Details | Cart |
|------|--------------|------|
| ![Home](screenshots/home.png) | ![Details](screenshots/details.png) | ![Cart](screenshots/cart.png) |

## Features

- **Home Screen:** Displays a collection of games using RecyclerView.
- **Search:** Search for games from the Home screen.
- **Game Details:** Shows the selected game's title, category, price, description, and cover image.
- **Shopping Cart:** Allows users to add games to their cart and view selected items.
- **Remove Items:** Remove games from the cart by swiping left or right.
- **Dynamic Total Price:** Automatically calculates the total price of the items in the cart.
- **Cart Badge:** Displays the number of items in the shopping cart.
- **Categories:** Displays available game categories.
- **Bottom Navigation:** Provides navigation between Home, Categories, and Cart screens.

## Technologies Used

- Java
- Android Studio
- Android SDK (Min SDK: 24, Target SDK: 36)
- XML Layouts
- RecyclerView
- Fragments
- Material Components
- Image loading: local drawable resources

## Application Structure

### Activities
- `MainActivity` – Handles bottom navigation and displays the main fragments.
- `DetailActivity` – Displays game details and allows users to add games to the cart.

### Fragments
- `HomeFragment` – Displays the available games and handles game search.
- `CategoriesFragment` – Displays game categories.
- `CartFragment` – Displays cart items, calculates the total price, and handles item removal.

### Adapter
- `GameAdapter` – Binds game data to RecyclerView items and handles game card click events.

### Model
- `Game` – Represents a game with its title, category, price, description, and cover image.

### Utility Classes
- `DummyData` – Provides sample game data and categories.
- `CartManager` – Manages the shopping cart using the Singleton design pattern.

## Shopping Cart

The shopping cart is managed by `CartManager`, which maintains a shared list of selected games.

Users can:
- Add games to the cart.
- View selected games.
- Remove games using swipe gestures.
- View the updated total price.
- See the cart item count in the bottom navigation badge.

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/esraaamour/PlayZone.git
   ```
2. Open the project in **Android Studio**.
3. Wait for Gradle to sync.
4. Run the app on an emulator or a physical device.

## Known Limitations

- The same game can be added to the cart more than once (no duplicate prevention).
- The cart badge update mechanism is not fully reliable yet.
- Game data is static (`DummyData`), with no backend or persistence.

## Future Improvements

- Filter games by category.
- Add user authentication.
- Integrate Firebase for storing game and user data.
- Implement a real checkout process.

## Project Purpose

This project was created to practice Android application development using Java and to understand how different Android components work together to build a simple shopping application.

It demonstrates the use of RecyclerView, custom adapters, fragment navigation, event handling, the Singleton pattern, and shared data management.

## License

This project is licensed under the MIT License.

## Developer

**Esraa Amour**
Developed as an Android development practice project using Java and Android Studio.
