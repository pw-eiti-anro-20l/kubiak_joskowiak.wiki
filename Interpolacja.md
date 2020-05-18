# project4_intpol

Pakiet zawiera dwa węzły: 
1. `jint.py` umożliwia zadawanie docelowej konfiguracji złączy robota, dokładnego czasu zmiany konfiguracji i limitu przypieszenia dla nieliniowej interpolacji prędkości; 
2. `oint.py` umożliwia zadawanie położenia i obrotu układu współrzędnych, a także dokładnego czasu zmiany tych parametrów.

## Instalacja i uruchamianie

pakiet `project4_intpol` polega na pakiecie `project3_dkin`, należy pobrać oba pakiety i użyć komendy `catkin_make` w folderze `catkin_ws`.

Aby uruchomić rviz i model należy użyć

`roslaunch project4_intpol simulation.launch`

`roslaunch project4_intpol intpol.launch`

### Parametry

Przy uruchamianiu pliku `simulation.launch`, można na końcu komendy dodać parametry opisujące wymiary robota, np.
`roslaunch project4_intpol simulation.launch d1:=0.5 d3:=0.3`

Pełna lista parametrów:

- `d1`, domyślna wartość `0.2` - długość 1. członu
- `d2`, domyślna wartość `0.2` - długośc 2. członu
- `d3`, domyślna wartość `0.2` - długość 3. członu
- `base_diam`, domyślna wartość `0.4` - średnica podstawy
- `base_height`, domyślna wartość `0.1` - wysokość podstawy
- `link_diam`, domyślna wartość `0.05` - średnica członu
- `tool_length`, domyślna wartość `0.05` - długość narzędzia na końcu manipulatora

## Usługi

Komendy należy poprzedzić `rosservice call`

1. `/jint_control_srv -- 'quartic/linear' joint1 joint2 joint3 move_time accel_limit`, przykładowo
   
> `/jint_control_srv -- 'quartic' -0.1 -0.3 -0.2 3 0.5`
2. /oint_control_srv -- 'quartic' x y z r p y move_time, przykładowo

> `/oint_control_srv -- 'quartic' -0.5 -0.5 0.5 -1.57 0 0 5.0`
3. `/jint_clear_srv` czyści wyświetlaną ścieżkę końcówki robota
4. `/oint_clear_srv` czyści wyświetlaną ścieżkę początku układu współrzędnych


## Wyprowadzenie wielomianu zadającego prędkość zmian konfiguracji i maksymalnego przyspieszenia
![Imgur](https://i.imgur.com/n5UTXfK.png)

## Schemat komunikacji
![Imgur](https://i.imgur.com/4ejHv40.png)

węzeł `oint` publikuje:
1. aktualną pozycję i obrót na temat `/oint/coordinate_system1_pose`
2. ścieżkę ruchu na temat `/oint/coordinate_system1_path`, które są czytane bezpośrednio przez rviz.

węzeł `jint` publikuje:
1. aktualną konfigurację robota na temat `/joint_states`
2. ścieżkę ruchu końcówki robota na temat `/jint/end_effector_path`

węzeł `kdl_dkin` odpowiada za śledzenie pozycji końcówki robota, publikuje
1. pozycję i orientację końcówki robota na temat `/kdl_dkin/pose`
2. marker z pozycją i orientacją końcówki robota na temat `/kdl_dkin/marker`

## Testy
### Węzeł `jint`, interpolacja wielomianowa
![Imgur](https://i.imgur.com/MoJdkTp.png)

Przebiegi zmiennych są ciągłe, zmiany konfiguracji gładko przyspieszają i gładko hamują - nie ma "szarpnięcia" przy ruszaniu
### Węzeł `jint`, interpolacja liniowa
![Imgur](https://i.imgur.com/YXjy2wt.png)

Przebiegi zmiennych są ciągłe, ale występują duże przyspieszenia - "szarpnięcia" podczas ruszania i hamowania
### Węzeł `oint`, interpolacja wielomianowa
![Imgur](https://i.imgur.com/AB8pC2v.png)

Przebiegi zmiennych są ciągłe, zmiany konfiguracji gładko przyspieszają i gładko hamują - nie ma "szarpnięcia" przy ruszaniu
### Węzeł `oint`, interpolacja liniowa
![Imgur](https://i.imgur.com/CF8S2pm.png)

Przebiegi zmiennych są ciągłe, ale występują duże przyspieszenia - "szarpnięcia" podczas ruszania i hamowania

### Wnioski

Lepszym sposobem interpolacji w rzeczywistych robotach jest interpolacja wielomianowa, gdyż uwzględnia ona bezwładność fizycznego systemu: eliminuje "szarpnięcia" poprzez stopniowe zwiększanie i zmniejszanie przyspieszenia. Interpolacja liniowa zwiększa prędkość z zerowej do docelowej w ciągu jednego kroku pętli sterującej, co skutkuje dużymi przyspieszeniami, np dla kroku 0.05s i prędkości docelowej 0.1m/s przyspieszenie chwilowe wynosi 2m/s^2, a w następnym kroku już 0m/s^2, ponieważ prędkość jest stała w czasie ruchu.