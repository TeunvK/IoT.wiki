# Philips hue <5€

- Already has Adafruit installed, so I skipped step 1.

- Followed Adafruit IO setup and created the colorpicker. Fairly straight forward, didn't run into any problems.

- Code (File > Examples > Adafruit IO Arduino > adafruitio_14_ neopixel), changed settings ( pixel_pin to D5 and edited config.h). 
Tried to verify. 
First error:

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

Noticed the “No such file or directory”, so I checked if the ArduinoHttpClient.h file existed, and as expected it didn't. After that I tried updating Adafruit, but it was already up to date. So I reïnstalled Arduino (had an older version because of the Ubicomp class). After installation I updated / reinstalled the libraries. Following this I restarted Arduino. After doing this I tried to verify again and it worked.

I encountered some weird characters in my Serial monitor, but simply by changing the Baud rate this was fixed.

As for sources I've only used the “Todo 2: Adafruit IO v3 - IoT” document.