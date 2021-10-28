# Smart-Lock
## Making a connection and sending data to a data base with a ESP8266 board.

## Setting up Arduino

Start off by installing Arduino.  
You can do so via this [link](https://www.arduino.cc/en/software).  

After installing Arduino, open it up and go to: File > Preferences  
Here you want to paste "http://arduino.esp8266.com/stable/package_esp8266com_index.json" in the Additional Boards Manager URLs.  
Then go to "Tools > Boards > Board manager" and search for ESP8266.  
  
Go to "Sketch > Library > Manage libraries"  
And search for:  
Firebase Arduino Client Library for ESP8266 and ESP32  
install the latest version (2.5.4)  


## Setting up Firebase

Go to [Firebase](https://firebase.google.com/) and create a new project.  
  
![fb_1](https://raw.githubusercontent.com/TeunvK/IoT/main/Images/fb_1.png)  
  
Choose the settings you like (google analytics is not needed).  
  
![fb_2](https://raw.githubusercontent.com/TeunvK/IoT/main/Images/fb_2.png)  
  
Great, the project is ready!  
  
Now head on over to Realtime database and click on "Create database"  
You should see the following image  
  
![fb_4](https://raw.githubusercontent.com/TeunvK/IoT/main/Images/fb_4.png)  
  
Choose the option “Start in test mode”  
  
Next head to "Authentication" in the left menu and choose **Anonymous**, we will be using this for test purposes.  
Once you have the database set up, head back to Arduino.  
  
## Setting up the code
Navigate to:  
File > Examples > Firebase Arduino Client Library for ESP8266 and ESP32 > RTDB > Basic
Then in your code, define your WiFi credentials (I used my hotspot)  
`#define WIFI_SSID "Hutsput"`  
`#define WIFI_PASSWORD "ijsthee8"`  
  
Also define your API key  
You can get this key by going to Project Overview > Project settings > Service accounts > Database secrets
and copying your secret token (key).  
  
![fb_8](https://raw.githubusercontent.com/TeunvK/IoT/main/Images/fb_8.png)  
  
`#define API_KEY "Your_secret_key_here"`
  
Then as last define your database url  
which you can find in your realtime database  
  
![fb_9](https://raw.githubusercontent.com/TeunvK/IoT/main/Images/fb_9.png)  
  
Copy this link, but make sure to leave the https:// and the / on the end of the link.  

![fb_10](https://raw.githubusercontent.com/TeunvK/IoT/main/Images/fb_10.png)  
  
Then paste it in your Arduino  
`#define DATABASE_URL "smart-lock-a0fa1-default-rtdb.firebaseio.com"`  
  
After this scroll down and paste this code in the loop just above the count++  
   ` if (Firebase.RTDB.setInt(&fbdo, "test/int", count)){`  
    `  Serial.println("PASSED");`  
     ` Serial.println("PATH: " + fbdo.dataPath());`  
      `Serial.println("TYPE: " + fbdo.dataType());`  
    `}`  
    `else {`  
    `  Serial.println("FAILED");`  
     ` Serial.println("REASON: " + fbdo.errorReason());`  
    `}`  
  
It should look something like this  
  
![fb_12](https://raw.githubusercontent.com/TeunvK/IoT/main/Images/fb_12.png)  
  
## Problems and errors I encountered
  

![err_1](https://raw.githubusercontent.com/TeunvK/IoT/main/Images/err_1.png)  
  
This was the first error I encountered so I tried with a newer installation of firebase, since this one was kind of old.
I downloaded version 2.5.4 from [here](https://www.arduino.cc/reference//en/libraries/firebase-arduino-client-library-for-esp8266-and-esp32/)  
  
I tried to run it, but got a new error  

![err_2](https://raw.githubusercontent.com/TeunvK/IoT/main/Images/err_2.png)  
  
Since I was still using the other "example" I changed to one of the new examples “basic” (under RTDB).  
  
I tried adding some of my own code to it  
  
`Firebase.setInt("logs/num", 11);`  
`if(Firebase.failed())`  
`{`  
`Serial,println(Firebase.error());`  
`}`  
`Serial.println("image is uploaded");`  
`delay(5000);`  
But got an error again  
  
![err_3](https://raw.githubusercontent.com/TeunvK/IoT/main/Images/err_3.png)  
  
I tried verifying it with new code.  
`//For generic set, use Firebase.RTDB.set(&fbdo, <path>, <any variable or value>)`  
(this example of code was included in the example)  
And this worked without any errors  
  
So I tried uploading it to my ESP8266  
And it worked  
I made a connection to the database  
But it didn't update anything inside of the database  
![err_4](https://raw.githubusercontent.com/TeunvK/IoT/main/Images/err_4.png)  
  
So I checked the console and saw that I still had some errors.  
  
![err_5](https://raw.githubusercontent.com/TeunvK/IoT/main/Images/err_5.png)  
  
I tried a different piece of code, found on [here](https://randomnerdtutorials.com/esp8266-nodemcu-firebase-realtime-database/ )
but was getting no responses in the database, only an established connection to the database.  
  
![err_6](https://raw.githubusercontent.com/TeunvK/IoT/main/Images/err_6.png)  
  
I tried removing a bit of code (the user authentication part) but without any different results.  
As of now I haven't found a solution for this.  
  
## Sources
https://create.arduino.cc/projecthub/pulasthi-Narada/connecting-esp8266-to-firebase-to-send-receive-data-4adf66  
https://randomnerdtutorials.com/esp8266-nodemcu-firebase-realtime-database/  
https://github.com/mobizt/Firebase-ESP-Client  