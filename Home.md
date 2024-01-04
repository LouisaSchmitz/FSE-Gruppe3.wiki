In diesem Wiki sind alle relevanten Tipps, Best Practices und hilfreiche Links aufgelistet, die im Verlauf des Projekts entstanden sind.

# Eclipse

Beim Laden der Maven-Projekte in die IDE Eclipse sind folgende zwei Anpassungen erforderlich:

1. Properties → Java Build Path → Add Library → JRE System Library
2. Properties → Java Compiler → Enable project specific settings → **KEIN** HÄKCHEN  

Am Ende müssen die Anpassungen noch über die Schaltfläche **„Apply und Close“** bestätigt werden.

# Spring Boot

Um das Spring Boot-Projekt zu kompilieren und auszuführen, sollte mit Hilfe der Kommandozeile in den jeweiligen Projekt-Ordner navigiert werden. In dem Ordner selbst kann über folgenden Befehl die Anwendung gestartet werden:  
**```C:\apache-maven-3.9.5\bin\mvn spring-boot:run```**  

Auch die automatisierten Tests können über die Kommando-Zeile durchgeführt werden:  
**```C:\apache-maven-3.9.5\bin\mvn test```**

# REST-API

Die Interaktion der Anwendungen erfolgt über eine REST-Schnittstelle. Diese kann auch über Befehle der Kommandozeile genutzt werden. Folgender Aufruf zeigt eine Übersicht aller User-Storys mit den dazugehörigen Test-Cases an. Dafür muss der Microservice „testManagement“ gestartet werden:  
**```curl -X GET http://localhost:8080/testManager/showAllUserStorys```**

# RabbitMQ/Kafka

Der Austausch von Nachrichten zwischen den beiden Microservices erfolgt über zwei verschiedene Messaging-Dienste: RabbitMQ und Kafka. Beide können als lokale Docker-Instanzen auf dem Rechner installiert werden, um den Austausch von Statusänderungen zwischen den beiden Anwendungen zu ermöglichen.

