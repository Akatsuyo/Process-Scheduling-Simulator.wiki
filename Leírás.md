# Processzus ütemező
## Rövid leírás:
A program célja a CPU ütemezők működésének szimulálása c# nyelven.
## Használata:
### 1.: Egy grafikus felületen lehet a processzusokat létrehozni, módosítani, vagy törölni.
A processzusoknak  van több jellemző paramétere:
* Azonosító
* I/O valószínűség (az esély arra, hogy a következő tick-nél IO műveletet fog végrehajtani)
* I/O gyorsaság (ezzel azt szimuláljuk, hogy milyen IO eszközre vár a processzus: gyors-Ram,közepes-HDD,lassú-User)
* Szükséges idő (ezzel egy kicsit csalunk, mert a valóságban nem tudja az ütemező, hogy mikor lesz vége egy folyamatnak)
Van mód a processzusok inputból való betöltésére.
A szimuláció előtt itt még meg kell adunk a használt ütemezőt, illetve a szimulálás sebességét.
### 2.: Szimuláció: A választott ütemező fogja meghatározni, hogy mikor melyik processzus fog CPU időt kapni, illetve blokkolódni.
A folyamatoknak 4 állapotuk van:
* READY -új folyamat
* RUNNING -cpu-ban
* WAITING -IO művelet
* DEAD -végzett

Amint lefutott a szimuláció, lehetőség adódik exportálni fájlba, ami kilistázza a folyamatokat paraméterekkel együtt, a használt ütemezőt, és minden állapotváltáskor az aktuális és a várólistán lévő folyamatok állapotát.

