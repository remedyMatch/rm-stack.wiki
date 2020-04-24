# Welcome to the RemedyMatch - Wiki!

Hier sollte das gesamtes RemedyMatch Stack beschrieben werden...

## Fachlicher Überblick

## Technischer Überblick

* **System - Überblick**

[[images/architektur/architektur_2020_04_19.png]]

* ** DB Tabellen **

[[images/architektur/db_2020_04_19.png]]

## Roadmap

### v2

1. Umbau der Angebot/Bedarf Anfragestellung auf "schatten" Angebote / Bedarfe
	* jede Angebot Anfrage ist eigentlich ein Bedarf. Es sollte möglich sein ein Bedarf als "Schattenbedarf" anzulegen (also ohne Inserat, falls gewünscht)
	* jede Bedarf Anfrage ist eigentlich eine Angebot. Es sollte möglich sein eine Angebot als "Schattenangebot" anzulegen (also ohne Inserat, falls gewünscht)

2. Erweiterung des Angebot REST APIs um Filter Queries
	* Wie viele Angebote gibt es pro Kategorie
	* Wie viele Angebote gibt es in Kategorie pro Artikel 
	* Wie viele Angebote gibt es in Artikel pro Variante
	* Suche API um Query-Parameters Kategorie, Artikel, Variante erweitern

3. Erweiterung des Bedarf REST APIs um Filter Queries
	* Wie viele Bedarfe gibt es pro Kategorie
	* Wie viele Bedarfe gibt es in Kategorie pro Artikel 
	* Wie viele Bedarfe gibt es in Artikel pro Variante
	* Suche API um Query-Parameters Kategorie, Artikel, Variante erweitern
	
4. Admin Bereich - Administration der Artikel
	* Keycloak - Rollen-Konzept für RemedyMatch Fachliche Admins
	* Erweiterung der Artikel APIs um Add/Update/Delete (bzw. Inaktiv setzen)
	* Erweiterung der Artikel APIs um Anzahl Angebote/Bedarfe/Anfragen (zwecks Deaktivierung)

5. Admin Bereich für RemedyMatch Freigeber Aufgaben
	* Admin-Freigabe Aufgaben für zukunftige Prozesse

## Weitere Konzepte

Noch nicht richtig beschrieben, man sollte es noch nach Fachlichkeiten in separate MD Dateien trennen...

### SpringBoot Projekte

* **Backend**

Vor allem Beschreibung der APIs

[[backend.md]]

### User Registrierung

#### Idee für Registrierung

[[images/registrierung/registrierung.png]]

#### Übernahme der Daten aus Keycloak

[[images/registrierung/user_uebernahme.png]]
