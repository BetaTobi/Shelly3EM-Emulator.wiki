If you haven’t done it already, go to https://www.arduino.cc/en/software and install the Arduino IDE (it is for free).

You also need to have (or buy) an ESP32 microcontroller.

There are several different types and versions of an ESP32 available on the market and, in general, you can use any of them.

For example this one here: https://www.az-delivery.de/products/esp-32-dev-kit-c-v4 
But, as already written, this is just an example and you can also use and/or buy another one and, of course, from another supplier.

Download the correct soure-code (_**Shelly3EM Emulator.ino**_) from my github repository and open it within Arduino IDE.

After finished that, you have to install the correct board package (this is the required board package for your ESP32).

To do so, please have a look here: https://docs.arduino.cc/software/ide-v2/tutorials/ide-v2-board-manager/ 

and here:

https://docs.arduino.cc/software/ide-v2/tutorials/ide-v2-board-manager/#esp32 

Next, you need to select your board (your ESP32 model, e.g. ESP32 Dev Kit) from the drop-down menu and select the port, to which it is connect via USB-cable.

Typically, there is given a pre-selection already, which should be the correct one.

![image](https://github.com/user-attachments/assets/fb0cd24f-9fdd-4a85-87a6-885748d2ae95)

![image](https://github.com/user-attachments/assets/28ec4725-7fe1-48dd-95c7-db29a055bcb5)


If there is no “ESP32 board” available, you need to download and install the ESP-boards, via the “boards manager”, see screenshots.

I recommend “esp32 by Espressif Systems”, but others might work, too.

Just search for “esp32” within the Boards Manager and click install.


![image](https://github.com/user-attachments/assets/b128589c-cf6b-470f-9713-d260e3b58327)

If “esp32 by Espressif Systems” does not appear in your list, you might need to define an additional “source” for this.

To do so, open “preferences” and “settings” and add the following URL at “Additional boards manager URLs:”: https://dl.espressif.com/dl/package_esp32_index.json

![image](https://github.com/user-attachments/assets/ef3f8fcc-e690-4a56-a244-68d4d4a39a46)

![image](https://github.com/user-attachments/assets/eb702861-799d-4956-8dcd-8fc9d878cc07)

For any troubles, please have a look at the highly detailed documentation of Arduino IDE (https://docs.arduino.cc/software/ide/#ide-v2 ).

Then, you need to install some libraries, which are needed for the code to run (test first via "verify", which library is missing).
These are:
+ WiFi.h
+ WebServer.h
+ ArduinoJson.h
+ PubSubClient.h

![image](https://github.com/user-attachments/assets/af4742c6-4252-47e3-90a5-121bd775dc17)

Now you have to change and adapt the settings, according to your needs and values, directly at the beginning of the code.

You have to change/define the following:
+ MQTT server (IP)
+ MQTT port (pre-set to 1883, but you can change it, of course)
+ MQTT username
+ MQTT password


+ WLAN_SSID
+ WLAN_password

Next, you have to define the MQTT topics, according to your values.
+ MQTT_topic_for_voltage_L1
+ MQTT_topic_for_voltage_L2
+ MQTT_topic_for_voltage_L3

+ MQTT_topic_for_current_L1
+ MQTT_topic_for_current_L2
+ MQTT_topic_for_current_L3

+ MQTT_topic_for_power_L1
+ MQTT_topic_for_power_L2
+ MQTT_topic_for_power_L3

+ MQTT_topic_for_pf_L1
+ MQTT_topic_for_pf_L2
+ MQTT_topic_for_pf_L3

After all changes have been done, you can try (verify) the code.
If everything is fine, you can upload the code to your connected ESP32.

![image](https://github.com/user-attachments/assets/b999cb96-270e-41fb-8754-65e4b166da40)

That’s all.
You should be able to install and use your Stromwächter, using the IP of the ESP32.

Have fun :-)