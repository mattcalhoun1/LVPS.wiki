# Concept
I don't have a handwritten drawing for this one, but the idea was to have vehicle hosting the LVPS that can _move_, host its own private wifi (along with the LVPS service/db), running on a Raspberry Pi platform. This will give me a way to perform some higher level position-based functions, like "search my basement for item x".

# Components
All components were purchased from Amazon, PiShop.us, Yahboom, or Lowes. The combined purchase price of all these items was around $1200.

| Component  | Image | Description |
| ------------- | ------------- | ------------- |
| [SZDOIT Mecanum Kit](https://www.amazon.com/gp/product/B09KLCF1D3/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)  | ![SZDOIT Mecanum Kit](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/szdoit.png)  | This looked pretty cool as I was looking for options on Amazon. It did not disappoint. Extremely solid and well-designed (not great instructions though). |
| [Raspberry Pi CM4](https://www.raspberrypi.com/products/compute-module-4/?variant=raspberry-pi-cm4001000)  | ![Raspberry Pi CM4](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/cm4.png)  | These are hard to get, but I did manage to get one with 32 GB eMMC, with wifi an Bluetooth capabilities.|
| [Raspberry Pi CM4 IO Board](https://www.raspberrypi.com/products/compute-module-4-io-board/)  | ![Raspberry Pi CM4 IO Board](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/pi_io.png)  | Currently, there is no nice way to have two cameras streaming to a Pi (until Pi5 comes out), so this PI IO board is the only good option I found, which is also why I went with the hard-to-find CM4, rather than a standard PI4 board. |
| [Waveshare IO Board Case](https://www.pishop.us/product/metal-box-a-for-raspberry-pi-compute-module-4-io-board-with-cooling-fan/)  | ![Waveshare IO Board Case](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/waveshare_io_case.png)  | This is a very nice case. However, as you'll see, there is no good way to route two camera ribbons from it. It is a very nice case though. |
| [Arduino Due](https://store.arduino.cc/products/arduino-due)  | ![Arduino Due](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/due.png)  | This will manage the camera servos, LIDAR, and display. The LIDAR collects measurements in .25° increments, so we need to be able to store a lot of numbers, and have multiple serial connections. The Arduino may seem unnecessary, but I want to decouple any movement of any kind (such as rotating cameras) from the main unit, so that task can be delegated to the host vehicle. As such, the Arduino handles camera rotation, controlling and pulling measurements from the LIDAR, and writing to the LCD display. |
| [Arduino Uno R4 Minima](https://store.arduino.cc/products/uno-r4-minima)  | ![Arduino Uno R4 Minima](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/r4_minima.png)  | Originally, I intended to only have one Arduino on this vehicle. However, I wanted more responsiveness, because while the Due is sitting around waiting for LIDAR maeasurments, it can't do anything processing simultaneously, so I added the R4 Minima for secondary functions. Also, I thought it might be fun to figure out how to get Arduinos to do two-way communication. This Arduino handles output to the LCD, as well as monitoring obstacle detection sensors. It communicates with the Arduino Due via a software serial connection. If I ever add a robotic arm or something that otherwise needs manipulated, I will likely connect it to the R4 Minima. |
[TP-Link AC750 Wireless Portable Nano Travel Router](https://www.amazon.com/gp/product/B07V2R7W11/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1) | ![AC750 Router](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/router.png)  | This router requires minimal power, and will make it easy to reconfigure the mobile network as I need to, without having to work directly on the Pi. |
| [SLAMTEC RPLidar A1M8-R6](https://www.slamtec.ai/home/rplidar_a1/)  | ![SLAMTEC RPLidar A1M8-R6](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/lidar.png)  | This is the most inexpensive LIDAR I could find that meets my requirements. |
| [2X Raspberry Pi Camera Module 3 - No IR](https://www.raspberrypi.com/products/camera-module-3/)  | ![2X Raspberry Pi Camera Module 3 - No IR](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/picam3.png)  | Visibility of IR is required, since we will be using IR light for positioning, in some cases. |
| [2X Yahboom 2DOF Platform](https://category.yahboom.net/collections/a-chassis-bracket/products/2dof-ptz)  | ![Yahboom 2DOF Platform](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/camera_platform.png)  | This is the most inexpensive LIDAR I could find that meets my requirements. |
| [SUNFOUNDER PCA9685 Servo Driver](https://www.amazon.com/dp/B014KTSMLA?psc=1&ref=ppx_yo2ov_dt_b_product_details)  | ![SUNFOUNDER PCA9685 Servo Driver](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/pca.png)  | PCA for controlling the camera rotation/tilt servos. |
| [2 X HiLetgo L298N](https://www.amazon.com/dp/B07BK1QL5T?psc=1&ref=ppx_yo2ov_dt_b_product_details) | ![L298N](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/l298n.png)  | Motor driver controller for setting speed and direction for motors. |
| [GeekPi LCD Display](https://www.amazon.com/gp/product/B086VVT4NH/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)  | ![GeekPi LCD Display](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/lcd.png)  | PCA for controlling the camera rotation/tilt servos. |
| [NulSom Inc. USB to UART TTL](https://www.amazon.com/dp/B09W2B61HW?psc=1&ref=ppx_yo2ov_dt_b_product_details)  | ![NulSom Inc. USB to UART TTL](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/usbc.png)  | Adds a serial connection between the Pi and Arduino Due, for camera positions, LIDAR data, and various commands. |
| [4 X Gikfun IR Infrared Sensor](https://www.amazon.com/dp/B07FJLMLVZ?psc=1&ref=ppx_yo2ov_dt_b_product_details) | ![IR Sensor](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/ir_obstacle.png)  | IR sensors for hopefully keeping the car from running into things if there are unexpected obstacles. It's not the greatest, but it's a start. |
| [GPIO Terminal Block](https://www.amazon.com/dp/B09W2B61HW?psc=1&ref=ppx_yo2ov_dt_b_product_details)  | ![GPIO Terminal Block Breakout Board](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/gpio_term.png)  | I have one set of these on each Arduino, as they make connections easy to change, but fairly secure. |
| [TalentCell 12V/9V Battery](https://www.amazon.com/dp/B016BJCRUO?psc=1&ref=ppx_yo2ov_dt_b_product_details)  | ![TalentCell 12V/9V Battery](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/talentcell_12v.png)  | This beefy battery will power everything except for the servos, drivetrain motors, and LIDAR motor. |
| [Blomiky 7.4V LiPo Battery](https://www.amazon.com/Blomiky-1000mAh-Battery-Charger-Brushless/dp/B086PFSSD9/ref=sr_1_7?crid=A1VLBFU4ZF0K&keywords=blomiky+7.4&qid=1699008528&sprefix=blomiky+7.4%2Caps%2C102&sr=8-7)  | ![Blomiky 7.4V LiPo Battery](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/blomiky_7v.png)  | Power for the servos and LIDAR motor. |
| [Blomiky 11.1 LiPo Battery](https://www.amazon.com/Blomiky-2300mAh-Li-Polymer-Rechargeable-Airplane/dp/B08RDXCM9R/ref=sr_1_5?crid=3SZRLHP9X2MXC&keywords=blomiky+11.1&qid=1699021536&s=electronics&sprefix=blomiky+11.1%2Celectronics%2C100&sr=1-5-catcorr)  | ![Blomiky 11.1V LiPo Battery](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/blomiky_11v.png)  | Power for the drivetrain motors. |
| [LM2596S Voltage Regulator](https://www.amazon.com/dp/B081N6WWJS?psc=1&ref=ppx_yo2ov_dt_b_product_details)  | ![LM2596S Voltage Regulator](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/voltage.png)  | Will change the 7.4v battery output to 6v for the servos and LIDAR motor. |
| Other Miscellaneous Items | ![Miscellaneous Items](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/misc.png)  | additional materials included wires, aluminum framing, polycarbonate, acrylic, screws, and probably a few more things I'm forgetting. |

# Build

The cameras have a bit of a blind spot in the rear, but for the most part have a good view. Lidar, being at the top, obviously has a perfect view. I played around quite a bit with obstruction sensors. From what I tried, ultrasonic worked well (and you see them on this build, even though I don't mention in the parts), but I think they get some interference with how I placed them, so they end up being useless. Temporarily, I have added IR sensors, but obstacle avoidance is not really the point of this vehicle, it's to test out the coordinate mapping, so I'm punting on that for now.

| Build Step  | Image | Description |
| ------------- | ------------- | ------------- |
| Step 1 | ![Step 1](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/meccar/build_1.png)  | I was pretty excited about this kit from Amazon, and very impressed with the quality when I received it. |
| Step 2 | ![Step 2](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/meccar/build_2.png)  | The motors (which came with the SZDOIT kit) have autoencoders built in, which is very nice. |
| Step 3 | ![Step 3](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/meccar/build_3.png)  | Not much progress here, but I wanted to show the quality of the chassis. |
| Step 4 | ![Step 4](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/meccar/build_4.png)  | With the wheels on, here is a pic showing some of the other components yet to be added. |
| Step 5 | ![Step 5](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/meccar/build_5.png)  | I don't pretend to be an engineer, but I am building sort of a truck bed-type thing so I can have 3 tiers, one for batteries/power, one for the Pi (with IO board is pretty large), and one for everything else, with lidar up at the very top (I guess a 5th tier). If I mounted batteries underneath the chassis, I could shorten the entire vehicle, but I'm not doing that this time around. |
| Step 6 | ![Step 6](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/meccar/build_6.png)  | I added hollow metal tubing along the underside of the vehicle frame, through which I am running wire...a lot of wire. There is really no reason to use this gauge of wire. Next time I'll use thinner wire. |
| Step 7 | ![Step 7](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/meccar/build_7.png)  | By this time I've got the Pi added, the servo and motor controllers, and the Mega up on top. As I said before, I originally intended this to be the only Arduino, but ended up needing more memory for the LIDAR, and more responsiveness from the obstacle avoidance. So I upgraded to the Arduino Due, and added an R4 Minima to delegate obstacle avoidance and future functions to. |
| Step 8 | ![Step 8](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/meccar/build_8.png)  | Now I've got the set of heavy duty 2DOF platforms from Yahboom installed for my cameras, and starting to run various wires up to the Mega (which later is replaced with the Due + R4 Minima). |
| Step 9 | ![Step 8](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/meccar/build_9.png)  | The Mega is fully wired at this point. After some initial testing, I landed on the final configuration you will see in the finished images below. |


# Finished Product
The complete build took about a week, and the finished product is shown below.

There are two separate Arduino sketches, one for the Due and one for the R4 Minima. They are available at:
* Arduino Due: [MecCar](https://github.com/mattcalhoun1/Vehicles/tree/main/MecCar)
* Arduino R4 Minima: [Lookout](https://github.com/mattcalhoun1/Vehicles/tree/main/Lookout)

| View Angle  | Image |
| ------------- | ------------- |
| Front | ![Front](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/meccar/final_front.png)  |
| Left | ![Left](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/meccar/final_left.png)  |
| Right | ![Right](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/meccar/final_right.png)  |
| Rear | ![Rear](https://github.com/mattcalhoun1/LVPS/blob/main/images/vehicles/meccar/final_rear.png)  |



