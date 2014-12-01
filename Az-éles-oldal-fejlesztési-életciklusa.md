# Környezetek

## Éles/production

Az éles környezeten fut a mindenkori éles drupal.hu site. Egy előre elkészített git cimke van ide deployolva, amit a QA környezeten jóváhagyott a tesztelőcsapat. Ez a cimke nevében tartalmazza, hogy stabil, e.g. drupal.hu-1.x formátumban. Ha a tesztelés során egy RCx cimke lesz jóváhagyva, akkor abbol a revisionból kell egy production cimkét készíteni.

## Teszt

A teszkörnyezet célja, hogy az éles környezeten futó adatbázis és filerendszerre ráültetve publikus tesztelésen mehessen át az új kódbázis. A tesztkörnyezetre teszt (RCx) cimkéket deployol a karbantartó csapat, hogy fix kódbázist lehessen tesztelni.

## Dev

A fejlesztői környezet egy homokozó, ide barmilyen ágat, vagy cimkét lehet deployolni. Elsődleges célja a fejlesztői ágak acquia környezeten történő tesztelése.