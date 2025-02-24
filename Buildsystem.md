# Gradle

Zum korrekten Bauen des Projekts wird Gradle genutzt. Die Konfiguration steht in `build.gradle.kts`. Es werden mehrere
Plugins und Bibliotheken in Gradle genutzt:

## application

Das Application Plugin erlaubt es mit Gradle nach dem Build auch direkt das Programm auszuführen. Benutzt wird es wie
folgt:
`./gradlew run --args"<file> --pretty-printer""`. Mit den Argumenten können der Applikation direkt Parameter übergeben
werden.

## generateGrammarSource

Generiert mit ANTLR die nötigen Java Dateien, um den Lexer und Parser zu nutzen. Vor dem eigentlichen Build wird dieser
Task ausgeführt.

## shadowJar

Erstellt einen Fat-Jar, die alle Dependencies enthält. Diese Jar kann dann direkt ausgeführt werden und liegt in
`build/libs/`.

## Tests

Zum Testen werden noch die Bibliothek JUnit und Mockito dazugeladen.

## Argparse

Parst die Argumente, die dem Programm übergeben werden und validiert diese. 
