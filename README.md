# PyQt5 Weather App

A desktop weather application built with Python and PyQt5. Enter a city name and country code to retrieve the current weather from OpenWeatherMap. A state code is optional and is only used for US locations.

## Features

- Search by city name and two-letter country code, with an optional US state code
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

Enter a city name and its two-letter ISO 3166-1 country code, then select **Get weather**. A state code is optional and only applies to US searches. If you enter a state code but leave the country code blank, the app assumes `US`.

For example, enter `Austin`, `TX`, and `US` to search within a state, or enter `London`, leave the state blank, and enter `GB`.

## How It Works

1. The app reads the city name, optional state code, and country code from their text boxes.
2. It sends `city,state,country` for US searches with a state (for example, `Austin,TX,US`); otherwise, it sends `city,country` (for example, `London,GB`). If the state is provided and the country is blank, the country defaults to `US`.
3. It converts the temperature from Kelvin to Fahrenheit.
4. It maps the weather condition code to an emoji.
5. It displays the temperature, emoji, and description in the window.
