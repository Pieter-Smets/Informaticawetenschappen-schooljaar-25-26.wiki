# Commenting
Om programmacode leesbaar te maken kan je gebruik maken van commentaren. Dit zijn stukken in het programma die niet als code uitgevoerd worden maar enkel bestaan ter ondersteuning van de programmeur. 

Er zijn 2 manieren om commentaar te schrijven. De eerste is enkel een lijn, de andere plaatst een volledige alinea in commentaar.

    # dit is commentaar

    """ dit is ook
    commentaar """

Waar gaan we commentaar gebruiken?

* aanmaken van een variabele

* verklaar wat er in de variabele zal worden bijgehouden

* voor een berekening

* wat wordt er allemaal berekend en welke variabelen worden er gebruikt?

* voor een if/for/while… blok

* wat zijn de voorwaarden van het blok dat je gebruikt? Wanneer zou er wat moeten gebeuren?


      #vraag 2 getallen aan de gebruiker en zet deze meteen om naar een integer
      getal_1 = int(input('geef het eerste getal in: '))
      getal_2 = int(input('geef het tweede getal in: '))

      #ga na welk getal het grootste getal is (getal_1, getal_2)

       if (getal_1>getal_2):
           print(getal_1, ' is groter dan ', getal_2)

       else:
           print(getal_2, ' is groter dan ', getal_1)

# Optelling
Om twee getallen op te tellen in python is het voldoende om de + operator te plaatsen tussen de twee getallen zoals je al kent vanuit wiskunde. Er moet natuurlijk een ruimte worden voorzien waarin het resultaat van deze bewerking wordt opgeslagen. Dit doen we in een variabele. Een programma dat de som van twee getallen berekent, zou er dan als volgt kunnen uitzien:

    getal1 = int(input('voer het eerste getal in : '))
    getal2 = int(input('voer het tweede getal in : '))
    som = getal1 + getal2
    print(som)

Je kan bovenstaande code kopiëren en plakken in de programmeeromgeving om te testen hoe het programma werkt.    

 

# Aftrekking
De aftrekking werkt net hetzelfde als de optelling maar hier wordt het plusteken vervangen door een -. Het programma van hierboven wordt dan:

    getal1 = int(input('voer het eerste getal in : '))
    getal2 = int(input('voer het tweede getal in : '))
    verschil = getal1 - getal2
    print(verschil)

# Vermenigvuldiging
De vermenigvuldiging werkt op dezelfde manier als de voorgaande wiskundige operaties. Het symbool dat hiervoor wordt gebruikt is *. We gebruiken nogmaals hetzelfde voorbeeld om het gebruik van de vermenigvuldiging aan te tonen.

    getal1 = int(input('voer het eerste getal in : '))
    getal2 = int(input('voer het tweede getal in : '))
    product = getal1 * getal2
    print(product)

# Deling
Om een deling te maken van twee getallen maken we gebruik van het ‘/’ symbool. Het programma om twee getallen te delen door elkaar ziet er zo uit:

    getal1 = int(input('voer het eerste getal in : '))
    getal2 = int(input('voer het tweede getal in : '))
    quotient = getal1 / getal2
    print(quotient)

# Gehele Deling
De restdeling of integerdeling of gehele deling geeft als uitkomst een afgerond geheel getal. Als de deling bijvoorbeeld 11/3 is zal de uitkomst 3 zijn. De werkelijke uitkomst van deze deling is 3,66… Door de restdeling te gebruiken zal deze uitkomst naar beneden afgerond worden tot het grootste gehele getal. De integerdeling wordt in Python voorgesteld door ‘//’.In onderstaand voorbeeld wordt de werking hiervan gedemonstreerd.

    getal1 = int(input('voer het eerste getal in : '))
    getal2 = int(input('voer het tweede getal in : '))
    geheel_quotient = getal1 // getal2
    print(geheel_quotient)

# Modulo
Deze bewerking is een aanvulling op de gehele deling. In plaats van het gehele getal te tonen zal nu de rest worden weergegeven van de deling. De modulodeling van 11/3 zal dan 2 zijn. Het symbool dat we hiervoor in Python voor gebruiken is ‘%’. Je kan deze bewerking uittesten aan de hand van onderstaand voorbeeld.

    getal1 = int(input('voer het eerste getal in : '))
    getal2 = int(input('voer het tweede getal in : '))
    rest = getal1 % getal2
    print(rest)

# machtsverheffing
De laatste wiskundige operator die we moeten bespreken is de machtsverheffing. Deze kunnen we niet zoals in de wiskunde ingeven op volgende manier: 32. In plaats daarvan gaan we gebruik maken van het symbool ‘**’. Om 3² in Python typen we als volgt: 3**2. Er bestaat nog een tweede manier om dit te doen, maar dit zal in een volgend hoofdstuk worden behandeld. Aan de hand van volgende programmacode kan je uittesten hoe deze operator werkt.

    grondgetal = int(input('voer het grondgetal in : '))
    exponent = int(input('voer de exponent in : '))
    macht = grondgetal ** exponent
    print(macht)

# Oefeningen
## gemiddelde

Schrijf een programma dat het gemiddelde berekend van 4 getallen die door de gebruiker zijn ingegeven. 

## pythagoras

bereken de lengte van de schuine zijde van een rechthoekige driehoek. Gebruik hiervoor de stelling van pythagoras: a²+b²=c². Een vierkantswortel kan je voorstellen door tot de macht 0.5 te doen

## Geboortejaar

Maak een programma dat de gebruiker vraagt om zijn geboortejaar in te voeren en vervolgens berekent hoe oud hij/zij is. 

vierkantswortel = 4**(0.5) 