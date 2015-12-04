Robot śledzący linię R2D3. 
Zespół: Michał Pilarek i Kacper Szczypior

Konstrukcja: Robot jest trójkołowcem: z przodu posiada dwa koła napędzane niezależnymi silnikami (napęd różnicowy), których szeroki rozstaw zapewnia wysoką precyzję sterowania obrotem. Z tyłu użyliśmy koła kulowego. Konstrukcja nie jest bez wad: szeroki rozstaw oraz wysoki środek ciężkości powodował, że robot przy gwałtownym zatrzymaniu przechylał się do przodu. Z tego powodu musięliśmy dociążyć tylne koło, stąd "koła zapasowe na trudne warunki terenowe". Niestety, robot nie jest skonfigurowany pod te koła, pełnią one funkcję wyłącznie ozdobne, tak jak "skrzydła". Mimo to robot wygląda niezwykle stylowo:

![](http://snag.gy/38ftr.jpg)






Jeśli chodzi o dobór czujników postanowiliśmy użyć dwóch czujników światła (precyzyjna jazda oraz przejazd przez krzyżówki na wprost wydawał nam się niezwykle skomplikowany gdy myśleliśmy nad zastosowaniem tylko jednego czujnika), oraz jednego czujnika podczerwieni z przodu. Wiedzieliśmy, że przeszkoda jest zawsze taka sama i możemy omijać ją zawsze z tej samej strony.

Algorytm: Poza krzyżówkami robot wykorzystuje tylko jeden czujnik, który w podstawowym trybie pracuje podobnie do regulatora PID, który stara się śledzić krawędź linii. Na początku kalibrujemy czujniki dla kolorów czarnego i białego, oraz przyjmujemy, że robot śledzi krawędź poprawnie, kiedy wartość na czujniku jest równa średniej arytmetycznej z tych dwóch kolorów. Parametry dobieraliśmy eksperymentalnie, wiedząc, że człon różniczkujący musi być dosyć dominujący, aby z sukcesem pokonać zakręty dziewięcdziesięciostopniowe. Pomimo długiej regulacji nie mogliśmy się jednak pozbyć oscylacji. Rozwiązaniem okazało się być nieznaczne zwiększenie odległości między czujnikami a podłogą. Po zwiększeniu prędkości okazało się, że robot czasami gubi krawędź linii. Postanowiliśmy temu zapobiec implementując funkcję szukającą, która po wyjeździe na białe pole obracała by robota dziewięćdziesiąt stopni w lewo oraz w prawo w poszukiwaniu linii, która znaleziona kończy działanie tej funkcji. Problemem było odpowiednie skonfigurowanie momentów wywołania tej funkcji- czasami czujniki wskazywały całkowicie białe pole, jednak sterowanie było odpowiednie i nie należało przerywać jazdy, gdyż robot jechałby poprawnie. W związku z tym funkcję szukającą wywołujemy gdy dwanaście kolejnych odczytów z czujnika wskazuje prawie białe pole (wartość nieznacznie "poszarzona". Kolejnym problemem było ominięcie krzyżówki, które rozwiązaliśmy bardzo prosto wykorzystując fakt, że zawsze śledzimy lewą krawędź linii (patrząc z góry). Sednem problemu był fakt, że robot traktował krzyżówkę jak zakręt w lewo. Zamontowaliśmy drugi czujnik światła na prawo od poprzedniego (orientacja taka sama), oraz nieznacznie do przodu, a w algorytmie ustawiliśmy jazdę do przodu, jeśli robot na sterowaniu silników podawał ostry skręt w lewo, a drugi czujnik zbierał odczyt o czarnym polu. Ostatnim problemem było ominięcie przeszkody, naszym rozwiązaniem jest czujnik podczerwieni z przodu i ustawienie "na pamięć" omijanie przeszkody. W związku z tym, że jeździmy w ten sposób dodaliśmy krótki okres wolnej jazdy przed ominięciem przeszkody, żeby na pewno robot był idealnie prosto ustawiony na linii. Następnie skręcamy w lewo o dziewięćdziesiąt stopni, krótka jazda na wprost, dziewięćdziesiąt stopni w prawo, krótka jazda na wprost, ostatni zakręt nieco łagodniejszy i jazda na wprost aż z czujnika odczytamy powrót na czarną linię. Wtedy następuję powrót do podstawowego algorytmu.

Rozkład czujników:
![](http://snag.gy/7n4wz.jpg)


Robot jeździ dosyć wolno, jednak jego największą zaletą jest dokładność- na zawodach nie pomylił się ani razu. Efekt końcowy można podziwiać na filmiku:
https://www.youtube.com/watch?v=dDqo3A8hWzY&feature=youtu.be
