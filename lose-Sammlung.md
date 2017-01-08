Projekt - Wohnmobil Display
===========================

Erfassung und Anzeige von:
* Füllstand, Spannung und Ampere (+/-) der Starter und Aufbau Batterie
	- Aktualisierung 1 Minute
	- Icon: https://www.google.de/search?q=icon+batterie&tbm=isch&tbo=u&source=univ&sa=X&ved=0ahUKEwi5jtus3cvQAhVBlRQKHcX2D3UQ7AkILQ&biw=1280&bih=633
* Füllstand des Wassertanks
	- Aktualisierung 1 Minute
	- Icon:
* Warnung Abwassertank
	- Aktualisierung 1 Minute
* Uhrzeit über GPS
* D+ Signal
* Landstrom
* Temperatur
	- Innen / Außen
	- Kühlschrank / Froste
* Wetter / Standort (Namen des Ortes)
	- Aktualisierung wenn Wagen 2h lang eine neue Position mit signifikanter Positionsänderung erreicht hat, ansonsten aller 12h
	- Transfervolumen sparen, bei forecast 15KB pro Anfrage, bei 2 am Tag macht das 1 MB im Monat
	- Infos über GPS Koordinaten über openweathermap.org
		http://api.openweathermap.org/data/2.5/forecast?lat=50.984768&lon=11.02988&units=metric&APPID=dac10dd20cb1fae5d747d72af70...
		40 Datensätze, aller 3h (3Uhr, 6 Uhr, 9 Uhr usw.), macht exakt 5 Tage
		http://api.openweathermap.org/data/2.5/forecast/daily?lat=50.984768&lon=11.02988&units=metric&&lang=de&cnt=3&APPID=dac10dd20cb1fae5d747d72af70...
		daily für heute, morgen, übermorgen: das macht 1k
	- https://www.arduino.cc/en/Tutorial.WiFi101WeatherAudioNotifier
	- Icon: http://adamwhitcroft.com/climacons/
* GSM: online und Signalstärke
			
			
Linksammlung:
=============
GPS
http://www.pollin.de/shop/dt/MDIzNzkyOTk-/Bauelemente_Bauteile/Entwicklerboards/Raspberry_Pi/Raspberry_Pi_Erweiterung_MICROSTACK_GPS.html?gclid=CJHn3bakr84CFRI6GwodxpcFGw

https://raspberry.tips/raspberrypi-tutorials/gps-modul-mit-dem-raspberry-pi-ortung-und-navigation/

http://tutorials-raspberrypi.de/raspberry-pi-gps-ortung-navigation/

https://www.modmypi.com/blog/raspberry-pi-gps-hat-and-python



> GeoDB
> http://www.geonames.org
> 
> Luftdruck
> https://www.kompf.de/weather/pibaro.html
> 
> 
> 
>> http://www.watterott.com/de/ACS714-Current-Sensor-Carrier-30-to-30A
>> 
>> https://de.m.wikipedia.org/wiki/Spannungsteiler
>> 
>> http://forum.arduino.cc/index.php?topic=55612.105
>> 
>> http://www.elv.de/pcduino.html
>> 
>> http://www.forum-raspberrypi.de/Thread-spannung-messen-mit-dem-raspberry
>> 
>> http://erik-bartmann.de/component/attachments/download/21.html
>> 
>> https://github.com/pi-yacht-monitor/pi-yacht-monitor/wiki
>> 
>> http://www.marcleleisure.co.uk/store/pdf/cbe_PC100_drawing_STD_Version.pdf
>> 
>> http://www.carthagomobil.de/viewtopic.php?t=2680
>> 
>> http://www.cbe.it/en/control-panels-2/
>> 
>> Abdeckung
>> http://www.cbe.it/en/r430-c/r430-c/
>> 
>> http://www.promobil.de/forum/threads/38048-Carthago-Control-Panel-Neu-und-digital-auch-besser