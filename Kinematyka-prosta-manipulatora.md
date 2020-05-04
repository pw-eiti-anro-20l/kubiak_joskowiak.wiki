## Wstęp

W zadaniu należało stworzyć dwa programy do rozwiązywania kinematyki prostej robota z poprzedniego zadania, jeden przy użyciu macierzy przekształceń jednorodnych i jeden przy użyciu łańcucha kinematycznego z modułu ros kdl.
Pierwszy z tych solverów w rviz-ie jest reprezentowany przez zieloną kostkę a drugi przez czerwoną kulę. Solvery przestają publikować nowe pozycje i zgłaszają błąd w przypadku przekroczenia ruchomości stawu.

## Uruchamianie

Aby uruchomić model należy użyć komendy

`roslaunch project3_dkin full.launch`

### Parametry

Przy uruchamianiu pliku `full.launch`, można na końcu komendy dodać parametry opisujące wymiary robota, np.
`roslaunch project3_dkin full.launch d1:=0.5 d3:=0.3`

Pełna lista parametrów:

- `d1`, domyślna wartość `0.2` - długość 1. członu
- `d2`, domyślna wartość `0.2` - długośc 2. członu
- `d3`, domyślna wartość `0.2` - długość 3. członu
- `base_diam`, domyślna wartość `0.4` - średnica podstawy
- `base_height`, domyślna wartość `0.1` - wysokość podstawy
- `link_diam`, domyślna wartość `0.05` - średnica członu
- `tool_length`, domyślna wartość `0.05` - długość narzędzia na końcu manipulatora

## Schemat komunikacji

Rviz czyta równierz oba tematy '/*kdl_dkin/marker', co z jakiegoś powodu na grafie jest niewidoczne.

![Imgur](https://imgur.com/6B0n15S.png)

## Testy

Testy przedstawiono w formie wideo.
Zielona kostka to wersja bez kdl, czerwona kulka to wersja z kdl.

[![Video missing?](https://img.youtube.com/vi/BdZyhqIsbzI/0.jpg)](https://youtu.be/BdZyhqIsbzI)

Zgłaszanie błędu przy przekroczeniu ruchomości stawu. Analogicznie dla pozostałych stawów.

![Image missing?](https://i.imgur.com/sus9WC6.png)

### Wykres orientacji końcówki manipulatora
Orientacja jest stała, ponieważ wszystkie stawy są translacyjne
![Imgur](https://i.imgur.com/bZlC4KY.png)

### Pozycje x, y, z

Dla obu tematów `kdl_dkin/pose` i `nonkdl_dkin/pose` pozycje na odpowiednich współrzędnych się pokrywają

#### Pozycja x
![Imgur](https://i.imgur.com/6M3qQOL.png)

#### Pozycja y
![Imgur](https://i.imgur.com/0REpHw0.png)

#### Pozycja z
![Imgur](https://i.imgur.com/BL5yakr.png)

