# Cat-Tracker-PCB-Project

The cat tracker will consist of:
***This smart collar is packed with features designed to keep tabs on your cat's safety, location, and daily adventures through a custom mobile app.

### Real-Time Location Tracking
-> Global GPS Tracking:** Pinpoint your cat's exact location outdoors in real time using high-accuracy satellite tracking.
-> Cellular Data Transmission:** Send location coordinates directly to your phone from anywhere using cellular networks—no distance limits like Bluetooth trackers.
-> Virtual Geofencing:** Set up "safe zones" (like your backyard). If your cat wanders past the boundary, you get an instant alert on your phone.

### Cat's-Eye View Video Streaming
-> Live Video Feed:** Stream live video directly from a tiny camera on the collar straight to your smartphone app to see what your cat sees.
-> Cloud & Local Recording:** Automatically save snapshots or video clips to an on-board MicroSD card or stream them to the cloud.

### Activity & Health Monitoring
-> Smart Sleep & Active Tracking:** Automatically detect whether your cat is sprinting, playing, walking, or sleeping using a built-in motion sensor.
-> Calorie & Step Counter:** Track daily activity trends over time to monitor your cat's fitness and health.
-> Smart Power Saving:** The collar detects when your cat is taking a nap and automatically puts the heavy battery-draining features (like GPS) to sleep, waking up instantly the moment they stir.

### Training & Audio Tools
-> Remote Finder Buzzer:** Play a sound through the collar's buzzer via the app to help locate your cat if they are hiding under a bed, in a closet, or nearby in the bushes.
-> Audio Training:** Use the remote buzzer to train your cat to come home for dinner by associating the sound with treats.

4 Layer Design:

Layer 1 
- ESP32-S3 Module
  - with PSRAM
- Camera Connector
  - 24-pin FPC connector to plug in an OV2640 or OV5640 camera
- MicroSD Card Slot
  - For local video backup when cellular signal drops

Layer 2
- Quectel MC60 or Simcom SIM7080G
  - A compact, low-power module that handles both 4G LTE-M/NB-IoT (for sending data) and GNSS/GPS (for tracking your cat)
- Nano SIM Card Holder
  - To hold the cellular data SIM
- Antenna Connectors (U.FL)
  - Tiny ports to plug in your flexible GPS and Cellular antennas

Layer 3
- LiPo Battery Connector
  - A standard JST-PH 2-pin connector for a lightweight rechargeable battery
- Battery Charger IC (TP4056 or MCP73831)
  - Safely charges the battery via USB-C
- 3.3V Buck Regulator (AP2112K or similar)
  - Efficiently drops the battery voltage down to a clean 3.3V for the ESP32 and cellular modules
- USB-C Connector
  - For charging the tracker and flashing your code

Layer 4
- A Buzzer
  - To play a sound if you are looking for your cat in the house
- An Accelerometer (LIS3DH)
  - To sense if the cat is sleeping. If it isn't moving, we can put the GPS to sleep to save battery

  
