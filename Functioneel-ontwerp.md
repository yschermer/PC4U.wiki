# Functioneel ontwerp
## Wireframes
### Home en Assortiment
![Home en Assortiment](https://i.imgsafe.org/ea786ca.png)

### Detail (meer informatie over het product)
![Detail](https://i.imgsafe.org/e9b970d.png)

### Winkelwagen
![Winkelwagen](https://i.imgsafe.org/eb277ea.png)

### Checkout
![Checkout](https://i.imgsafe.org/e904c7a.png)

## Use-case diagram
![Use-case diagram](http://i64.tinypic.com/f1l85v.jpg)

## Use-case specificaties
### Use-case 1: Webshop
* Naam: Artikelen bestellen
* Actor(en): Bezoeker of klant
* Omschrijving: De bezoeker of klant bestelt een artikel.
* Pre-condities: De bezoeker moet ingelogd zijn als klant.
* Post-condities: De bezoeker heeft een artikel besteld.
* Verloop van proces:
    1. Bezoeker/klant bekijkt één of meerdere artikelen.
    2. Bezoeker/klant voegt één of meerdere artikelen aan zijn/haar winkelwagen toe.
    3. Bezoeker/klant wilt bestellen.
    4. Bezoeker/klant logt in of registreert.
    5. Klant rond de bestelling af.
    6. Klant ontvangt factuur per mail.

* Alternatief verloop van proces: De bezoeker/klant logt of registreert eerst voordat ze het bestellen in willen stappen. ** Bezoeker/klant wordt dan niet verzocht om nogmaals in te loggen of te registreren.**
* Uitzonderingen: Artikel in winkelwagen is niet meer op voorraad. **Klant wordt ingelicht over de uitzondering en kan het artikel nu niet bestellen, de andere artikelen die wel op voorraad zijn echter wel.**

### Use case 2: Beheersysteem
* Naam: Artikelen/categorieën toevoegen, aanpassen, en verwijderen.
* Actor(en): Beheerder
* Omschrijving: De beheerder voegt artikelen/categorieën toe, of verwijderd ze, of past ze aan.
* Pre-condities: De beheerder moet ingelogd zijn.
* Post-condities: De beheerder heeft een artikel of categorie toegevoegd, verwijderd of aangepast.
* Verloop van proces: 
    1. Beheerder logt in.
    2. Beheerder bekijkt het overzicht van artikelen en categorieën.
    3. Beheerder voegt een artikel of categorie toe, verwijderd of past deze aan.
* Alternatief verloop van proces: -
* Uitzonderingen: -

## Activiteitendiagrammen
### Activiteitendiagram van de webshop
![Activiteitendiagram (webshop)](http://i67.tinypic.com/of0ntg.png)

### Activiteitendiagram van de webshop (beheer)
![Activiteitendiagram (webshopbeheer)](http://i65.tinypic.com/qrn98l.png)