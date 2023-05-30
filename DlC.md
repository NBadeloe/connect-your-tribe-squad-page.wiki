# Analyseren
Voor het analayseren van de vraag heb ik voornamelijk gekeken naar de whois.fdnd website. Op de website staat alle info en documentaie over het gebruik van de api. Hier uit heb ik kunnen halen dat de meeste data soorten alleen opgehaald kunnen worden.

![image](https://user-images.githubusercontent.com/48018083/232343640-659fcaab-fd83-489e-8426-554380a57007.png)

Het toevoegen van bijv. members kunnen alleen admins Maar het bewerken kan wel via de website. Dit kan alleen als de gebruiker al bestaat en een id omdat die bij de bijbehorende data hoort.

![image](https://user-images.githubusercontent.com/48018083/232345338-287c1ef6-3512-43e8-b94b-f30357b9509b.png)


Het is ook mogelijk om een member op basis van een slug op te halen vanuit de api.Een slug is een soort van id wat na de domein en tld komt,  wat door de url gebruikt word om dynamische content in te laden. In het geval van de api kan je bijv. member details ophalen door de slug uit de url te halen en dit te sturen in een GET request.

# Ontwerpen
Het ontwerp heb ik zonder voorwerk gedaan om dat ik wilde focussen op de technologie achter het ophalen van data uit een api. Ook wilde ik mezelf de kans geven om meeer freestyle te spelen met mijn design. Ik heb wel de kleuren gbruikt van de fdnd styleguide.

![image](https://user-images.githubusercontent.com/48018083/232345514-6a47ea43-6df9-4d14-bafd-e175d38645d8.png)
![image](https://user-images.githubusercontent.com/48018083/232346440-d7e3ea87-c1e9-47c8-8285-291bb5d8d100.png)
Mijn website met de verwerkte kleuren in de achtegrond.

## feedback 
Na feedback van shauri heb ik mijn kaartje een herdesign gegegeven. Ik heb dit voorbeeld er bij gehouden om meer te spelen met glasmorphism
![image](https://github.com/NBadeloe/connect-your-tribe-squad-page/assets/48018083/28cae440-f4a4-4287-8741-72d869ac940e)
[link naar artikel](https://hype4.academy/articles/design/glassmorphism-in-2021)



# Bouwen

## opzet nieuw project
Ik start mijn webapplicatie door in de terminal deze lines te runnen:

`nmp init`
`npm i ejs`
`npm i express`
`npm i nodemon`
`npm i node-fetch`
als alles geinstalleerd is dan voeg ik een .gitignore bestand toe met inhoud:

* node modules

## Uitleg code
zie de comments in de volgende files:
* [index.js](https://github.com/NBadeloe/connect-your-tribe-squad-page/blob/main/index.js)
* [index.ejs](https://github.com/NBadeloe/connect-your-tribe-squad-page/blob/main/views/index.ejs)

## feedback
Ik heb doormiddel van nth of type er voor gezorgd dat de kaartjes verschillende kleuren krijgen.

![image](https://github.com/NBadeloe/connect-your-tribe-squad-page/assets/48018083/8a43e942-9d5d-4676-a520-b91665460cff)

dus in dit geval de van de setjes van 4 pakt het de aantal na de +( dus het 2e item van de set van 4 wordt in code (4n + 2))
# Intergeren
helaas heb ik nogsteeds problemen met het hosten van de website
# Testen
## Feedback

Ik heb feedback gevraag aan shauri en hij heeft de volgend [issues](https://github.com/NBadeloe/connect-your-tribe-squad-page/issues) ingeschoten:
![image](https://github.com/NBadeloe/connect-your-tribe-squad-page/assets/48018083/2d23bdeb-4827-4bc4-a546-ca808a80a01b)

Ik heb dit daarna verwerkt in mijn project:
Oude design:

![](https://github.com/NBadeloe/connect-your-tribe-squad-page/blob/main/docs/old.gif)

Nieuwe design:

![](https://github.com/NBadeloe/connect-your-tribe-squad-page/blob/main/docs/Recording%202023-05-30%20at%2013.41.29.gif)

Ik heb de volgende punten verwerkt:
-meer info
-typografie
-border radius
-glassmorphism