# Pliki źródłowe i ich opis
## **oint.py**
Plik z węzłem klienta służącego do generowania trajektorii. Zawiera następujące parametry:
* **param_a** 
> dla trejektorii elipsy: półoś wielkia elipsy
> dla trajektorii spirali: wysokość 
* **param_b**
> dla trejektorii elipsy: półoś małą elipsy
> dla trajektorii spirali: promień
* **type** typ trajektorii, istnieją dwie możliwości wyboru:
> ellipse
> spiral
* **time_of_move** czas w jakim dana trajektoria zostanie wykreślona

## **oint_srv.py**
Plik z węzłem serwisu odpowiedzialnego za generowanie trajektorii. 

## **ikin.py**
Plik, w którym wykorzystywana jest odwrotna kinematyka manipulatora. Na podstawie położenia końcówki są wyznaczane odpowiednie wartości dla zmiennych złączowych.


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

# Schemat
![](https://github.com/pw-eiti-anro-21l/podpora_przygoda/blob/main/lab5/pictures/schemat.png)
