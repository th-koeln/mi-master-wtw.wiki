# Softwaretests
> A process of analyzing a software item to detect the differences between existing and required conditions (i.e., defects) and to evaluate the features of the software item.

Jeder, der schon einmal ein Stück Software geschrieben hat, hat dieses auch gestestet. Zum Beispiel das Ausgeben von Daten mittels einer print-Funktion, um den Aufruf einer Funktion oder die richtige Übergabe/Weitergabe von Daten, zu testen. Diese Art von Tests werden "manuelle Tests" genannt. Bei größeren Software-Projekten kommt diese Methode aber meist recht schnell an ihre Grenzen, da Abhängigkeiten und/oder andere Interaktionen zwischen Teilen der Software das manuelle Testen sehr zeitaufwendig machen. 

Eine andere Methode sind die "automatisierten Tests". Diese Testen die Software mittels vordefinierten Tests an ausgewählten Stellen im Entwicklungsprozess. Im Gegensatz zu den manuellen Tests können automatisierte Tests auch vor der eigentlichen Entwicklung geschrieben werden. Dieses Vorgehen nennt man Test Driven Development (TDD).

## Test Driven Development
Bei diesem Vorgehen erstellt der Entwickler jeweils Tests zu Funktionen bevor diese implementiert werden. Zunächst schlagen die Tests fehl und durch eine korrekte Implementierung der zu testenden Funktion muss der Test positiv werden. Sobald die Tests für die Funktion positiv sind, kann der Code refaktorisiert werden und neue Tests für weitere Funktionen geschrieben werden.
`assertEquals(5,sample().num_ways(5))`

> TODO

## Behaviour Driven Development
Diese Methode erweitert das TDD insofern, dass nicht nur getestet wird, ob eine Funktion korrekt arbeitet, sondern auch welche Tests überhaupt für eine Funktion des Systems notwendig sind. Wie der Name schon sagt, steht bei dieser Methode das Verhalten des Systems in bestimmten Situation im Vordergrund und sollte getestet werden.

# Testing Levels

## Unit Testing

## Integration Testing

## System Testing

## Acceptance Testing

# Best Practices

# Regelwerk

# Microservices and integration tests

## CI pipeline

## Stubs and mocks