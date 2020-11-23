Sprint 2

## Kravspecifikation(udvidet):
|Krav ID|Navn|Beskrivelse   |
|---|---|---|
|F01|Tilføjelse af bygning|Det skal være muligt at tilføje en bygning til systemet. En bygning er kendetegnet ved et unikt navn|
|F02|Fjernelse af bygning|Det skal være muligt at fjerne en bygning fra systemet, hvorved sensorer og aktuatorer associeret med bygningen også fjernes.|
|F03|Tilføjelse af sensor|Det skal være muligt at tilføje en sensor til systemet og associere denne med en bygning. En sensor er kendetegnet ved et unikt navn, en type (CO2/Temperatur) og dens nuværende værdi. Værdien er indtil videre bare en dummyværdi, da der i dette system ikke skal interfaces mod hardware.|
|F04|Fjernesle af sensor|Det skal være muligt at fjerne en given sensor fra systemet, hvorved den fjernes fra den bygning som den er associeret med.|
|F05|Tilføjelse af aktuaktor|Det skal være muligt at tilføje en aktuator til systemet og associere denne med en bygning. En aktuator er kendetegnet ved et unikt navn, en type (kun ventilation indtil videre), og dens nuværende setpunkt.|
|F06|Ændring af aktuatorværdi|Det skal være muligt at ændre setpunkts-værdien for en aktuator.|
|F07|Hent aktuaktorværdi|Det skal være muligt at udlæse setpunktsværdien for en given aktuator.|
|F08|Liste over bygninger|Det skal være muligt at hente en liste over bygninger der er tilføjet til systemet|
|F09|Liste over aktuaktor|Det skal være muligt at hente en liste over aktuatorer associeret med en given bygning.|
|F10|Fjernelse af aktuaktor|Det skal være muligt at fjerne en sensor hvis der ikke længere er brug for den.|
|F11|Hentning af sensor værdi|Hentning af sensor værdi for at kunne læse sensore|
|F12|Liste over sensorer|Det skal være muligt at se en liste af sensorer associeret med en given bygning eller given rum|

## Verb/noun analyse
|Mulige Klasser|Mulige metoder|
|---|---|
|Bygning|Tilføj|
|Sensor|Fjern|
|Aktuaktor|Sæt|
|System|Hent|
|   |Liste|

## CRC Kort
[Rediger](https://echeung.me/crcmaker/?share=W3sibmFtZSI6IlN5c3RlbSIsInN1cGVyY2xhc3NlcyI6IiIsInN1YmNsYXNzZXMiOiIiLCJ0eXBlIjoxLCJyZXNwb25zaWJpbGl0aWVzIjpbImJ1aWxkaW5nbGlzdCIsImFkZEJ1aWxkaW5nIiwicmVtb3ZlQnVpbGRpbmciLCJzaG93QnVpbGRpbmdzIl0sImNvbGxhYm9yYXRvcnMiOlsiQnVpbGRpbmciXX0seyJuYW1lIjoiQnVpbGRpbmciLCJzdXBlcmNsYXNzZXMiOiIiLCJzdWJjbGFzc2VzIjoiIiwidHlwZSI6MSwicmVzcG9uc2liaWxpdGllcyI6WyJTZW5zb3JsaXN0IiwiQWN0dWF0b3JsaXN0IiwiYWRkQWN0dWF0b3IiLCJyZW1vdmVBY3R1YXRvciIsImFkZFNlbnNvciIsInJlbW92ZVNlbnNvciIsInNob3dBY3R1YXRvcnMiLCJzaG93U2Vuc29ycyIsIiJdLCJjb2xsYWJvcmF0b3JzIjpbIlNlbnNvciIsIkFjdHVhdG9yIiwiU3lzdGVtIl19LHsibmFtZSI6IlNlbnNvciIsInN1cGVyY2xhc3NlcyI6IiIsInN1YmNsYXNzZXMiOiIiLCJ0eXBlIjoxLCJyZXNwb25zaWJpbGl0aWVzIjpbIlNlbnNvcnZhbHVlIiwiUm9vbSIsImdldFNlbnNvcnZhbHVlIl0sImNvbGxhYm9yYXRvcnMiOlsiQnVpbGRpbmciXX0seyJuYW1lIjoiQWN0dWF0b3IiLCJzdXBlcmNsYXNzZXMiOiIiLCJzdWJjbGFzc2VzIjoiIiwidHlwZSI6MSwicmVzcG9uc2liaWxpdGllcyI6WyJyb29tIiwiYWN0dWF0b3JWYWx1ZSIsInNldEFjdHVhdG9yVmFsdWUiLCJnZXRBY3R1YXRvclZhbHVlIl0sImNvbGxhYm9yYXRvcnMiOlsiQnVpbGRpbmciXX0seyJuYW1lIjoiQ28yU2Vuc29yIiwic3VwZXJjbGFzc2VzIjoiU2Vuc29yIiwic3ViY2xhc3NlcyI6IiIsInR5cGUiOjEsInJlc3BvbnNpYmlsaXRpZXMiOlsiY28yVmFsdWUiLCJnZXRWYWx1ZSIsInRvU3RyaW5nIl0sImNvbGxhYm9yYXRvcnMiOlsiU2Vuc29yIl19LHsibmFtZSI6IlRlbXBlcmF0dXJlU2Vuc29yIiwic3VwZXJjbGFzc2VzIjoiU2Vuc29yIiwic3ViY2xhc3NlcyI6IiIsInR5cGUiOjEsInJlc3BvbnNpYmlsaXRpZXMiOlsidGVtcGVyYXR1cmVWYWx1ZSIsImdldFZhbHVlIiwidG9TdHJpbmciXSwiY29sbGFib3JhdG9ycyI6WyJTZW5zb3IiXX1d)
![CRC Card](https://i.imgur.com/AFUOIhD.png)

## Klassediagram
![](https://www.linkpicture.com/q/KlassediagramXML.png)