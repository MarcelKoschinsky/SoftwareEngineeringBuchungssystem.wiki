|||
|---|---|
|Name | Buche Raum |
|Vorbedingung |Der Nutzer ist eingeloggt|
|Erfolgsendbedingung|Ein Raum bestimmter wurde für einen bestimmten Zeitraum gebucht|
|Fehlgeschlagene Endbedingung|Eine Fehlermedlung wurde generiert|
|Actors|User/Benutzer|
|Trigger|Nutzer startet den Raumbuchungsvorgang|
|Basic Flow|1 Benutzer fragt einen leeren Raum für bestimmten Zeitraum an|
||2 Raum wird gebucht |
||3 Raumbuchung bestätigt |
|Alternative Flow|1a Es ist kein leerer Raum verfügbar|
||2a Der Buchvorgang schlägt fehl|
|Quality Requirements|Das System darf keine Doppelbelegung produzieren|
