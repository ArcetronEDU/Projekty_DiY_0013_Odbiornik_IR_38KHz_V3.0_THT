# Projekty_DiY_0013_Odbiornik_IR_38KHz_V3.0_THT

Materiały dodatkowe do filmów "Arduino to takie proste" (https://www.youtube.com/@arcetron)
Pliki są w formacie wektorowym [.svg] i możesz je otworzyć i wydrukować używając programu: InkScape

- Projekt Odbiornika sterowania pilotami podczerwieni 38KHz, odbiornik jest używany z Arduino Uno R3
- Domyślnie wyjście OUT podłączamy do pinu cyfrowego nr. 7
- Arduino pełni funkcje dekodowania kodu pilota
- Płytka z odbiornikiem IR może działać bez udziału Arduino jako tester działania pilotów na częstotliwość 38KHz
- Płytka Odbiornika jest zabezpieczona przed odwrotnym podłączeniem polaryzacji ( dioda 1N5818 )
- Użycie diody zabezpieczającej 1N5818 powoduje niewielki spadek napięcia, do tego celu nie można używać innej diody prostowniczej typu: 1N4007 i podobne . . .
- Zasilanie odbiornika to 5V ale sam czujnik ma szerszy zakres działania 2.5 - 5.5V
- Bardzo ważna uwaga: tanie czujniki IR VS1838B mają wadę są nieodporne na zakłócenia EM, od zasilaczy impulsowych czy lamp LED
- Konsekwencje użycie VS1838B , mogą występować niewielkie zakłócenia odbierając losowe impulsy ( miganie diody led bez użycia pilota)
- Można ograniczyć zakłócenia przypadkowych impulsów stosując dodatkowy kondensator oznaczony jako: C5 - 4.7nF
- Jeśli zakłócenia będą silne można też zmienić wartość rezystora: R1 - 47Ω na 100Ω 
- Każdy odbiornik podczerwieni jest wrażliwy na światło, lepsze markowe odbiorniki mają filtry, jednak dobrym zabiegiem jest używanie obok czujnika IR diodę Led
  koloru zielonego (bezpiecznie), poza zakresem 940nm.
- Zalecane używanie czujników IR typu: TSOP34838, TSOP4838 firmy VISHAY są wyposażone w filtry pasmowe i obwody AGC automatycznej regulacji wzmocnienia, ograniczając zakłócenia EM


Wszystkie grafiki są mojego autorstwa, możesz je pobrać i używać
© 2026 ARCETRON https://creativecommons.org/licenses/by-nc/4.0/legalcode.pl
Licencja: Creative Commons BY‑NC 4.0

Oznacza to, że:
- możesz kopiować, udostępniać i używać tej pracy za darmo,
- możesz ją modyfikować i tworzyć na jej podstawie własne materiały,
- musisz podać autora w sposób wskazany przez twórcę,
- nie wolno używać tej pracy w celach komercyjnych,
- nie wolno sprzedawać tej pracy ani wykorzystywać jej w płatnych projektach,
- jeśli publikujesz zmodyfikowaną wersję, również musisz podać autora oryginału,
- licencja nie ogranicza praw autora do komercyjnego wykorzystania własnej pracy. 
