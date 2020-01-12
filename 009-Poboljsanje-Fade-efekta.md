# Poboljsanje Fade efekta

Ispravljen bug gde efekat nije bio gladak (javljalo se seckanje pri smanjivanju providnosti).
Promenjen providni materijal - umesto klasicnog smanjivanja vidljvosti primenjuje se efekat 'Temporal dithering'. Primenom materijala koji koristi ovu tehniku ne renderuju se svi pikseli nekog objekta, vec proredjen skup piksela. Ovi postizeno lepsi efekat i bolju providnost.

### Planovi za sledeci commit:
* Glavni meni i Loading screen
* Doradjivanje scene
* Osvetljenje