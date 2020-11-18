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
|F12|Liste over sensorer|Det skal være muligt at se en liste af sensorer associeret med en given bygning|

## Verb/noun analyse
|Mulige Klasser|Mulige metoder|
|---|---|
|Bygning|Tilføj|
|Sensor|Fjern|
|Aktuaktor|Sæt|
|System|Hent|
|   |Liste|

## CRC Kort
![CRC Card](https://i.imgur.com/AFUOIhD.png)


![](https://www.linkpicture.com/q/KlassediagramXML.png)