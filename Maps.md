# Map Items
Within LVPS, a _map_ is simply a JSON document that describes _landmarks_, _boundaries_, _obstacles_, and _searchable objects_.
| Map Component | Description |
| ------------- | ----------- |
| Landmark | Any number of landmarks can exist on the map, but at least two are required for positioning to be possible. Each landmark will include the _object type_ and the _object detection model_ that knows how to recognize the object, a _height_ and _width_, used for gauging distance by looking at the visual size vs known size, whether the object _might_ be visible to LIDAR, a _confidence_ value (0 to 1) indicating the minimum level of confidence required to consider the object a 'hit', and a _priority_, which helps the positioning system to decide which landmarks to use if many are visible. |
| Boundaries | The minimum and maximum (x,y) coordinates that are considered to be _on-map_, or _in bounds_. |
| Near Boundaries | A 'gray zone' that is considered out-of-bounds, but still within the realm of possibility that a robot may find itself there |
| Obstacles | Blocked off areas within the map, where the robot should not travel. This enables route planning algorithms to know where they should avoid on the map. |
| Search | A set of objects that are considered searchable on the current map. This helps the _pilot_ ensure it has downloaded all the maps it needs for an assignment, prior to going off and doing its own thing. |

# Example