# Pakiet project5_inkin

Pakiet zawiera dwa węzły: 
1. `inkin.py` rozwiązujący zadanie odwrotnej kinematyki.
2. `ocmd.py` umożliwiający wykonywanie trajektorii końcówki robota.

## Instalacja i uruchamianie

Pakiet `project5_inkin` wykorzystuje pakiety `project3_dkin` i `project4_intpol`. Należy pobrać oba pakiety i użyć komendy `catkin_make` w folderze `catkin_ws`.

Aby uruchomić pakiet należy użyć komend:

`roslaunch project5_inkin simulation.launch`

`roslaunch project5_inkin intpol.launch`

### Parametry

Przy uruchamianiu pliku `simulation.launch`, można na końcu komendy dodać parametry opisujące wymiary robota, np.
`roslaunch project5_inkin simulation.launch d1:=0.5 d3:=0.3`

Pełna lista parametrów znajduje się w [opisie pakietu project4_intpol](https://github.com/pw-eiti-anro-20l/kubiak_joskowiak/wiki/Interpolacja).

### Węzły

Uruchomienie pakietu powoduje uruchomienie 6 węzłów:
1. `inkin` wykonujący odwrotną kinematykę robota
2. `ocmd` pozwalający zadawać trajektorię końcówki roboczej
3. `oint` z pakietu project4_intpol
4. `kdl_dkin` z pakietu project3_dkin
5. `robot_state_publisher` publikuje robota
6. `rviz` służący do wizualizacji robota i trajektorii

## Usługi

Ten pakiet wprowadza jedną usługę związaną z węzłem ocmd:
/ocmd_control_srv pozwalającą na zadawanie dwóch trajektorii końcówki roboczej:
1. prostokąta
2. elipsy

Użycie:
`rosservice call /ocmd_control_srv -- 'rectangle'/'ellipse' x y z a b N res t`
gdzie:

x,y,z - pozycja środka figury <br/>
a,b - parametry figury.Dla prostokąta są to długości odpowiednich boków, dla elipsy długości półosi. <br/>
N - liczba powtórzeń zadanej trajektorii. <br/>
res - Dla elipsy rozdzielczość przybliżenia elipsy ( 2pi/res ). Nieistotne dla graniastosłupa. <br/>
t - czas wykonywania operacji cząstkowej (ruch wzdłuż jednej krawędzi/odcinka).

Przykład:
>`rosservice call /ocmd_control_srv -- 'ellipse' 0.1 -0.1 0.1 0.05 0.1 2 20 0.1`

wykona 2 elipsy przybliżone 20 prostymi każda, z szybkością 0.1s na prostą.

## Schemat komunikacji
![Imgur](https://i.imgur.com/19fw5hu.png)

węzeł `ocmd` nie publikuje nic, tylko woła usługi węzła `oint`

węzeł `oint` publikuje:
1. aktualną pozycję i obrót na temat `/oint/coordinate_system1_pose`
2. ścieżkę ruchu na temat `/oint/coordinate_system1_path`, które są czytane bezpośrednio przez rviz.

węzeł `inkin`:
1. Subskrybuje `/oint/coordinate_system1_pose` skąd pobiera zadaną pozycję końcówki.
2. Publikuje `/joint_states` gdzie wystawia stany stawów potrzebne do osiągnięcia zadanej pozycji.

węzeł `kdl_dkin` odpowiada za śledzenie pozycji końcówki robota, używany do testów, publikuje
1. pozycję i orientację końcówki robota na temat `/kdl_dkin/pose`
2. marker z pozycją i orientacją końcówki robota na temat `/kdl_dkin/marker`

## Testy
### Prostokąt:
![Imgur](https://i.imgur.com/fGBOfJr.png)
![Imgur](https://i.imgur.com/OKNvyLX.png)

Jak widać odbiegów między pozycją publikowaną przez `oint` a pozycją końcówki wyliczaną przez `kdl_dkin` nie widać. Można więc uznać, że są one jednakowe.

### Elipsa:
![Imgur](https://i.imgur.com/Rh4NAgd.png)
![Imgur](https://i.imgur.com/3yMuabh.png)

Jak widać odbiegów między pozycją publikowaną przez `oint` a pozycją końcówki wyliczaną przez `kdl_dkin` nie widać. Można więc uznać, że są one jednakowe.
