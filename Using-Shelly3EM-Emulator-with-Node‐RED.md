When using Node-RED, you have to install Node-RED first, sure…

You can download the software for free here: https://nodered.org/

It is up to you which hardware you want to use.
There are several options, such as using a Raspberry Pi or a simple Notebook.

The installation methods are also described on the above mentioned website.


**Note**: The standard port, which is used to access you Node-RED environment is “1880”. You need to change this port to the port “80”. This is necessary, because the “real” Shelly3EM communicates via this port and also the request (done by the Stromwächter) are performed using the port 80. This cannot be changed (by us).

**So it is mandatory to change the standard port of Node-RED to 80!**

Once you have the software installed and running, you can import the code “_**Shelly3EM Emulator.json**_” into Node-RED.

![image](https://github.com/user-attachments/assets/888afdb7-2262-4699-bb14-adce90e29084)


Now you have to change and adapt the settings, according to your needs and values.

You have to change/define the following:
+ MQTT server (IP)
+ MQTT port
+ MQTT username
+ MQTT password

Therefore, click on one of the “MQTT”-nodes within the Node-RED flow (e.g. “current_1”), define and/or create the “Server” and the required user name and password.

![image](https://github.com/user-attachments/assets/5ebd67d2-51ef-4e11-b971-3a71c51905eb)

![image](https://github.com/user-attachments/assets/1ead7cc7-000f-482f-9d0a-058948488c68)

![image](https://github.com/user-attachments/assets/e70510db-bca9-4c7b-9e02-cd787ed3b4b7)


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

Just click on each node and define your exact MQTT-topic for each value.

![image](https://github.com/user-attachments/assets/2dbe9bba-267b-429a-9b35-e4b51376aecd)

![image](https://github.com/user-attachments/assets/ca74fc0c-2cc0-4d67-b9e3-887b892c9a6c)


After all changes have been done, to not forget to “deploy” your code.

That’s all.
You should be able to install and use your Stromwächter, using the IP of the hardware, where the Node-RED code is running.

Have fun :-)
