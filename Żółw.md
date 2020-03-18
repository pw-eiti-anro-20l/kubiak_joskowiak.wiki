# Żółw

Pakiet z symulatorem żółwia można zainstalować komendą `sudo apt-get install ros-melodic-turtlesim`
Domyślna przestrzeń nazw to `/turtle1`

## Uruchamianie
Pakiet po pobraniu wymaga zastosowania komendy `catkin_make` w folderze głównym przestrzeni roboczej. Następnie należy użyć komendy `roslaunch project1_turtle project1_turtle.launch` aby go uruchomić.

## Używane tematy
* `/turtle1/cmd_vel`
  * typ: `geometry_msgs/Twist`
  * opis: komendy zadające ruch żółwia

## Węzły
* `/op` - węzeł odpowiadający za sterowanie żółwiem
  * publikuje: `/turtle1/cmd_vel`
* `/sim` - symulator żółwia
  * subskrybuje: `turtle1/cmd_vel`
