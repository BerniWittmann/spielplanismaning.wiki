Zusammenfassung Spielplanismaning
============================

Diese Karte soll eine Übersicht über den Entwicklungs-Vorgang über dieses Projekt geben. Es ist also zu empfehlen, sich diese Karte durchzulesen.

##1. Über das Projekt Spielplan-Ismaning
Dieses Projekt soll als Turnier- und Spielplanverwaltung für die Beachturniere in Ismaning dienen. Es soll vor allem zur Vereinfachung der Spielplanverwaltung dienen, aber auch den Turnierteilnehmern eine mobile Plattform zu bieten, um immer die neueste Version des Spielplans zu erhalten.
Als evolutionärer Prototyp wird die Spielplanverwaltung vom Kinderbeachturnier 2016 verwendent, d.h. dass dieser Prototyp weiterentwickelt wird. 

##2. Entwicklungs-Vorgang
Geplant ist dieses Projekt mit agilen Methoden, angelehnt an [Scrum](https://de.wikipedia.org/wiki/Scrum) umzusetzen. Die wichtigsten Prinzipien von Scrum finden sich im [Agile Manifesto](http://agilemanifesto.org/). Allerdings werden wir im Moment keine festen Sprints verwenden, da die vielen nötigen Regelmeetings nicht machbar sind. Aber dennoch kann dieses [Trello-Board](https://trello.com/b/59uaX1fc/spielplan) als Scrum-Board verstanden werden. 


###2.1. Prinzipien der Umsetzung
Diese Prinzipien sind abgeleitet aus dem [Agile Manifesto](http://agilemanifesto.org/principles.html).
- **Kunden - Zusammenarbeit** ist wichtigster Faktor
     Es sollten also alle verstehen, dass jeder eine gestalterische Aufgabe hat und jede Idee einbringen kann. Jedes noch so kleine Problem sollte kommuniziert werden, womit wir auch schon beim nächsten Punkt sind.
- **Transparenz & Kommunikation**
- **Auf Änderungen reagieren** anstatt mit Gewalt einem Plan zu folgen
- **schnelle und direkte Bereitstellung von Software** 
      (--> siehe 2.3. Continuous Deployment)
- **Funktionierende Software** ist wichtiger als Dokumentation


###2.2. Definition Of Done
Die [Definition of Done](https://de.wikipedia.org/wiki/Scrum#Definition_of_Done) ist eine Vereinbarung darüber was einen Task als abgeschlossen kennzeichnet.
- Alle Anforderungen des Features sind abgedeckt und funktionieren.
- Es bestehen Unit-Tests und E2E Tests (--> Siehe 2.4 Test-Strategie) die erfolgreich laufen.
- Der Akzeptanztest verläuft positiv.

Wenn die Definition Of Done erfüllt ist kann der Feature-Branch in den develop gemergt werden (--> Siehe 2.6. Development - Workflow).


###2.3. Continuous Delivery
[Continuous Integration, Delivery](http://stackoverflow.com/questions/28608015/continuous-integration-vs-continuous-delivery-vs-continuous-deployment) sind tief verankert in agilen Verfahren wie Scrum. 
- [Continuous Integration](https://de.wikipedia.org/wiki/Kontinuierliche_Integration) beschreibt den kontinuierlichen Ablauf der Integration von Änderungen in eine gemeinsame Code-Basis. Dafür wird ein Versionsverwaltungstool genutzt, hier Github (--> Siehe 3. Tools)
- [Continuous Delivery](https://de.wikipedia.org/wiki/Continuous_Delivery) ist die logische Evolution von Continuous Integration. Der Leitgedanke ist, möglichst immer in der Lage zu sein ein leitfähiges Produkt in die Produktion auszuliefern. 
- [Continuous Deployment](http://www.scrum.de/unterschiede-zwischen-continuous-integration-continuous-delivery-und-continuous-deployment/)
ist ähnlich zu Continuous Delivery, der einzige Unterschied ist, dass hier Änderungen automatisch ausgeliefert werden. Dies wollen wir aber nicht, da wir manuelle Akzeptanztests haben und erst bei deren erfolgreichen Bestehen soll ein Feature auf die Produktionsumgebung ausgeliefert werden.

Als Tool für den Continuous Delivery Ansatz wird Travis verwendet (--> Siehe 4. Tools) 


###2.4. Test-Strategie
Die Test-Strategie befasst sich mit der Ausführung und Verteilung von Tests. Wir unterscheiden zwischen automatischen und manuellen Tests.

Automatische Tests:
Die Automatischen Tests beruhen auf der [Test-Pyramide](http://martinfowler.com/bliki/TestPyramid.html) von Mike Cohn.
![Test-Pyramide](http://martinfowler.com/bliki/images/testPyramid/test-pyramid.png)
Auf der untersten Stufe sind die billigen und schnellen Unit-Tests, die einzelne Komponenten, Direktiven etc. abdecken. Sie sollten daher sehr zahlreich vorhanden sein.
Die mittlere Stufe besteht aus Service-Tests, die die API - Schnittstellen testet.
Auf der obersten Stufe sind End-2-End Tests, die das User-Interface (UI) testen (z.B. die Navigation). Da diese allerdings sehr aufwändig (teuer) und langsam sind, sollten sie möglichst wenig eingesetzt werden.

Manuelle Tests:
Die einzigen manuellen Tests sind die Akzeptanztests. Diese sollen abgleichen ob die im Task beschriebenen Bestandteile und Funktionen auch mit dem Arbeitsergebnis übereinstimmen. Möglichst sollten die Akzeptanztests von jemand anderem als dem Entwickler durchgeführt werden, und am Besten von demjenigen der das Feature beschrieben hat, weil diese Person den Zweck und die benötigte Funktionsweise am Besten überblickt.


###2.5. Übersicht über die Listen dieses Boards
1. **Eingang**
Diese Liste ist die erste Liste auf der ein Task/Feature erstellt wird, auf dieser Liste sollten sich nur unpriorisierte, ungeschätzte Tasks befinden. Wenn ein Task priorisiert und ausreichend beschrieben ist, kann er in die nächste Liste gezogen werden.
2. **Zu klären**
Diese Liste ist als Zwischen-Liste zu verstehen, die dazu dient unklare Tasks, bzw. Task die noch großen Klärungsbedarf haben, zu sammeln. Wenn die Fragen geklärt (und auch auf der Karte festgehalten sind) kann die Karte verschoben werden.
3. **Backlog**
Diese Liste ist das Sammelbecken, bzw. Backlog (vgl. [Scrum - Product Backlog](https://de.wikipedia.org/wiki/Scrum#Product_Backlog)) für Tasks und noch umzusetzende Features. Nach und nach werden die Features aus dem Product-Backlog dann in die nächste Liste weiter gezogen.
4. **Aktuell To Do**
Diese Liste beinhaltet Tasks bzw. Features die in nächster Zeit umgesetzt werden sollen. Sie ist mit dem [Sprint-Backlog](https://de.wikipedia.org/wiki/Scrum#Sprint_Backlog) zu vergleichen. 
5. **Im Gange**
Diese Liste zeigt an welche Tasks sich im Moment in der Umsetzung befinden.
Diesen Karten sollten immer einen aktuellen Anhang zu Github haben.
6. **Test**
Wenn sich ein Task in dieser Liste befindet, bedeutet das, dass die Entwicklung dieses Tasks abgeschlossen ist (Pull-Request auf develop gemergt --> Siehe 2.6. Development - Workflow), allerdings müssen noch die Akzeptanztests bestanden werden. Akzeptanztest bedeutet, dass noch einmal die Taskbeschreibung und das Entwicklungsergebnis verglichen wird und eventuelle Unklarheiten geklärt werden. Sollte das Ergebnis nicht vollständig umgesetzt sein, muss je nach Schwere, nachgearbeitet werden, oder die fehlende Arbeit als neuer Task nachgeholt werden. Wenn alles in Ordnung ist und die Definition of Done erfüllt ist, kann der Task auf *Fertig* geschoben werden und der Pull-Request auf den master gemergt werden (--> Siehe 2.6. Development - Workflow)
7. **Fertig**
In dieser Liste befinden sich abgeschlossene Tasks. Das bedeutet, dass die Definition of Done (--> Siehe 2.2. Definition of Done) erfüllt sein muss und der Pull-Request auf den master gemergt ist (--> Siehe 2.6. Development - Workflow). Tasks die sich einmal auf dieser Liste befinden sollten nicht wieder zurückgeschoben werden, sondern eher ein neuer Nacharbeiten-Task erstellt werden.


###2.6. Development - Workflow
In diesem Projekt gibt es zwei Umgebungen: 
- **[Testumgebung](https://spielplanismaning-testing.herokuapp.com)** [![Build Status](https://travis-ci.org/BerniWittmann/spielplanismaning.svg?branch=develop)](https://travis-ci.org/BerniWittmann/spielplanismaning)
Auf der Testumgebung sollen die Akzeptanztest und auch erneut die automatischen Tests ausgeführt werden. Sie dient auch dazu über den aktuellen Entwicklungsstand zu informieren. Diese Anwendung ist komplett von der Produktionsumgebung abgekapselt, d.h. Änderungen auf der Testumgebung haben keinen Einfluss auf die Daten in der Produktionsumgebung. Auch z.B. Emails werden nicht an die eigentlichen Emails geschickt sondern an ein Sammelpostfach (TODO)
- **[Produktionsumgebung](https://spielplanismaning.herokuapp.com)** [![Build Status](https://travis-ci.org/BerniWittmann/spielplanismaning.svg?branch=master)](https://travis-ci.org/BerniWittmann/spielplanismaning)
Die Produktionsumgebung ist die spätere Anwendung, die auch die Endnutzer bedienen sollen. Sie ist daher nicht geeignet um Funktion auszuprobieren. 

Die beiden Umgebungen besitzen jeweils einen eigenen Branch (Code-Version)

```
| Umgebung                   | Branch   | 
| -------------------------- | -------- | 
| Testumgebung               | develop  | 
| Produktionsumgebung        | master   |   
```

Ein Push auf einen dieser Branches führt dazu, dass automatisch die Tests ausgeführt werden, der Buildprozess gestartet wird und die neue Version der App auf der entsprechenden Umgebung ausgerollt wird.

##3. Tools

**[Trello](https://trello.com/b/59uaX1fc/spielplan)**
Trello ist das Board für die Task-Verwaltung. Trello ist unter anderem mit  Github und Slack verknüpft. Man kann GitHub Branches, Commits, etc. an Aufgaben in Trello anfügen und andersherum. Ausßerdem kann man vom Slack-Channel aus Tasks erstellen bzw. bekommt Benachrichtigungen bei Aktivitäten auf dem Trello-Board.

**[Slack](https://handball-ismaning.slack.com/)**
Slack ist ein Chat, da der typische Email-Verkehr bei so einem Projekt zu einer Email-Flut führen würde, daher schlage ich den Chat als bevorzugte Kommunikationsplattform vor.
Es gibt zwei Channels
spielplan: Allgemeiner Chatroom über das Projekt
spielplan-dev: Ebenfalls über das Projekt, allerdings mehr auf die Entwicklung ausgelegt, mit mehr und detaillierteren Benachrichtigungen

**[Github](https://github.com/BerniWittmann/spielplanismaning)**
Github ist das Code-Repository, man kann dort also immer den aktuellen Code sehen. Es ist das Versionsverwaltungstool.

**[Travis](https://travis-ci.org/BerniWittmann/spielplanismaning)**
Travis ist das CI/CD Tool, das automatisch die Tests ausführt und bei Erfolg die neue Version der App ausrollt. Hier kann man auch immer einsehen ob die Tests erfolgreich sind. Rot bedeutet Fehlgeschlagen, Grün bedeutet alles gut.


##4. Links

**[Testumgebung](https://spielplanismaning-testing.herokuapp.com)**

**[Produktionsumgebung](https://spielplanismaning.herokuapp.com)**

**[API Doku](https://berniwittmann.github.io/spielplanismaning/)**
Dokumentation der API Schnittstellen

TODO Sammel-Email für Testumgebung


----------

Bei Fragen einfach melden:

Bernhard Wittmann
[berniw@mnet-online.de](mailto:berniw@mnet-online.de)
[wittmann_b@web.de](mailto:wittmann_b@web.de)
[@berniwittmann](https://handball-ismaning.slack.com/team/berniwittmann)


