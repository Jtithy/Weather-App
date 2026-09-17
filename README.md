# 🌤️ Weather App

A simple and responsive **Weather App** built with **HTML, CSS, and Vanilla JavaScript**. The application uses the **OpenWeatherMap API** to retrieve real-time weather information for a searched city and presents the results through a clean and user-friendly interface.

## ✨ Features

* 🌍 Search weather by city name
* 🌡️ Display current temperature in Celsius
* ☁️ Display current weather conditions
* 💧 Display humidity percentage
* 💨 Display wind speed
* 🔍 Search using a button
* ⌨️ Search using the Enter key
* ⚠️ Handles invalid or unavailable city names
* 📱 Simple and responsive interface

## 🛠️ Technologies Used

* **HTML5** — Application structure
* **CSS3** — Styling and layout
* **JavaScript** — Application logic and API integration
* **OpenWeatherMap API** — Weather data

The repository contains three main files: `index.html`, `style.css`, and `script.js`.

## 📂 Project Structure

```text
Weather-App/
│
├── index.html
├── style.css
├── script.js
└── README.md
```

## ⚙️ How It Works

1. Enter the name of a city in the search box.
2. Click the **Search** button or press **Enter**.
3. JavaScript sends a request to the OpenWeatherMap API.
4. The API returns the city's current weather information.
5. The application displays:

   * City name
   * Temperature
   * Weather description
   * Humidity
   * Wind speed

The application requests weather data using metric units and displays the temperature in **°C**.

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Jtithy/Weather-App.git
```

### 2. Navigate to the Project

```bash
cd Weather-App
```

### 3. Configure the API Key

Open:

```text
script.js
```

Locate:

```javascript
const API_KEY = "Key";
```

Replace `"Key"` with your own **OpenWeatherMap API key**.

### 4. Run the Application

Since this is a front-end project, you can open:

```text
index.html
```

directly in your browser.

For a better development experience, you can also use **VS Code Live Server**.

## 📡 API

This project uses the **OpenWeatherMap Current Weather API** to retrieve weather information based on the city entered by the user.

The request uses:

```text
https://api.openweathermap.org/data/2.5/weather
```

with metric units for Celsius temperature.

## 🎯 Learning Objectives

This project demonstrates practical concepts in:

* DOM manipulation
* JavaScript event handling
* Asynchronous programming
* `fetch()` API
* REST API integration
* JSON data processing
* Error handling
* HTML/CSS interface design
* User input validation

## 🔮 Future Improvements

Possible improvements include:

* 📍 Automatic location detection
* 📅 Multi-day weather forecasts
* 🌅 Sunrise and sunset information
* 🌧️ Weather icons and animations
* 🌙 Dark mode
* 📱 Improved mobile responsiveness
* ⭐ Favorite cities
* 🌡️ Celsius/Fahrenheit conversion
* 📊 Detailed weather statistics

## 👨‍💻 Author

**Jeb-Un-Nesa Tithy**

GitHub: [@Jtithy](https://github.com/Jtithy)

## 📄 License

This project is intended for educational and learning purposes.
