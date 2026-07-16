# Weather App

A beautiful, responsive web application for checking the weather forecast anywhere in the world. 

## Features

- **Current Weather**: View real-time temperature, condition, feels-like temperature, wind speed, pressure, humidity, and UV index.
- **Hourly & Weekly Forecast**: Check the weather trends for the next few hours and the upcoming week.
- **Location Search & Save**: Search for specific cities and save your favorite locations for quick access. 
- **Customizable Units**: Toggle between Celsius and Fahrenheit, as well as km/h and mph.
- **Dark & Light Mode**: Seamlessly switch between dark and light themes to match your preference.

## Tech Stack

- **HTML/CSS/JS**: Core front-end technologies for structure, styling, and logic.
- **Webpack**: Used to bundle the JavaScript and optimize assets.
- **date-fns**: Used for robust date and time formatting.
- **Weather API**: Fetches real-time weather and forecasting data.

## Getting Started

Follow these steps to get the project running locally on your machine.

### Prerequisites

Make sure you have [Node.js](https://nodejs.org/) installed on your machine.

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/TejpalSandhu/Weather-app.git
   cd Weather-app
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Build the project:
   ```bash
   npm run build
   ```
4. Start a local server:
   You can use a simple server like `http-server` to run the project.
   ```bash
   npx http-server dist
   ```

Then, visit the local URL (e.g., `http://127.0.0.1:8080`) in your browser to view the app!

## Scripts

- `npm run build`: Builds the production bundle into the `dist/` directory using Webpack.
- `npm run watch`: Runs Webpack in watch mode for development.

## License

This project is licensed under the ISC License.
