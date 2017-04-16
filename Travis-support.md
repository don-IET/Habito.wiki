# Travis Support

## Travis CI

Folytonos integrációs keretrendszer. Egy felhőben elérhető szolgáltatás a nyílt forráskódú szoftverek fejlesztőközössége számára, mely kiválóan integrálódik a GitHub szolgáltatással.

## Konfiguráció

Egy egyszerű konfigurációs fájlra (.travis.yml) épül, ami a kóddal együtt a Git tároló gyökérkönyvtárában helyezkedik el és a folytonos integrációs folyamatot írja le.

Többszöri próbálkozás után sikerült elkészítenünk a .travis.yml konfigurációs fájlt. Kezdetben az interneten talált általános yml fájllal próbálkoztunk, amely nem vezetett sikerre, a build folyamatosan elhasalt. Folyamatosan bővítettük, mindig csak egy kicsit módosítottunk, hogy lássuk az adott sor mit eredményez, végül eljutottunk a végső megoldáshoz, ami után a build sikeres lett.

A következő linken található tutorial lépéseit követtük a végső megoldás elkészítéséhez:
https://medium.com/@harmittaa/travis-ci-android-example-357f6e632fc4
