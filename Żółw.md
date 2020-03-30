# Żółw

Pakiet [turtlesim](http://wiki.ros.org/turtlesim) można zainstalować komendą `sudo apt-get install ros-melodic-turtlesim`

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

## Schemat komunikacji
![Schemat komunikacji](https://i.imgur.com/3J3N9K5.png)

## Parametry

Kody klawiszy zadających odpowiednio w układzie współrzędnych związanym z żółwiem ruch (domyślne wartości w nawiasach):
* `/keycode_F` (`w`) - do przodu
* `/keycode_B` (`s`) - do tyłu
* `/keycode_L` (`a`) - obrotowy w lewo
* `/keycode_R` (`d`) - obrotowy w prawo

Kody działają na zasadzie:
* klawisz `w` -> kod `w`
* klawisz `f` -> kod `f`

Kody można zmieniać w pliku .launch.
Można zrobić to też bezpośrednio w serwerze parametrów przed uruchomieniem pakietu, po uprzednim zakomentowaniu odpowiednich linijek z pliku .launch, lub przy uruchamianiu turtle_wasd_op poleceniem rosrun niezależnie.

