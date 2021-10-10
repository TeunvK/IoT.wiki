# Philips hue <5€

- Ik had Adafruit IO al geïnstalleerd staan dus had ik stap 1 overgeslagen.

- Adafruit IO setup gevolgd en colorpicker aangemaakt. Vrij simpel, geen probleem mee gehad.

- Code (File > Examples > Adafruit IO Arduino > adafruitio_14_ neopixel), settings aangepast ( pixel_pin naar D5 gezet en config.h aangepast). En geprobeerd te verifiëren. 
Hier kwam de eerste foutmelding:

`Arduino: 1.8.9 (Windows 10), Board: "NodeMCU 1.0 (ESP-12E Module), 80 MHz, Flash, Disabled (new aborts on oom), Disabled, All SSL ciphers (most compatible), 32KB cache + 32KB IRAM (balanced), Use pgm_read macros for IRAM/PROGMEM, 4MB (FS:3MB OTA:~512KB), 2, v2 Lower Memory, Disabled, None, Only Sketch, 921600"`

`In file included from C:\Users\teunv\Documents\Arduino\libraries\arduino_651612\src/wifi/AdafruitIO_ESP8266.h:20,`
                 `from C:\Users\teunv\Documents\Arduino\libraries\arduino_651612\src/AdafruitIO_WiFi.h:41,`
                 `from sketch\config.h:33,`
                 `from C:\Users\teunv\Documents\CMD\Jaar 3\IOT\Arduino\Colorpicker\Colorpicker.ino:18:`
`C:\Users\teunv\Documents\Arduino\libraries\arduino_651612\src/AdafruitIO.h:27:10: fatal error: ArduinoHttpClient.h: No such file or directory`
   `27 | #include "ArduinoHttpClient.h"`
      `|          ^~~~~~~~~~~~~~~~~~~~~`
`compilation terminated.`

`exit status 1`
`Error compiling for board NodeMCU 1.0 (ESP-12E Module).`

`This report would have more information with`
`"Show verbose output during compilation"`
`option enabled in File -> Preferences.`

Hieruit haalde ik “No such file or directory” dus ik keek of ik die (ArduinoHttpClient.h) file/directory had en die had ik inderdaad niet. Dus geprobeerd Adafruit te updaten (kon niet, was al up to date). Vervolgens Arduino opnieuw geïnstalleerd (had volgens mij oudere versie ivm het vak Ubicomp). Na installatie de libraries geupdate/opnieuw geïnstalleerd. Toen opnieuw geprobeerd, en toen lukte het. 
Wel zag ik rare tekens in de Serial monitor, maar dit was makkelijk op te lossen met de “hint”: Baud rate.
Toen dit eenmaal gefixed was kon ik de led strip met mijn mobiel van kleur laten veranderen.
Verder ben ik tegen geen problemen aangelopen.  
Voor bronnen/hulpmiddelen heb ik alleen het “Todo 2: Adafruit IO v3 - IoT” document gebruikt.