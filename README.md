# WeatherApp

A simple Android weather app example demonstrating UI interaction with button clicks and displaying sample weather data.

## Features

- Enter a city name and simulate a weather search (currently shows sample data).
- Display weather items with date, temperature, pressure, humidity, and weather icon.
- Handles button click and long-click events with Toast messages and UI updates.

## Project Structure

- `MainActivity.kt` — Main activity containing UI logic and click listeners.
- `activity_main.xml` — Layout file for the main screen.
- `weather_item.xml` — Layout file for individual weather items in the list.
- `AndroidManifest.xml` — Application manifest with permissions and activity declaration.

## Setup & Run

1. Open the project in **Android Studio**.
2. Make sure your SDK versions are set properly in `build.gradle`.
3. Sync the project with Gradle (click the elephant icon or use menu).
4. Connect an Android device or start an emulator.
5. Click the **Run** button to build and launch the app.

## Dependencies

- Kotlin Standard Library
- AndroidX AppCompat
- ConstraintLayout

## Notes

- The weather data shown is static sample data for demonstration.
- Weather icons are vector assets named `ic_sunny`, `ic_rainy`, `ic_cloudy`, and `ic_snowy`.
- You can extend this app to fetch real weather data from an API.



---

Feel free to customize and expand this README as your project grows!
