# Flutter Weather App

A Flutter app for looking up current weather by city through OpenWeatherMap.

## Features

- Search by city name, such as Dhaka or New York
- See current temperature in Celsius, conditions, humidity, and wind speed
- View sunrise and sunset times
- Display Lottie animations for rain, sunshine, snow, and clouds

## Run locally

Install Flutter and set up a device or emulator. Configure the weather service in `lib/services/weather_services.dart` with your own [OpenWeatherMap API key](https://openweathermap.org/api) for local testing. Keep the key out of commits.

```sh
git clone https://github.com/meahadi-hasan10/weather-app.git
cd weather-app
flutter pub get
flutter run
```

The app requires an internet connection to retrieve current conditions.

## Project structure

| Path | Purpose |
| --- | --- |
| `lib/main.dart` | Flutter application entry point |
| `lib/home_screen.dart` | Search form, loading state, and error messages |
| `lib/services/weather_services.dart` | OpenWeatherMap requests |
| `lib/weather_card.dart` | Weather details and condition animations |
