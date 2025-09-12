# Input
Veel programma’s die worden geschreven hebben een invoer nodig van de gebruiker. In Python zijn er zo verschillende manieren om deze te vragen aan de gebruiker. Wij gaan in deze cursus gebruik maken van de ‘input’ functie.

Je kan de functie aanroepen op volgende manier:

`getal1 = input('voer het eerste getal in : ') `

Het programma zal dan een bericht geven aan de gebruiker met de boodschap die tussen de aanhalingstekens staat. De gebruiker geeft zijn getal in en drukt op enter. Het getal is dan opgeslagen onder de naam getal1.

Op deze manier kunnen we helaas nog geen gebruik maken van het getal. Door gebruik te maken van de input functie denkt python dat we elke maal tekst ingeven. Om dit te veranderen zullen we gebruik maken van wat wij vanaf nu typecasting zullen noemen. Dit wil zeggen dat we een type variabele zullen omzetten naar een ander. Een tekst omzetten naar een geheel getal doen we als volgt:

`getal1 = int(input('voer het eerste getal in : '))    `

We zeggen het programma dat we zeker zijn dat we in plaats van tekst een getal hebben ingegeven. Op deze manier zal er een type Integer opgeslagen worden onder de naam getal1. De verschillende mogelijkheden om types om te zetten zijn

`geheel = int(input('voer een geheel getal in  :  '))`

`reeel = float(input('voer een reëel getal in : '))`

`tekst = str(input('voer een tekst in : '))  `

Het is belangrijk om op te merken dat er geen typecasting bestaat voor Booleans. Door de speciale vorm van booleaanse waarden is het moeilijker om deze om te zetten.

# output
Net zoals bij de input zijn er verschillende mogelijkheden om in Python de gebruiker feedback te geven vanuit het programma. Wij gaan in deze cursus voornamelijk gebruik maken van de ‘print’ functie. Deze functie zal iets op het scherm afdrukken/weergeven. Het gebruik van deze functie gaat als volgt:

`print('hello world')  `

Deze lijn code zal de tekst hello world weergeven op het scherm. Het is belangrijk om te onthouden dat als je tekst wil afdrukken op het scherm deze steeds tussen aanhalingstekens moet staan. Als de aanhalingstekens niet aanwezig zijn zal het programma op zoek gaan naar variabelen met de tekst als naam. Om variabelen af te drukken gebruik je de functie op volgende manier

`getal = 5`

`print(getal)  `

Deze code zal 5 op het scherm afdrukken.

##  Oefening: invoer en uitvoer

Schrijf een programma dat een getal aan de gebruiker vraagt en hierna datzelfde getal afdrukt op het scherm.