<div align="center">

# 🌤️ Weather App

A beautiful, responsive web application for checking the weather forecast anywhere in the world.

[![Live Demo](https://img.shields.io/badge/Live-Demo-brightgreen.svg?style=for-the-badge)](https://tejpalsandhu.github.io/Weather-app/)
[![License: ISC](https://img.shields.io/badge/License-ISC-blue.svg?style=for-the-badge)](https://opensource.org/licenses/ISC)
[![Webpack](https://img.shields.io/badge/Webpack-8DD6F9?style=for-the-badge&logo=Webpack&logoColor=white)](#)
[![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E)](#)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](#)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](#)

</div>

<br />

## ✨ Features

- 🌡️ **Current Weather**: View real-time temperature, condition, feels-like temperature, wind speed, pressure, humidity, and UV index.
- 📅 **Hourly & Weekly Forecast**: Check the weather trends for the next few hours and the upcoming week.
- 🔍 **Location Search & Save**: Search for specific cities and save your favorite locations for quick access. 
- 📐 **Customizable Units**: Toggle between Celsius/Fahrenheit and km/h/mph.
- 🌓 **Dark & Light Mode**: Seamlessly switch between dark and light themes to match your preference.

## 🛠️ Tech Stack

- **Core**: HTML5, CSS3, JavaScript
- **Bundler**: Webpack
- **Date Utilities**: date-fns
- **Data Source**: Weather API

## 🚀 Getting Started

Follow these steps to get the project running locally on your machine.

### Prerequisites

Make sure you have [Node.js](https://nodejs.org/) installed on your machine.

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/TejpalSandhu/Weather-app.git
   cd Weather-app
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Build the project:**
   ```bash
   npm run build
   ```

4. **Start a local server:**
   ```bash
   npx http-server dist
   ```

Then, visit `http://127.0.0.1:8080` in your browser to view the app!

## 📜 Scripts

| Script | Description |
|---|---|
| `npm run build` | Builds the production bundle into the `dist/` directory using Webpack. |
| `npm run watch` | Runs Webpack in watch mode for development. |
| `npm run deploy`| Deploys the `dist/` folder to GitHub Pages. |

## 📁 Project Structure

```text
Weather-app/
├── dist/                # Production build output
│   ├── assets/          # Icons, images, and other static files
│   ├── css/             # Stylesheets
│   ├── js/              # Compiled JavaScript bundles (main.js)
│   └── index.html       # Main HTML file
├── src/                 # Source code
│   └── index.js         # Main application logic
├── package.json         # Project dependencies and scripts
├── webpack.config.js    # Webpack configuration
└── README.md            # Project documentation
```

## 📄 License

This project is licensed under the ISC License.
