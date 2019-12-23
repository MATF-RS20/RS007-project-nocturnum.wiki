### Providni objekti
Napravljena klasa HidableObject.
Objekti ove klase imaju 2 materijala, solidni i providni.
Napravljena funkcija koja radi raycasting-a od kamere do lika i detektuje koliziju sa objektima. Objekti koji zaklanjaju lika se dodaju u niz, potom se objektima u nizu postavlja drugi, providni materijal. Providni materijal je inicijalno isti kao solidni, ali omoguceno je menjaje vidljivosti preko parametra. U svakom frejmu se vrednost vidljivosti smanjuje dok se ne dodje do fiksiranog minimuma. 
Ako se prilikom raycast-ovanja utvrdi da objekat vise ne zaklanja lika, izbacuje se iz niza i materijalu se na isti nacin inkrementira vidljivost, gde se na kraju zamenjuje solidnim materijalom kada vidljivost dodje do 1.
 
Takodje je ubacena mehanika da zadavanje pozicije na koju likovi treba da stignu ignorise objekte, vec vazi samo za teren.
# Planovi za sledece commitove:
* Generacija nasumicnog terena
* Ubacivanje protivnika
* Postavljanje osnova za AI
* Interfejs za borbu