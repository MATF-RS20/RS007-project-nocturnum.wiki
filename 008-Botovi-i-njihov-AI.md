# Botovi i njihov AI

Ubaceni modeli za botove (inicijalno je model isti kao model nasih likova, s tim sto se krece sporije i skaliran tako da bude manji). 
Zamisljeno je da botovi funkcionisu po sledecem principu:
* Postoje odredjeni tipovi prostorija u kojima se stvara Bot.
* Postoje odredjeni tipovi prostorija koje sadrze Waypoint (marker za bota).
* Waypoint-ovi su povezani u ciklicnu listu; svaki pokazuje na sledeci, a poslednji na prvi.
* Bot krece iz svoje pocetne prostorije, bira nasumicno prostoriju koja sadrzi Waypoint, i ide ka njemu.
* U trenutku kad dodje do cilja, kao novi cilj se postavlja Waypoint na koji ovaj pokazuje, i Bot krece na novom cilju.
* Ako Bot u nekom trenutku vidi naseg lika i dovoljno mu je blizu, prekinuce kretanje ka cilju i pocece da nas juri.
* Posto je nas lik brzi, ako napravimo dovoljno veliku distancu bezajuci od Bota, on ce nastaviti ka svom prvobitnom cilju.

Postoje 2 nacina da nas Bot detektuje, ako mu udjemo u vidno polje, ili ako mu se dovoljno priblizimo s ledja. Ako je pozicija Bota centar kruga, njegovo vidno polje je polovina kruga ordedjena njegovim smerom kretanja.

Trentuno ovaj sistem radi ako imamo jednog lika, u planu je napraviti da radi i za vise.

### Planovi za sledeci commit:
* Glavni meni i Loading screen 
* Doradjivanje scene
* Osvetljenje
* Poboljsanje Fade efekta za zaklanjajuce objekte