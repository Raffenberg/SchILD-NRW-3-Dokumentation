---
title: "Datenbankschemata und Benutzer verstehen"
---

# Datenbankschemata und Benutzer verstehen

Für die Einrichtung und den Betrieb sind die technische Datenbank, die dazugehörigen technischen Zugänge und die persönlichen Anmeldungen voneinander zu unterscheiden.

## Datenbank und Installation

### Was ist ein Datenbank-Schema?

Ein **Datenbankschema** bezeichnet im SVWS-Kontext eine Schuldatenbank innerhalb der MariaDB. Es kann leer sein, bereits Schuldaten enthalten oder aus einer vorhandenen SchILD-NRW-2-Datenbank migriert werden. Eine MariaDB-Instanz kann mehrere voneinander getrennte Schemata (z. B. für mehrere Schulen oder eine Testdatenbank) verwalten.

## Benutzer und Zugriffsrechte

[![Verhältnis zwischen den Zugangsdaten zur MariaDB, dem Schema und den SchILD-Nutzern.](/bilder/installation/kennwoerter-db-schema-schild.jpg)](/bilder/installation/kennwoerter-db-schema-schild.jpg)

*Technische Datenbankbenutzer und persönliche SchILD-Nutzer haben unterschiedliche Aufgaben.*

<a id="was-ist-der-unterschied-zwischen-einem-root-datenbank-und-schild-nrw-3-benutzer"></a>

| Zugang | Aufgabe |
| --- | --- |
| **MariaDB-root** | Verwaltet den gesamten Datenbankserver und kann Schemata und technische Benutzer anlegen oder löschen. Für serverweite Aktionen im SVWS-AdminClient benötigt die IT diesen Zugang. |
| **Schema-Admin / technischer Datenbank-Benutzer** | Häufig `svwsadmin` genannt. Darf die ihm zugewiesenen Schemata verwalten. SchILD-NRW 3 verwendet die technischen Verbindungsangaben aus der passenden `.con`-Datei. Ein als Schema-Admin eingerichteter Benutzer kann abhängig von seinen Rechten auch den AdminClient verwenden. |
| **Persönlicher SchILD-NRW-3-Benutzer** | Meldet sich zur täglichen Arbeit in SchILD-NRW 3 oder im SVWS-Client an. Die schulische Benutzerverwaltung legt individuelle Rechte und Benutzergruppen fest. Auch persönliche SchILD-Administrationsrechte sind nicht mit root- oder Schema-Admin-Rechten gleichzusetzen. |

Vergeben Sie nur die tatsächlich benötigten Rechte. Für mehrere Schulen sind getrennte technische Benutzer sinnvoll, sodass nicht jede Schule auf die Daten anderer Schulen zugreifen kann.

::: warning Wichtig
Die zuständige IT verwahrt technische Zugangsdaten geschützt und stimmt deren Verfügbarkeit für Administration, Sicherung und Wiederherstellung mit der Schulleitung ab. Ein persönliches SchILD-Kennwort ersetzt keine technischen Zugangsdaten. Ändern Sie produktive Datenbanken nicht eigenmächtig mit Datenbankwerkzeugen; wenden Sie sich bei Problemen an die Fachberatung.
:::

## Wieso wird in so viele unterschiedliche Ordner installiert?

Windows trennt geschützte Programmverzeichnisse, Serverdaten und gemeinsame Arbeitsdateien. Die [Programm- und Speicherortübersicht](/administration/installation/hinweise-fuer-it-dienstleister#speicherorte-unter-windows) erklärt die konkreten Pfade. Die Zuordnung der Rechte und Freigaben finden Sie unter [SVWS-Arbeitsverzeichnis](/administration/installation/arbeitsverzeichnis).

Weitere Informationen: [Benutzer, Berechtigungen und Einstellungen verwalten](/administration/benutzer-einstellungen) und [SVWS-AdminClient](https://doku.svws-nrw.de/adminclient/).
