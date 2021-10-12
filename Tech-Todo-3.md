# Manual

## Setting up the bot  
- Step 1: Install Telegram (already had it installed).
- Step 2: Search for @BotFather in your contacts.
- Step 3: Execute the /newbot (in Telegram)
- Step 4: Give your bot a name, I named mine espBot.
- Step 5: Give it a username (it must end in 'bot'). I named mine 'techtodo_esp8266_Bot'  
this will give you your API token, save this.
- Step 6: Install this [Arduino Telegram Bot](https://github.com/witnessmenow/Universal-Arduino-Telegram-Bot) library  
you can install it as a .zip then in arduino:  **Sketch** > **Include Library** > **Add .ZIP Library**
- Step 7: Install this [Arduino Json](https://github.com/bblanchon/ArduinoJson) library.  




# Own process + Errors

Step 1 was to collect data, find tutorials

google search (from slide) [Telegram](https://www.google.com/search?safe=active&sxsrf=ACYBGNSna_ua5Qesj4lXYM1NRjDTauAqhA%3A1570473488927&ei=EIabXfGQOJL4wAKJh6DADg&q=telegram+on+esp8266&oq=telegram+on+esp8266&gs_l=psy-ab.3..0i8i30.8452.8452..9031...0.0..0.49.49.1......0....1..gws-wiz.akyAm4U4J44&ved=0ahUKEwjx2L7T5YrlAhUSPFAKHYkDCOgQ4dUDCAs&uact=5)

Found [this](https://www.instructables.com/Telegram-Bot-With-ESP8266/) link.  
[This](https://randomnerdtutorials.com/telegram-control-esp32-esp8266-nodemcu-outputs/) link.  
And [this](https://create.arduino.cc/projecthub/akarsh98/controlling-esp8266-using-telegram-messaging-app-a2afe7) link.  
  
I will be following [this](https://create.arduino.cc/projecthub/akarsh98/controlling-esp8266-using-telegram-messaging-app-a2afe7) and [this](https://randomnerdtutorials.com/telegram-control-esp32-esp8266-nodemcu-outputs/) tutorial.

I followed some steps from both tutorials, ended up follow the bot setup from [this](https://create.arduino.cc/projecthub/akarsh98/controlling-esp8266-using-telegram-messaging-app-a2afe7) tutorial and installing the "Universal Telegram Bot Library" and the "ArduinoJson" libraries from the other tutorial.
After that I used the **File** > **Examples** > **UniversalTelegramBot** > **ESP8266** > **FlashLED**
- Changed WIFI SSID and PASSWORD to matched those of my Hotspot.
- Entered my Telegram Bot API at the BOT_TOKEN.

Tried to verify it, it worked.
Uploading it to my esp board also worked.
Went into Telegram and tried /ledon, which turned on the builtin led and /ledoff turned it off again.
So this process of setting up the bot worked without getting any errors.


After that I continued in the same file (FlashLED) and opened up 2 other files to help me connect the led strip:  
- **File** > **Examples** > **Adafruit NeoPixel** > **simple**
- **File** > **Examples** > **Adafruit IO Arduino** > **adafruitio_14_neopixel**  

With those files I managed to add some code to the FlashLED file.
1. 1st I included the neopixel library `#include <Adafruit_NeoPixel.h>`
2. Then I defined the pin, the amount of lights and declared the strip  
   `#define PIXEL_PIN D5    //Pin where the pixel is connected to`  
   `#define NUMPIXELS 14    // Amount of pixels on led strip`  
   `#define PIXEL_TYPE    NEO_GRB + NEO_KHZ800`  
   `Adafruit_NeoPixel pixels = Adafruit_NeoPixel(NUMPIXELS, PIXEL_PIN, PIXEL_TYPE);`
3.  I added code at the /ledon and /ledoff to turn the led strip on and off:  
  ![code_img](https://raw.githubusercontent.com/TeunvK/IoT/main/Images/code_1.png)
4. As last I added the init in the setup  
  `pixels.begin();`  
  `pixels.show();`  

After that I tried to run it.  
And it worked.  
/ledon turned the ledstrip on, however /ledoff didn't turn it back off.  
So I looked back at the other 2 files I used as reference and noticed I missed some comments about the `pixels.show();` function  
"// Send the updated pixel colors to the hardware."
So I added that function to my /ledoff statement  
![code_img2](https://raw.githubusercontent.com/TeunvK/IoT/main/Images/code_2.png)  
and now it works!  

Tried to change the colors of the led strip  
![code_img3](https://raw.githubusercontent.com/TeunvK/IoT/main/Images/code_3.png)  
this didn't work, so I looked at my code and tried setting the color to the updated COLOR variable again.  
![code_img4](https://raw.githubusercontent.com/TeunvK/IoT/main/Images/code_4.png)  
And this worked.
 
