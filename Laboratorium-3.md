# Pliki źródłowe i ich opis
## nonkdl_dkin.py 
Węzeł wykorzystywany do wyznaczania końcówki narzędzia, rozwiązujący metodą analityczną prostą kinematykę robota.Węzeł otrzymuje informacje o położeni stawów przez subksybcję tematu **joint_states** a wyniki publikuje na temacie **pose_stamped**.

## kdl_dkin.py 
Węzeł wykorzystywany do wyznaczania końcówki narzędzia przy zastosowaniu biblioteki PyKDL. Węzeł kdl_dkin.py tak samo jak węzeł nondkl_dkin.py publikuje obliczone wyniki na temacie **pose_stamped_kdl** i otrzymuje informacje o aktualnym położeniu stawów dokonując subskrybcji tematu **joint_states**. 

# Uruchomienie programu 
1. Zbudowanie pakietu:`colcon build --symlink-install --packages-select lab3_v2`
2. W nowym oknie należy uruchomić plik launch: `ros2 launch lab3_kinematyka_prosta lab3.launch.py`
3. W kolejnych oknach uruchomić węzły służące do rozwiązania prostej kinematyki manipulatora:
* w przypadku węzła kdl: `ros2 run lab3_v2 kdl`
* w przypadku węzła nonkdl:`ros2 run lab3_v2 nonkdl`

# Schemat
![](https://github.com/pw-eiti-anro-21l/podpora_przygoda/blob/main/lab3_v2/schemat.png)
# Symulacja w programie RViz2 
![](https://github.com/pw-eiti-anro-21l/podpora_przygoda/blob/main/lab3_v2/poprawny_schemat.png)

Zarówno końcówki obrazujące układy współrzędnych pochodzące od węzłów kdl nonkdl. W celu ich odróżnienia zmienione poszczególne długości oraz szerokości końcówek. 

# Problemy z węzłem kdl
![](https://github.com/pw-eiti-anro-21l/podpora_przygoda/blob/main/lab3_v2/problematyczny_schemat.png)
![](https://github.com/pw-eiti-anro-21l/podpora_przygoda/blob/main/lab3_v2/pozycje_kdl_i_nonkdl.png)

# Testy
Testów dokonano przy użyciu programu rqt_plot. Sprawdzono położenie oraz orientację końcówki w trakcie zmian jej położenia. Efekty uwieczniono na poniższych wykresach:
![](https://github.com/pw-eiti-anro-21l/podpora_przygoda/blob/main/lab3_v2/wykres1.png)

![](https://github.com/pw-eiti-anro-21l/podpora_przygoda/blob/main/lab3_v2/wykres2.png)
