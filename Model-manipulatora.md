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

### Parametry

Przy uruchamianiu pliku `runrviz.launch`, można na końcu komendy dodać parametry opisujące wymiary robota, np.
`roslaunch project2_dhmanip runrviz.launch d1:=0.5 d3:=0.3`

Pełna lista parametrów:

- `d1`, domyślna wartość `0.2` - długość 1. członu
- `d2`, domyślna wartość `0.2` - długośc 2. członu
- `d3`, domyślna wartość `0.2` - długość 3. członu
- `base_diam`, domyślna wartość `0.4` - średnica podstawy
- `base_height`, domyślna wartość `0.1` - wysokość podstawy
- `link_diam`, domyślna wartość `0.05` - średnica członu
- `tool_length`, domyślna wartość `0.05` - długość narzędzia na końcu manipulatora





## Schematy komunikacji

### Komunikacja przy nieruchomych stawach

![Imgur](https://i.imgur.com/0hKzGYq.png)

### Komunikacja przy ruchomych stawach

![Imgur](https://i.imgur.com/jjIuXLL.png)

