# Pliki źródłowe i ich opis
* **oint.py**
* **oint_srv.py**
* **ikin.py**

# Uruchomienie programu
1. Na początku w osobnych oknach należy zbudować paczki: **interfaces** oraz **lab5** za pomocą poniższych komend:
* `colcon build --symlink-install --packages-select interpolation`
* `colcon build --symlink-install --packages-select lab5`
2. W kolejnym oknie trzeba uruchomić program Rviz2 stosując komendę: `ros2 launch lab5 demo.launch.py`
3. Następnie uruchamiamy węzęł ikin za pomocą komendy:
`ros2 run lab5 ikin`
4. W osobnych oknach należy uruchomić węzły z serwisem oraz klientem tak jak niżej:
* `ros2 run lab5 service_oint`
* `ros2 run lab5 client_oint  [parametr_a] [parametr_b] [trajektoria] [czas]`

# Wizualizacje
## Trajektoria: elipsa 
![](https://github.com/pw-eiti-anro-21l/podpora_przygoda/blob/main/lab5/pictures/ellipse_1.png) 
![](https://github.com/pw-eiti-anro-21l/podpora_przygoda/blob/main/lab5/pictures/ellipse_2.png)

## Trajektoria: spirala
![](https://github.com/pw-eiti-anro-21l/podpora_przygoda/blob/main/lab5/pictures/spiral_1.png) ![](https://github.com/pw-eiti-anro-21l/podpora_przygoda/blob/main/lab5/pictures/spiral_2.png)
