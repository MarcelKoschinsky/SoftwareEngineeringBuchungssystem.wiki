Name:			erstelle Account

Precondition:		Personendaten vorhanden, System funktionstüchtig

Success End Condition: Account wurde erfolgreich angelegt

Failed End Condition: 	Account Erstellung fehlgeschlagen

Trigger: 		es wurde auf „Account erstellen“ auf der App geklickt

Normal flow:		
1.	Benutzer drückt auf „Account erstellen“
2.	App holt sich Benutzerinformationen
3.	App speichert Benutzerinformationen in einer Datenbank
4.	Bestätigungsemail wird an Benutzer versandt

Alternate flows:
1a. Account erstellen fehlgeschlagen
1a1. Frage nach korrigierten Informationen
4a. Benutzer möchte die Bestätigung per SMS erhalten
4a1. Bestätigung per SMS schicken

Extentions:
-

Related Information: 
-	Qualitäts Anforderungen: Das Erstellen eines Accounts sollte mühelos funktionieren.
-	Außerdem sollten Fehler wie unmögliche Geburtstage oder Zahlen im Namen abgefangen werden 
