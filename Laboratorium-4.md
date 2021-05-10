# Pliki źródłowe i ich opis 
## jint_srv.py
Plik z węzłem serwisu służący do obsługi interpolacji. Do wyboru są dwie metody interpretacji: liniowa (linear) oraz rozszerzona- wielomianowa 3 stopnia (polynomial). Publikowanie kolejnych położeń stawów odbywa się co okres próbkowania równy 0.1 s. 
## jint.py
Plik z węzłem klienta służący do obsługi interpolacji. Przy wywołaniu należy podać odpowiednie parametry: położenia zadane w stawach, czas i rodzaj interpolacji (linear lub polynomial).
## oint_srv.py
Plik z węzłem serwisu służący do obsługi interpolacji. Tak jak w przypadku pliku jint_srv.py są dwie metody interpolacji. W tym przypadku interpolacja odbywa się w przestrzeni operacyjnej. 
## oint.py
Plik z węzłem klienta służący do obsługi interpolacji. Przy wywołaniu należy podać odpowiednie parametry: położenia zadane w stawach, kąty wyrażone w stopniach, czas i rodzaj interpolacji (linear lub polynomial).

# Uruchomienie programu 
Przy wykonywaniu tego zadania konieczne jest zainstalowanie nowego pakietu za pomocą komendy:` pip3 install transforms3d`.

## Interpolacja w przestrzeni roboczej
1. Na początku w osobnych oknach należy zbudować paczki: **interfaces** oraz **lab4 **za pomocą poniższych komend:
* `colcon build --symlink-install --packages-select interpolation`
* `colcon build --symlink-install --packages-select lab4`
2. W kolejnym oknie trzeba uruchomić program Rviz2 stosując komendę: ros2 launch `lab4 demo.launch.py`
3. Na koniec w osobnych oknach należy węzły z serwisem oraz klientem tak jak niżej:
* `ros2 run lab service`
* `ros2 run lab4 client_oint  [x y z] [czas] [typ]`

## Interpolacja w przestrzeni operacyjnej
1. Na początku w osobnych oknach należy zbudować paczki: **interfaces** oraz **lab4 **za pomocą poniższych komend:
* `colcon build --symlink-install --packages-select interpolation`
* `colcon build --symlink-install --packages-select lab4`
2. W kolejnym oknie trzeba uruchomić program Rviz2 stosując komendę: ros2 launch `lab4 demo2.launch.py`
3. Na koniec w osobnych oknach należy węzły z serwisem oraz klientem tak jak niżej:
* `ros2 run lab service_oint`
* `ros2 run lab4 client_oint  [x y z] [roll pitch yaw] [czas] [typ]`

# Wizualizacje
## Interpolacja w przestrzeni roboczej
![](https://github.com/pw-eiti-anro-21l/podpora_przygoda/blob/main/lab4/pictures/wizualizacja_jint.png)
## Interpolacja w przestrzeni operacyjnej
![](https://github.com/pw-eiti-anro-21l/podpora_przygoda/blob/main/lab4/pictures/wizualizacja_oint.png)
# Przeprowadzone testy 
## Interpolacja w przestrzeni roboczej
### Położenie przy interpolacji liniowej
![](https://github.com/pw-eiti-anro-21l/podpora_przygoda/blob/main/lab4/pictures/pose_oint_linear(5%2C6%2C7).png)
### Orientacja przy interpolacji liniowej
![](https://github.com/pw-eiti-anro-21l/podpora_przygoda/blob/main/lab4/pictures/pose_oint_linear_orientation.png)
### Położenie przy interpolacji wielomianowej
![](https://github.com/pw-eiti-anro-21l/podpora_przygoda/blob/main/lab4/pictures/oint_polynomial(5%2C6%2C7).png)
### Orientacja przy interpolacji wielomianowej
![](https://github.com/pw-eiti-anro-21l/podpora_przygoda/blob/main/lab4/pictures/oint_polynomial_orientation.png)