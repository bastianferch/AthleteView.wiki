# MR1

## Ablauf

Vorstellrunde
Projektvorstellung
 - Idee
 - Features
 - Wireframes (Mockups)
Project Contract und Fragen
Nachbesprechung

## Fragen

CSP: 
 - Wie soll der Laufen?
 - Wann sind wir uns über die Laufzeit sicherer?

Garmin API:
 - Wie wird gemockt?
   - Wird das eine eigene Spring-boot App?

Wie sind wir auf die Idee gekommen?

Gibt es weitere Pläne für die Applikation?

Project contract?
 - Architektur 
 - DB Schema
  - Wo ist die Verbindung zu mongoDB? -> (TrainingData)
 - WBS
 - (Non-)Functional Requirements
 - Security Document
   - OWASP Top Ten for REST?
   - Authentifizerung? -> JWT
   - Zugriff auf Garmin API?
     - API-Key + OAUTH in Realität
     - Wenn gemockt wird, nicht in vollem Ausmaß
   - Sessions?
   - Verwendet die DB Hibernate?
 - Testplan
   - Wie wird die Gesamtapplikation getestet? 
     - Manuelle Systemtests?
     - Werden die Testfälle spezifiziert?

## Other

Fragen vom Tutor
 - Wer kann Activities bearbeiten?
 - Geplante Test coverage?


## Nachbesprechung

Prinzipiell: Projekt gut und auf einem guten Weg

Wunsch der Projektleitung: Mobile Unterstützung für User
 - Übersicht für Aktivitäten und Kalender
 - CSP muss nicht teil davon sein
 - Graphen müssen nicht der Schwerpunkt davon sein
 - Sinvolle Use-Cases: z.B Kommentare an den Trainer schicken

MR2 Termin: Dienstag 19.11 10:00

# MR2 

## Schedule

 - Presentation
   - overview (time spent and features)
   - problems 
   - architecture 
 - Demo
   - activities
   - calendar
   - time constraints
   - profile
   - activity creation
   - zone groups
 - CSP
   - testing approach
   - benchmarks
 - Security 
   - updates from MR1
   - IDs can be left as is
   - TODOs
     - Exceptions
     - Resources
   - production issues can be ignored
     - document issues that can be ignored (secure env variables)


## Questions

 - activities list
   - unintuitive -> templates should be excluded
   - pagination if too long 
 - time tracking
   - 96 - 120 hours -> try to decrease decrepancy
 - calendar
   - red wrong color for past activities
   - time constraint cannot be directly created by clicking into the calendar
   - first day of week - monday and sunday
 - create activity
   - press lap button?
   - something missing in dropdown? (@Basti)
 - intensity color on template
 - source code
   - worker/queue infrastructure
   - notification service
   - docker compose
   - worker source code
 - testing
   - manual system tests -> one page per test
 - features
   - .ical support time?
 - mobile UI
 - many TODOs and tasks still open
   - .ical would be a nice feature
   - dropping features is okay if no other way
 - MR3 date: 30.01.24 - 10:15
 - MR3
   - workflow for MR3 -> present project from view of athlete and trainer not feature specific
   - project retrospective

