# Description
While building and testing this system, it became apparent that unless I like constantly looking at a display on the back of a machine or digging through tedious logs, I need a better (and more visual) way to see what is happening. I also need a way to be able to direct robots to do certain things, so I can then measure how accurate the positioning aspect is. To accomplish that, I built a mobile app (Android only) called _Bot Captain_. The source code is available [https://github.com/mattcalhoun1/BotCaptain](here). The app communicates with the LVPS rest service to download maps, logs, etc.

# Screenshots
| Log | Map | Tasks | Cam View |
| ------------ | --- | ----------- | -------- |
| ![Position Log](https://github.com/mattcalhoun1/LVPS/blob/main/images/botcaptain/log.png) | ![Map](https://github.com/mattcalhoun1/LVPS/blob/main/images/botcaptain/map.png) | ![Assignments](https://github.com/mattcalhoun1/LVPS/blob/main/images/botcaptain/assignments.png) | ![Cam](https://github.com/mattcalhoun1/LVPS/blob/main/images/botcaptain/cam.png) |

# Features
| Function | Description |
| -------- | ----------- |
| Log | Shows the position history of any robot within the system. Different days are grouped in to _sessions_, and you can look at any current or past sessions for any robot within the system, and see a log of its travels |
| Map | Every session is tied to a robot and a map. When you've selected a robot and session, this screen will give you show you the map the robot running with including mapped obstacles. You will see a red line highlighting the path of the robot through the map. If a _search_ was done during the session, any "hits" will be shown as an X on the map, indicating location(s) where the object was located. |
| Tasks | When a robot powers up (assuming it's running the _Pilot_ system from LVPS), the first thing it will do is pull assignments from the LVPS rest service. If it finds some, it will start executing them in sequence. This screen lets you assign tasks, remove tasks, and see what assignments are still outstanding for a robot. This could contain lower level tasks, such as _Log Lidar_, or higher level tasks, like _Search the Map for coins_. |
| View | This screen will let you scroll through the latest images used for positioning, as well as images from the latest search hits if a search is in progress. |