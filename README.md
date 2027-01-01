# WeatherApp

A native iOS weather application built with Swift, UIKit, Storyboards and MVC.

## Features
- Search for a city and view current conditions.
- Temperature, feels-like temperature, humidity and wind speed.
- REST API networking using URLSession and Codable.
- Loading and error states; support for light and dark appearance.
- Weather data provided by Open-Meteo.

## Run locally

```bash
git clone https://github.com/Shumail-Shehzad/WeatherApp-Clean.git
cd WeatherApp-Clean
open WeatherApp.xcodeproj
```

Select the WeatherApp scheme and an iPhone simulator in Xcode, then press Run.

An internet connection is required for live Open-Meteo data. Search for a city, check the current conditions, and try an invalid city or a temporarily unavailable connection to observe the error state. The recovered project was built and launched successfully during local verification.

## Launch screen
![Initial city search screen](Screenshots/01-Launch.png)

Built by Shumail Shehzad as part of his native iOS development portfolio.
