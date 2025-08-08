# 🌤️ Weather Dashboard

A clean, minimal weather dashboard built using **HTML**, **CSS**, and **JavaScript**, that fetches real-time weather data using the **OpenWeatherMap API**.

Live Demo: [Click here to view](https://yourusername.github.io/weather-dashboard/)  
*(Replace with your actual GitHub Pages link)*

---

## 📌 Project Overview

This project is a simple weather web application that allows users to enter a city name and retrieve real-time weather information such as:

- City name
- Current temperature (°C)
- Weather condition (e.g., Clear, Clouds)
- Weather icon
- Humidity (%)
- Wind speed (m/s)

Built using vanilla JavaScript with the `fetch` API (using `async/await`) for data retrieval. The user interface is styled with modern CSS and structured using HTML5.

---

## 🔍 Requirement Analysis

### 📥 Input:
- **City name** (text input by the user)

### 📤 Output (Display):
- 🌇 City name
- 🌡️ Temperature in Celsius
- 🌤️ Weather condition description
- 🖼️ Weather icon
- 💧 Humidity
- 🍃 Wind speed
- ⚠️ Error message for invalid city names or network issues

---

## 🎨 Design

The UI consists of a responsive **Weather Card** that presents weather data in a clean and modern layout. The card is centered and styled using a light color palette for a pleasant user experience.


---

## 🧩 Modular Plan

### `index.html`
- HTML layout and structure
- Links to `styles.css` and `app.js`

### `styles.css`
- Responsive layout
- Clean, modern styling
- Input/button/card design

### `app.js`
- Handles user input
- Makes API call to OpenWeatherMap using `fetch` and `async/await`
- Parses and updates DOM with response
- Displays errors for invalid input

---

## 🚀 How to Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/weather-dashboard.git
   cd weather-dashboard
