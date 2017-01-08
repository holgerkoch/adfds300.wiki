For tracking the position http://jpmens.net/2016/04/16/a-tiny-esp8266-based-gps-tracker/ https://github.com/jpmens/pico

To reach the low power consumption goal, there are two operation states.

1. the engine of the camper goes on
activate the GPS / GSM modul
send the actual position per mqtt and owntracks.org to a owntracks server.
once the minute, the informationen on the epaper will be refreshed

2. the engine of the camper goes off
    get the weather information for the actual position (http://api.openweathermap.org/data/2.5/forecast/daily?lat=50.984768&lon=11.02988&units=metric&&lang=de&cnt=3&APPID=...)
    mark the actual position on the map
    deactivate the GPS / GSM modul
    once the minute, the informationen on the epaper will be refreshed. After this, the wemos and the epaper enter a sleep state.