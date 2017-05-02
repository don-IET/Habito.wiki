# JaCoCo

## Ismertető
A JaCoCo egy ingyenes kódlefedettség szemléltető könyvtár Java alatt, mely segítségével grafikus kimutatásokat készíthetünk az általunk készített tesztek által elért kódlefedettségről.

## Az integrációhoz felhasznált irodalmak

Hivatalos dokumentáció az alapvető lépések megértéséhez:
### http://www.jacoco.org/jacoco/trunk/doc/

Gradle-el való integrációhoz forrás:
### https://docs.gradle.org/current/userguide/jacoco_plugin.html

További hasznos segítségek:
### http://stackoverflow.com/questions/18879250/jacoco-unit-and-integration-tests-coverage-individual-and-overall

## A JaCoCo kimutatása
A JaCoCo által készített kimutatások .html formátumban jönnek létre a projekt könyvtárában. A kimutatás-generálás elindításához használjuk a "gradlew jacocoTestReport" parancsot.

Az elkészült kimutatások a projekt mappáján belül a "app\build\reports\jacoco\jacocoTestReleaseUnitTestReport\html" útvonalon érhetőek el. A kimutatások nézetén kiválasztva a megfelelő alkönyvtárat annak külön megtekinthetjük a kódlefedettségét. Az alábbi ábra például a Utils könyvát lefedettségét szemlélteti.

### ![](http://pasteboard.co/1rx7u7YU9.jpg)






