# Limitationen

Dieser Compiler stellt kann nur einen kleinen Teil eines üblichen Assemblers abdecken. Einige Dinge wurde nicht
umgesetzt und sind somit nicht möglich:

- Strukturierte Daten
- Dynamische Speicherverwaltung
- Gleitkommazahlen
- Global definierte Strings
- Operationen mit Strings
- Listen bzw Arrays
- Kompilieren von mehreren Dateien
- Importieren von Bibliotheken
- Mehr Standardbibliotheksfunktionen als nur `printf` (`drucke`)

Mir war es wichtig einen möglichst gut funktionierenden Compiler zu haben und habe deswegen den Fokus auf die
Kernfeatures gelegt. Es ist aber möglich, dass in der Zukunft noch weitere Features hinzugefügt werden.

# Fehlermeldungen

Es gibt an sehr vielen Stellen Fehlermeldungen. Diese sind spezifisch und geben eine genaue Beschreibung des Fehlers und
auch die Zeilen- und Spaltennummer.
Allerdings brechen diese Fehlermeldungen den Kompiliervorgang nicht ab. So ist es dem Nutzer möglich, mehrere Fehler auf
einmal zu beheben. Das führt aber auch dazu, dass bei fehlerhafter Eingabe trotzdem Code generiert wird. Dieser Code
kann dann zu unerwartetem Verhalten führen.
