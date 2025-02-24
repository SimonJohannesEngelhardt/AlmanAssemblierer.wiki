# Gradle

Zum korrekten Bauen des Projekts wird Gradle genutzt. Die Konfiguration steht in `build.gradle.kts`. Es werden mehrere
Plugins, Bibliotheken und Tasks in Gradle genutzt:

## application

Das Application Plugin erlaubt es mit Gradle nach dem Build auch direkt das Programm auszuführen. Benutzt wird es wie
folgt:
`./gradlew run --args"<file> --pretty-printer""`. Mit den Argumenten können der Applikation direkt Parameter übergeben
werden.

## generateGrammarSource

Eine eigens definierte Task die mit ANTLR die nötigen Java Dateien generiert, um den Lexer und Parser zu nutzen. Vor dem
eigentlichen Build wird dieser
Task ausgeführt.

## shadowJar

`./gradlew shadowJar`
Eine Bibliothek die ein Fat-Jar erstellt, das alle Dependencies enthält. Diese Jar kann dann direkt ausgeführt werden
und liegt in `build/libs/`.

## Tests

Zum Testen werden die Bibliothek [JUnit](https://junit.org/junit5/) und [Mockito](https://site.mockito.org/) genutzt.

## Argparse

Bibliothek, die die Argumente, die dem Programm übergeben werden parst und validiert. 
