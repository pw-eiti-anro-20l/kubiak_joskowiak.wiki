# pakiet project5_inkin

Pakiet zawiera dwa węzły: 
1. `inkin.py` rozwiązujący zadanie odwrotnej kinematyki; 
2. `ocmd.py` umożliwiający wykonywanie figur pozycją zadaną końcówki.

## Instalacja i uruchamianie

pakiet `project5_inkin` polega na pakietach `project3_dkin` i `project4_intpol`, należy pobrać oba pakiety i użyć komendy `catkin_make` w folderze `catkin_ws`.

Aby uruchomić rviz i model należy użyć

`roslaunch project5_inkin simulation.launch`

`roslaunch project5_inkin intpol.launch`

### Parametry

Przy uruchamianiu pliku `simulation.launch`, można na końcu komendy dodać parametry opisujące wymiary robota, np.
`roslaunch project5_inkin simulation.launch d1:=0.5 d3:=0.3`

Pełna lista parametrów w [opisie pakietu project4_intpol](https://github.com/pw-eiti-anro-20l/kubiak_joskowiak/wiki/Interpolacja).
----------------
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