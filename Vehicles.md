# Positioning Device Concept

Ideally, a device that is easily mounted to a vehicle, robot, or other application would be as small as possible. The concept depicted here is one possibility. As you can see, the LIDAR housing makes up about half the size. LIDAR would not be required, and if it were included, it could be mounted to a vehicle separately from the rest of the unit (provided they are connected by a serial / USB cable). The same goes for the cameras, in that they could be mounted separately from the rest of the unit, as long as they are connected back to the main unit via ribbon cables.

The device could be mounted upside down (maybe under a vehicle) or right side up, as long as it remains level.

Also, ideally, this device should use components that can be easily acquired by anyone.

Some suitable hardware choices may include:

* *SLAMTEC RPlidar A3*: https://www.slamtec.ai/home/rplidar_a3/
* *Raspberry Pi 5*: https://www.raspberrypi.com/products/raspberry-pi-5/
* *2X Raspberry Pi Camera Module 3*:https://www.raspberrypi.com/products/camera-module-3/

![Positioning Device Concept](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/device_concept.png)

# First Prototype (Observer)
I call this first prototype the _Observer_, as it is simply a reference device, which I can use to help me run the positioning software, gauge its accuracy, and make software improvements, without the added complication of vehicle movement. It is for collecting observations about the LVPS system.

It does lack any capability to move around on its own. However, it does have the ability to aim cameras, as requested by the positioning software. It also does have onboard 360° LIDAR, which will help me develop improved accuracy when LIDAR is available. It should also allow me to see live position and heading via the onboard LCD character display, and also has WiFi connectivity, so it is able to use the separately-hosted LVPS REST service for downloading maps and vision models, uploading images, and logging its position.

## Observer Components
All components were purchased from Amazon, PiShop.us, Yahboom, or Lowes. The combined purchase price of all these items was around $800.

* *Jetson Nano Development Kit B01*: https://developer.nvidia.com/embedded/jetson-nano-developer-kit
* *AC8265 Dual Mode AC8265 Wireless NIC Module*: https://www.amazon.com/dp/B07V9B5C6M?psc=1&ref=ppx_yo2ov_dt_b_product_details
* *Arduino Due*: https://store.arduino.cc/products/arduino-due
* *SLAMTEC RPlidar A1M8-R6*: https://www.slamtec.ai/home/rplidar_a1/
* *2X Yahboom 2DOF Platform*: https://category.yahboom.net/collections/a-chassis-bracket/products/2dof-ptz
* *SUNFOUNDER PCA9685 Servo Driver*: https://www.amazon.com/dp/B014KTSMLA?psc=1&ref=ppx_yo2ov_dt_b_product_details
* *GeekPi LCD Display*: https://www.amazon.com/gp/product/B086VVT4NH/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1
* *NulSom Inc. Ultra Compact USB to UART TTL Converter*: https://www.amazon.com/dp/B09W2B61HW?psc=1&ref=ppx_yo2ov_dt_b_product_details
* *GPIO Terminal Block Breakout Board Module*: https://www.raspberrypi.com/products/raspberry-pi-5/
* *2X Raspberry Pi Camera Module 3*: https://www.amazon.com/dp/B08XVMBR6P?psc=1&ref=ppx_yo2ov_dt_b_product_details
* *TalentCell 12V/9V Battery Pack*: https://www.amazon.com/dp/B016BJCRUO?psc=1&ref=ppx_yo2ov_dt_b_product_details
* *Blomiky 7.4V LiPo Battery*: https://www.amazon.com/Blomiky-1000mAh-Battery-Charger-Brushless/dp/B086PFSSD9/ref=sr_1_7?crid=A1VLBFU4ZF0K&keywords=blomiky+7.4&qid=1699008528&sprefix=blomiky+7.4%2Caps%2C102&sr=8-7
* *LM2596S Voltage Regulator*: https://www.amazon.com/dp/B081N6WWJS?psc=1&ref=ppx_yo2ov_dt_b_product_details
* *Miscellaneous*: No links, but additional materials included wires, aluminum framing, polycarbonate, screws, and probably a few more things I'm forgetting.

The Arduino may seem unnecessary, but I want to decouple any movement of any kind (such as rotating cameras) from the main unit, so that task can be delegated to the host vehicle. As such, the Arduino handles camera rotation, controlling and pulling measurements from the LIDAR, and writing to the LCD display.

The cameras need fairly unobstructed view, and freedom to move, so they are right up on top. The LIDAR is a little more fragile, and only needs a small, but 360° view around the vehicle, so I buried it low, between the batteries, where it should not get bumped around. The LIDAR view is obstructed at the 4 corners, so we will be _LIDAR-blind_ to any landmarks or other object at those angles. Given that LIDAR is _nice-to-have_, but not absolutely required to estimate position, I think this is a good tradeoff.