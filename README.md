# PyQt5 Weather App

A desktop weather application built with Python and PyQt5. Enter a city name to retrieve the current weather from OpenWeatherMap.

## Features

- Search by city name and two-letter country code
- Display temperature in Fahrenheit
- Display a weather description
- Display an emoji that matches the weather condition
- Show clear messages for API, network, timeout, and redirect errors

## Requirements

- Python 3.10 or newer
- PyQt5
- Requests

Install the required packages with:

```bash
pip install -r requirements.txt
```

## API Key Setup

This program uses the OpenWeatherMap API.

1. Create an account at <https://openweathermap.org/>.
2. Generate an API key.
3. Set the key as an environment variable instead of placing it in source code.

macOS or Linux:

```bash
export OPENWEATHER_API_KEY="your-api-key"
```

Windows Command Prompt:

```bat
set OPENWEATHER_API_KEY=your-api-key
```

Windows PowerShell:

```powershell
$env:OPENWEATHER_API_KEY="your-api-key"
```

## Running the App

Open a terminal in this folder and run:

```bash
python main.py
```

Enter a city name and its two-letter ISO 3166-1 country code, then select **Get weather**.
For example, enter `London` and `GB`.

## How It Works

1. The app reads the city name and country code from their text boxes.
2. It sends a request with the location query formatted as `city,country code` (for example, `London,GB`).
3. It converts the temperature from Kelvin to Fahrenheit.
4. It maps the weather condition code to an emoji.
5. It displays the temperature, emoji, and description in the window.
