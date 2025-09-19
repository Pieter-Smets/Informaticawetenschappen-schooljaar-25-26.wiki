# bibliotheken
Binnen de omgeving van Python bestaan er reeds veel voorgemaakte functies die wij als programmeur kunnen gebruiken. Deze noemen we bibliotheken.

Eén van de bekendste bibliotheken en een van de meest gebruikte is de math bibliotheek. Hier zitten allemaal voorgemaakte wiskundige functies in verwerkt die we kunnen aanspreken. Hiervoor moeten we wel nog iets aanpassen in de code van het programma. Om de bibliotheek te kunnen gebruiken moeten we ze eerst importeren. 

    import math 

vanaf nu kunnen we alle functies die zich in deze bibliotheek bevinden gebruiken.

https://docs.python.org/3/library/math.html 

Het programma van pythagoras uit het vorige deel kan er dan ook als volgt uitzien:

    import math
    
    #vraag de twee rechthoekszijden aan de gebruiker als float
    zijde_a = float(input("geef zijde a in: "))
    zijde_b = float(input("geef zijde b in: "))
    
    #bereken de schuine zijde aan de hand van de formule c=V(a²+b²)
    zijde_c = math.sqrt(math.pow(zijde_a,2)+math.pow(zijde_b,2))
    
    print("zijde c is: ", zijde_c)

## oefeningen
### cosinusregel


Schrijf een programma dat de formule van de cosinusregel toepast volgens volgende formule:
`c = V[a²+b² - 2 ab cos(alpha)]`


Maak hiervoor gebruik van de Math-bibliotheek.  De onbekenden vraag je op aan de gebruiker (lengte a, lengte b en hoek alpha ).


### Kinetische energie


Schrijf een programma dat de kinetische energie van een voorwerp berekent. Gebruik hiervoor onderstaande formule.
`Ek=(m*v²)/2`

De onbekenden vraag je op aan de gebruiker (massa m, snelheid v).



### Oppervlakte van een cirkel
Bereken de oppervlakte van een cirkel waarvan de gebruiker de diameter ingeeft. Het getal pi kan je oproepen door gebruik te maken van de volgende functie:

    math.pi

de formule die je nodig hebt is de onderstaande:

`S=1/4*pi*d²`

### Volume Cilinder
bereken het volume van een cilinder waarvan de gebruiker de hoogte en de diameter ingeeft.
de formule die je nodig hebt is de onderstaande:
`S=1/4*pi*d²*h`


### Hoeksnelheid

bereken de hoeksnelheid op basis van een gekende periode (T). Deze vraag je op aan de gebruiker.
`w=2*pi*T^(-1)`