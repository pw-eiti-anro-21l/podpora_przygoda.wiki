## **Opis plików źródłowych**
**lab1_v2_publisher.py** - plik główny odpowiedzialny za poprawne funkcjonowanie całego programu.

**lab1_v2_launch.py** - plik roslaunch odpowiedzialny za uruchomienie poszczególnych węzłów (turtlesim_node i lab1_publisher)

## **Instrukcja uruchomienia**
1. Na początku z repozytorium należy pobrać paczkę, 
2. Zbudować paczkę stosując komendę `colcon build`
3. Po przejściu do pliku roboczego użyć komendy `. install/setup.bash`
4. Wywołać komendę `ros2 launch lab1 lab1_lauch.py`

Domyślnie do sterowania w programie przeznaczone są następujące klawisze:
* **w** - góra
* **s** - dół
* **a** - lewo 
* **d** - prawo

## **Schemat**
![](https://github.com/pw-eiti-anro-21l/podpora_przygoda/blob/main/manipulator/urdf_tutorial/pictures/schemat.png)
