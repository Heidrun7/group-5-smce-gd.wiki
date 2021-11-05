How to change the vehicle spawn position:
1. Start the godot editor
2. Open your {EnviromentName}.tscn file
3. Add a Spatial node under the base spatial node (this is the new spawn point)
4. Set the position of that node to where you want the car to spawn.
5. If you have not already created one, create an {EnviromentName}.gd file and add the function init_vehicle_pos() that returns the position (global_transform.origin) of the previously added node.