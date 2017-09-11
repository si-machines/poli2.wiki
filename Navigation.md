## Mapping
1. Start mapping with `roslaunch poli_launch hector_mapping.launch` which will bring up the PS teleop controller and the mapping software.
2. Drive around
3. Save the map with `rosrun map_server map_saver -f BASE_NAME` in the appropriate location (`poli_navigation_apps/maps` is recommended)