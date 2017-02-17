When rightclicking a waypoint, a context menu will appear.

![](http://i.imgur.com/EAEX0FT.jpg)

## Type
* **Move**: The group will move to the waypoint, then proceed to the next one.
* **Cycle**: The group will move to the nearest waypoint other than the one it completed last (which is not necessarily the first waypoint!). All waypoint that come after a cycle waypoint will be ignored.
* **Getin Nearest**: The group will mount the nearest vehicle at the waypoint, then proceed to the next waypoint.
* **Getout**: The group will dismount its current vehicle, then proceed to the next waypoint.

## Speed
* **Unchanged**: The group will use the speed mode of the last waypoint that it completed.
* **Limited**: The group will walk to this waypoint.
* **Normal**: The group will jog to this waypoint.
* **Full**: The group will sprint to this waypoint.

## Wait
* **Time in seconds**: The group will wait at this waypoint for the selected time, then proceed to the next waypoint.

## Action
* **None**: The group will not perform any special actions at this waypoint.
* **Search Nearby**: The group will search nearby buildings for enemies.
* **Defend**: The group will defend the area. If there are static weapons at the waypoint, the group will mount them. All other units in the group will garrison in buildings or patrol the area.
* **Garrison**: The group will garrison in the nearest building at the waypoint.
* **Random Patrol:** The group will start a random patrol with the selected maximum radius around the waypoint.

## Delete
* **Delete Waypoint**: Deletes the selected waypoint.
* **Delete All Waypoints**: Deletes all waypoints that the group received through *GRAD AI Command*.

## Next Page
That's all you have to know about the module itself. Let's take a look at the tools we have to implement it in our mission.

[![](http://i.imgur.com/G0ZmvsF.png)](Functions)
