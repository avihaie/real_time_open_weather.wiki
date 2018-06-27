# **Welcome to the real_time_open_weather wiki!**
Access current weather data for any location on Earth including over 200,000
cities!

Current weather is frequently updated based on global models and data from more
than 40,000 weather stations.

This app is Implemented in Python v3.6.

There is 2 way's to use this app :
1) You can either call the current_city_weather.py module and get the real-time data via another python module.
2) You can call current_city_weather.py via terminal.

**FIRST BEFORE YOU START !**

Get your api_key by free registration to open weather site "http://api.openweathermap.org"


**Usage via CLI:**

 python3 /home/aefrat/course_project/current_city_weather.py --help                                                                                                                    
usage: current_city_weather.py [-h]
                               city_name {kelvin,celsius,fahrenheit} api_key

positional arguments:
  city_name             city name in small letters
  {kelvin,celsius,fahrenheit}
                        temperature units kelvin or celsius or fahrenheit
  api_key               api_key you get when signing in to the openweathermap
                        site

optional arguments:
  -h, --help            show this help message and exit

**Example via terminal CLI :**

"current_city_weather.py "tel aviv" celsius 0e0ab2271488dc844f64ead7184b5bbb                                                                      
Weather report for tel aviv:
Temperature is at 26.18 celsius
Humidity is 95%
Wind is at 6.02 speed meaning moderate breeze
Air pressure is 1016.1 hPa
Clouds coverage is 68% meaning broken clouds


**Example of usage via import to another module: **
`
"""
Call current_city_weather for use and pleasure :)

Insert the following inputs:
1) Requested city name
2) Temperature unit with the following choice allowed: "kelvin", "celsius",
   "fahrenheit"
3) Api key given from the site "http://api.openweathermap.org" after
   registration(free)

For Example I chose, but feel free to change to whatever you require:
city_name = "tel aviv"
temp_units = "celsius"
api_key = "0e0ab2271488dc844f64ead7184bbbb"
"""
import current_city_weather

city_name = "tel aviv"
temp_units = "celsius"
api_key = "0e0ab2271488dc844f64ead7184bbbb"

current_city_weather.run(city_name=city_name, units=temp_units, api_key=api_key)
`
