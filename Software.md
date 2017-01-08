For tracking the position http://jpmens.net/2016/04/16/a-tiny-esp8266-based-gps-tracker/ https://github.com/jpmens/pico

To reach the low power consumption goal, there are two operation states.

### the engine of the camper goes on
* activate the GPS / GSM modul
* send the actual position per mqtt and owntracks.org to a owntracks server
* once the minute, the informationen on the epaper will be refreshed

###the engine of the camper goes off
* get the weather information for the actual position
* mark the actual position on the map
* deactivate the GPS / GSM modul
* once the minute, the informationen on the epaper will be refreshed. After this, the wemos and the epaper enter a sleep state.