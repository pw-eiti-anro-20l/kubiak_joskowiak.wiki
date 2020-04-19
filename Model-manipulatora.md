## Model manipulatora

Model wykonany na podstawie tabeli parametrów DH

|a_i-1|d_i|alpha_i-1|theta_i|
|-----|---|---------|-------|
|0|d_1|0|0|
|0|d_2|pi/2|pi/2|
|0|d_3|pi/2|pi/2|

I następującej kolejności operacji

![Imgur](https://i.imgur.com/CwB814V.png)

## Uruchamianie

Aby uruchomić model z ruchomymi stawami należy użyć komendy 

`roslaunch project2_dhmanip runrviz.launch`

a następnie

`roslaunch project2_dhmanip manip.launch`.

Aby uruchomić model bez ruchomych stawów: 

`roslaunch project2_dhmanip runrviz.launch model:="[path to kubiak_joskowiak]/project2_dhmanip/urdf/manip_fixed.urdf"`

## Schematy komunikacji

### Komunikacja przy nieruchomych stawach

![Imgur](https://i.imgur.com/0hKzGYq.png)

### Komunikacja przy ruchomych stawach

![Imgur](https://i.imgur.com/jjIuXLL.png)

