.## Tablica z parametrami DH
Poniższe parametry przedstawione w tabeli służą do stworzenia zbudowania robota. 

![](https://github.com/pw-eiti-anro-21l/podpora_przygoda/blob/main/manipulator/urdf_tutorial/pictures/tablica_DH.png)

## Wizualizacja manipulatora przy użyciu programu RViz2
### Stawy zablokowane
![](https://github.com/pw-eiti-anro-21l/podpora_przygoda/blob/main/manipulator/urdf_tutorial/pictures/static.png)

### Stawy ruchome
![](https://github.com/pw-eiti-anro-21l/podpora_przygoda/blob/main/manipulator/urdf_tutorial/pictures/dynamic.png)
![](https://github.com/pw-eiti-anro-21l/podpora_przygoda/blob/main/manipulator/urdf_tutorial/pictures/din.png)

## Schemat systemu
### Stawy zablokowane
Informacje na temat dokładnych położeń robota i jego elementów są publikowane na temacie **_tf_** przy użyciu węzła **_robot state publisher_**. Temat **_robot description_** odpowiada za połączenie z wizualizatorem. ![](https://github.com/pw-eiti-anro-21l/podpora_przygoda/blob/main/manipulator/urdf_tutorial/pictures/static_graph.png)

### Stawy ruchome
Oprócz węzła **_robot state publisher_** jest obecny także węzeł _**joint state publisher gui **_ . Jest on odpowiedzialny za generowanie wartości złączowych, w przypadku tego manipulatora zarówno kątów obrotu jak i przesunięć. Te informacje są publikowane na temacie **_joint states_** . 
![](https://github.com/pw-eiti-anro-21l/podpora_przygoda/blob/main/manipulator/urdf_tutorial/pictures/dynamic_graph.png)

## Sposób uruchomienia
1. Pakiety, które należy zainstalować przed uruchomieniem wraz z odpowiednimi komendami:
* `sudo apt install ros-foxy-xarco`
* `sudo apt install ros-foxy-joint-state-publisher`, `sudo apt install ros-foxy-joint-state-publisher-gui`
* `pip3 install mathutils`
2. Należy zbudować odpowiednią paczkę stosując poniższą komendę:
`colcon build --symlink-install --packages-select urdf_tutorial`
Następnie trzeba dołączyć pliki źródłowe przy użyciu komendy:
`source install/setup.bash `
3. Istnieją dwie możliwości uruchomienia robota: z zablokowanymi lub ruchomymi stawami. W przypadku chęci uruchomienia robota z zablokowanymi stawami w konsoli należy wpisać komendę:
`ros2 launch urdf_tutorial demo.launch.py`
 W przypadku robota z ruchomymi stawami należy skorzystać z dwóch okien konsoli. W pierwszej trzeba użyć komendy:
`ros2 launch urdf_tutorial demo_dynamic_1.launch.py`,
natomiast w drugiej konsoli:
`ros2 launch urdf_tutorial demo_dynamic_2.launch.py` 
przy jednoczesnym dołączeniu plików źródłowych (`source install/setup.bash ` ).
Odpowiednio poruszając suwakami, które pojawią się na ekranie przy okazji ukazania się wizualizacji robota można ustalać położenie członów robota.

