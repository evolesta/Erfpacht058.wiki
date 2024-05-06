## Inleiding
In deze Wiki gaan we dieper in op het genereren van rapportages uit de applicatie. 
Uit de applicatie is alle vastgelegde data te exporteren naar een PDF-, Excel- of CSV bestand.
De data is te exporteren uit de modellen van de applicatie.

## Sjablonen
Om een rapportage te kunnen maken, dient er eerst een sjabloon aangemaakt te worden. Het sjabloon bevat alle benodigde informatie om een rapport te genereren, zoals het betreffende model, de benodigde kolommen en eventuele filters. 
**Let op: Sjablonen kunnen enkel aangemaakt en gewijzigd worden door een gebruiker met de rol _beheerder_.**

Volg onderstaande stappen voor het aanmaken van een rapportage:
1. Ga naar **rapportages** in het linker menu.
2. Klik op de knop **sjablonen** rechts boven de tabel met exports (let op: alleen zichtbaar voor beheerders).
3. Klik op **toevoegen** om een nieuw sjabloon aan te maken.

Vul onderstaande velden in om verder te gaan:
1. Vul een gewenste naam in bij **naam**.
2. Wijzig eventueel uw naam bij **maker** of laat het veld voor ingevuld. 
3. Kies een gewenst datamodel uit het menu bij **model**.
4. Maak voor iedere gewenste kolom een nieuw item aan onder **rapport data**. Bij **sleutel** kiest u de gewenste kolom uit het datamodel. Bij **weegavenaam** kunt u een naam opgeven die onder de betreffende kolom in de rapportage weergegeven wordt. 
5. (Optioneel) Stel een gewenste filter in onder **filters**. Hier kunt eventueel bepaalde data selecteren naar wens. Onder **sleutel** kiest u de gewenste kolom waarop gefilterd moet worden. Bij **operator** kiest u een gewenste vergelijking, zoals 'gelijk aan' of 'kleine dan'. Bij **waarde** vult u een gewenste waarde in die in de vergelijking gecheckt moet worden. 
6. Klik op **opslaan** om het nieuwe sjabloon aan te maken. 

Wanneer het sjabloon is aangemaakt, kan deze gekozen worden bij het maken van een nieuwe rapportage. 