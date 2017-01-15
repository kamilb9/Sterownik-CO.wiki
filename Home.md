# Sterownik CO

## Sterownik na bazie Arduino Uno. Docelowo ma posiadać funkcje: 

- palenia z algorytmem zmniejszania mocy wraz z dojściem do temperatury zadanej (PID);
- pomiar temperatury spalin poprzez termoparę z modułem Max6675;
- pomiar temperatury w pieca (CO), podajnika, ciepłej wody w bojlerze (CWU) i wewnątrz domu realizowany poprzez cyfrowe czujniki dallas DS1820;
- alarm po przekroczeniu temperatury max dla pieca (wyłączenie dmuchawy i podajnika oraz włączenie pomp);
- alarm w przypadku przegrzania podajnika poprzez cofnięcie się żaru do środka zasobnika z paleniska (włączenie podajnika na czas wypchnięcia z podajnika żaru;
- alarm niskiego poziomu węgla w zasobniku poprzez badanie odległości czujnikiem ultradźwiękowym w komorze zasobnika;
- połączenie z siecią poprzez moduł Ethernet;

Zmniejszanie mocy ma się odbywać nie tylko poprzez zmniejszanie siły nadmuchu ale i zmniejszanie czasu podawania ekogroszku podajnikiem (im mniej mocy potrzeba dla podtrzymania temperatury zadanej tym krótszy czas podawania i mniejsza moc dmuchawy). 