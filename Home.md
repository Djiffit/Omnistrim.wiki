[![Code Climate](https://codeclimate.com/github/Djiffit/Omnistrim/badges/gpa.svg)](https://codeclimate.com/github/Djiffit/Omnistrim)[![Travis](https://travis-ci.org/Djiffit/Omnistrim.svg?branch=master)](https://travis-ci.org/Djiffit/Omnistrim.svg?branch=master) [![Coverage Status](https://coveralls.io/repos/github/Djiffit/Omnistrim/badge.svg?branch=master)](https://coveralls.io/github/Djiffit/Omnistrim?branch=master)

[Omnistrim](http://omnistrim.herokuapp.com) pyrkii yhdistämään eri videotoistopalveluiden videoita samalle sivustolle, ja tarjoamaan sivun kattavan keskusteluhuoneen, joka myös toimii yksityisviestejen ja eri järjestöjen sisäisten viestien lähettelyyn.

Testitunnukset, joilla tilit linkitetty: 
nimi: Testaaja, salasana: testaaja

Sivustolla on [käyttöohje Lontoon kielellä](http://omnistrim.herokuapp.com/help), mutta päätoiminnallisuudet:
* Käyttäjän luonti/kirjautuminen
* Eri streamien avaaminen
* Eri palveluista tietyn videon löytäminen, vain Twitch toteutettu hakuna jos termiä ei löydy
* Twitch ja Youtube tilin yhdistäminen
* Suosikki toiminnallisuus ja Twitch Seuraa toiminnallisuus toimivat samalla napilla, jos tili on yhdistetty
* Keskustelun viesteistä tallentuu lokit 
* Keskustelu tukee seurojen välistä keskustelua (/lyhennys -viesti-) sekä yksityisviestejä (/w nimi -viesti), kaikkia viestejä voi myös suodattaa tarpeen vaatiessa
* Omia seuroja voi luoda ja olemassaoleviin voi liittyä
* Etusivu näyttää top100 Twitch lähetystä ja mahdollisesti Twitch seuratut kanavat ja tilatut Youtube kanavat, jos tilit on linkitetty 

![Alkuperäinen suunnitelma](https://github.com/Djiffit/Omnistrim/blob/master/dokumentaatio/SuunnitelmaKaavio.png)

[Lopulta datamalli oli tämänsuuntainen](https://github.com/Djiffit/Omnistrim/blob/master/dokumentaatio/erd.pdf)

Automaattinen testaus jäi puuttumaan ainakin autentikoinneista, joiden toiminnallisuus on lähinnä todettu manuaalisesti testaamalla. Myös eri nappuloiden toimintaa ei ole testattu automaattisesti, eikä myöskään viestien ilmestymistä sivulla niitä lähetettäessä. Muuten päätoiminnallisuudet on käyty läpi hyväksymätestien avulla. Vielä kuitenkin bugeja löytyy ainakin ryhmien sivulla chattiin ilmestyy viestit, joiden ei edes pitäisi näkyä kun ei ole ryhmän jäsen ja laatikkokin on aivan vinksallaan. Varmasti on vielä muitakin joita ei vain ole löytynyt.

[Tuntikirjanpito täällä](https://github.com/Djiffit/Omnistrim/blob/master/dokumentaatio/tuntikirjanpito.md) sekä [täällä](https://github.com/Djiffit/Omnistrim/wiki/Tuntikirjanpito)