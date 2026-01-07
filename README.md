# City Information App

A simple web application that displays information about any city in the world.

## Features

- Search for any city by name
- View current date and time in the city
- View current temperature
- View latitude and longitude coordinates

## How to Use

1. Open `index.html` in your web browser
2. Type the name of a city in the input field
3. Click "Search" or press Enter
4. View the city information displayed below

## Technology

- Pure HTML, CSS, and JavaScript (no frameworks required)
- Uses free Open-Meteo APIs (no API key needed):
  - Geocoding API for city coordinates
  - Weather API for temperature data

## Running the App

Simply open the `index.html` file in any modern web browser. No installation or setup required.

Alternatively, you can serve it with a simple HTTP server:

```bash
# Using Python 3
python -m http.server 8000

# Using Node.js
npx http-server
```

Then open `http://localhost:8000` in your browser.