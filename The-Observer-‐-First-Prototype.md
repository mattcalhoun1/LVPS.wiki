# Concept
I call this first prototype the _Observer_, as it is simply a reference device, which I can use to help me run the positioning software, gauge its accuracy, and make software improvements, without the added complication of vehicle movement. It is for collecting observations about the LVPS system.

The handwritten drawing below shows the concept I had in mind for this simple-as-possible prototype. I didn't want to deal with tiny spaces, so I built the device in layers, and just bolted them all together at the end. It is pretty gigantic, but all the pieces are there, so I will be able to use this in proving out my positioning software.

It does lack any capability to move around on its own. However, it does have the ability to aim cameras with 360° unobstructed views, as requested by the positioning software. It also does have onboard 360° LIDAR, which will help me develop improved accuracy when LIDAR is available. It should also allow me to see live position and heading via the onboard LCD character display, and also has WiFi connectivity, so it is able to use the separately-hosted LVPS REST service for downloading maps and vision models, uploading images, and logging its position.

![Concept](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/observer/concept.png)


# Components
All components were purchased from Amazon, PiShop.us, Yahboom, or Lowes. The combined purchase price of all these items was around $800.


| Component  | Image | Description |
| ------------- | ------------- | ------------- |
| [Nvidia Jetson Nano B01](https://developer.nvidia.com/embedded/jetson-nano-developer-kit)  | ![Nvidia Jetson Nano B01](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/nano.png)  | The positioning software needs to run Tensorflow Lite object detection models, as well as come cpu-intensive searches and calculations. For its size and power consumption, this is a great option. 
| [AC8265 NIC Module](https://www.amazon.com/dp/B07V9B5C6M?psc=1&ref=ppx_yo2ov_dt_b_product_details)  | ![AC8265 NIC Module](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/nano_wifi.png)  | We need wifi connectivity to connect to the REST service, and to work on this device easily during development. |
| [Arduino Due](https://store.arduino.cc/products/arduino-due)  | ![Arduino Due](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/due.png)  | This will manage the camera servos, LIDAR, and display. The LIDAR collects measurements in .25° increments, so we need to be able to store a lot of numbers, and have multiple serial connections. The Arduino may seem unnecessary, but I want to decouple any movement of any kind (such as rotating cameras) from the main unit, so that task can be delegated to the host vehicle. As such, the Arduino handles camera rotation, controlling and pulling measurements from the LIDAR, and writing to the LCD display. |
| [SLAMTEC RPLidar A1M8-R6](https://www.slamtec.ai/home/rplidar_a1/)  | ![SLAMTEC RPLidar A1M8-R6](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/lidar.png)  | This is the most inexpensive LIDAR I could find that meets my requirements. |
| [2X Raspberry Pi Camera Module 2 - No IR](https://www.raspberrypi.com/products/pi-noir-camera-v2/)  | ![2X Raspberry Pi Camera Module 2 - No IR](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/picam2.png)  | The Nano does not yet support Picam3, so I stuck with Picam2. Visibility of IR is required, since we will be using IR light for positioning, in some cases. |
| [2X Yahboom 2DOF Platform](https://category.yahboom.net/collections/a-chassis-bracket/products/2dof-ptz)  | ![Yahboom 2DOF Platform](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/camera_platform.png)  | This is the most inexpensive LIDAR I could find that meets my requirements. |
| [SUNFOUNDER PCA9685 Servo Driver](https://www.amazon.com/dp/B014KTSMLA?psc=1&ref=ppx_yo2ov_dt_b_product_details)  | ![SUNFOUNDER PCA9685 Servo Driver](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/pca.png)  | PCA for controlling the camera rotation/tilt servos. |
| [GeekPi LCD Display](https://www.amazon.com/gp/product/B086VVT4NH/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)  | ![GeekPi LCD Display](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/lcd.png)  | PCA for controlling the camera rotation/tilt servos. |
| [NulSom Inc. USB to UART TTL](https://www.amazon.com/dp/B09W2B61HW?psc=1&ref=ppx_yo2ov_dt_b_product_details)  | ![NulSom Inc. USB to UART TTL](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/usbc.png)  | Adds a serial connection between the Nano and Arduino Due, for camera positions, LIDAR data, and various commands. |
| [GPIO Terminal Block](https://www.amazon.com/dp/B09W2B61HW?psc=1&ref=ppx_yo2ov_dt_b_product_details)  | ![GPIO Terminal Block Breakout Board](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/gpio_term.png)  | Adds a serial connection between the Nano and Arduino Due, for camera positions, LIDAR data, and various commands. |
| [TalentCell 12V/9V Battery](https://www.amazon.com/dp/B016BJCRUO?psc=1&ref=ppx_yo2ov_dt_b_product_details)  | ![TalentCell 12V/9V Battery](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/talentcell_12v.png)  | This beefy battery will power everything except for the servos and LIDAR motor. |
| [Blomiky 7.4V LiPo Battery](https://www.amazon.com/Blomiky-1000mAh-Battery-Charger-Brushless/dp/B086PFSSD9/ref=sr_1_7?crid=A1VLBFU4ZF0K&keywords=blomiky+7.4&qid=1699008528&sprefix=blomiky+7.4%2Caps%2C102&sr=8-7)  | ![Blomiky 7.4V LiPo Battery](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/blomiky_7v.png)  | Power for the servos and LIDAR motor. |
| [2 X LM2596S Voltage Regulator](https://www.amazon.com/dp/B081N6WWJS?psc=1&ref=ppx_yo2ov_dt_b_product_details)  | ![LM2596S Voltage Regulator](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/voltage.png)  | Will change the 7.4v battery output to 6v (for the servos), and the 9v battery output to 5v (for the Nano). |
| [Tripod on Wheels](https://www.amazon.com/dp/B09MYK3818?psc=1&ref=ppx_yo2ov_dt_b_product_details)  | ![Tripod on Wheels](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/tripod.png)  | The "drivetrain" on this thing is sort of _manual_. I will be pushing it wherever it needs to go. |
| Other Miscellaneous Items | ![Miscellaneous Items](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/misc.png)  | additional materials included wires, aluminum framing, polycarbonate, acrylic, screws, and probably a few more things I'm forgetting. |

# Build

The cameras need fairly unobstructed view, and freedom to move, so they are right up on top. The LIDAR is a little more fragile, and only needs a small, but 360° view around the vehicle, so I buried it low, between the batteries, where it should not get bumped around. The LIDAR view is obstructed at the 4 corners, so we will be _LIDAR-blind_ to any landmarks or other object at those angles. Given that LIDAR is _nice-to-have_, but not absolutely required to estimate position, I think this nesting the LIDAR in that location offers good tradeoff.

| Build Step  | Image | Description |
| ------------- | ------------- | ------------- |
| Step 1 | ![Step 1](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/observer/build_1.png)  | I used the aluminum tubing and polycarbonate/acrylic to piece together 3 identical 8x10 bases, upon which I will place the various components. |
| Step 2 | ![Step 2](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/observer/build_2.png)  | For the bottom layer, I added a couple of rails for securely mounting the LIDAR. |
| Step 3 | ![Step 3](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/observer/build_3.png)  | Mounting and adjusting the servo/LIDAR voltage regulator. |
| Step 4 | ![Step 4](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/observer/build_4.png)  | I added all the wiring that will be required from the bottom level (5v/6v/ground, serial LIDAR connection, etc) and mounted the LIDAR (carefully positioning to face 0° toward the front center of the vehicle). |
| Step 5 | ![Step 5](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/observer/build_5.png)  | This is just a second view of the previous step. |
| Step 6 | ![Step 6](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/observer/build_6.png)  | The second tier is placed, with the Jetson Nano and Arduino Due mounted on it (not yet wired). |
| Step 7 | ![Step 7](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/observer/build_7.png)  | Wiring the Arduino Due. I wire a USB-c adapter to the Arduino, so I can use just a normal USB/USB-c cable to connect the Nano to the Due, rather than having to deal with any GPIO setup on the Nano (I found the Nano a bit of a hassle in that regard). |
| Step 8 | ![Step 8](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/observer/build_8.png)  | The layers are finished, and I have added two rails to the top, upon which I have mounted the camera rotation/tilt bases I purchased from Yahboom. |


# Finished Product
The complete build took about 3 days, and the finished product is shown below. By this point, I have added code to the Due for controlling the LIDAR and camera mounts, and am working on the Nano setup.

The current version of the code running on the Arduino Due can be found in my [Vehicles Repo](https://github.com/mattcalhoun1/Vehicles/tree/main/Observer).

| View Angle  | Image |
| ------------- | ------------- |
| Top | ![Top](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/observer/final_top.png)  |
| Front | ![Front](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/observer/final_front.png)  |
| Left | ![Left](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/observer/final_left.png)  |
| Right | ![Right](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/observer/final_right.png)  |
| Rear | ![Rear](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/observer/final_rear.png)  |



