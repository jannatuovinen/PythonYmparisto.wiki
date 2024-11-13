# Näytteenottosovelluksen suunnittelu ja toteutus

Tässä harjoituksessa luodaan sovellus, jonka avulla lääkäri voi kirjoittaa lähetteen laboratoriotutkimukseen. Laboratoriohoitaja taas käyttää sovellusta asiakkaan tietojen hakemiseen ja näytepakkausten viivakoodietikettien tulostamiseen.

## Sovelluksen ohjelmointi
Sovellus toteutetaan **Python**-ohjelmointikielellä. Tietokantana, johon asiakkaan ja tutkimuksen tiedot tallennetaan, toimii **PostgreSQL**-palvelin. Käyttöliittymä toteutetaan **Qt**:n työkaluilla. Sovelluksen moduulien nimet ja käyttötarkoitukset ilmenevät seuraavasta taulukosta:

| Moduulin nimi | Käyttötarkoitus | 
|---|---|
main.py | Sovelluksen pääohjelma
labra.ui | Käyttöliittymän pääikkuna
barcode.py | Code128B viivakoodien tarkistus ja muodostaminen
identityCheck2.py | Henkilötunnuksen tarkistus ja iän laskenta
sound.py | Sovelluksen äänet
dataBase.py | Tietokantayhteydet

![Nimetön kaavio drawio](https://github.com/user-attachments/assets/a35cf896-819d-4656-b7cc-f015c6d2dcb5)

_Kuvassa sovelluksen riippuvuusmalli. PyQT6-kirjasto on korvattu lopullisessa versiossa **PySide6**-kirjastolla._

## Tarvittavat kirjastot
Sovellus käyttää sekä Pythonin sisäisiä kirjastoja, että erikseen ladattavia ulkoisia kirjastoja. Tärkeimmät ulkoiset kirjastot ovat `PySide6`

> :reminder_ribbon: Muista aina, kun lisäät ulkoisen kirjaston `pip install`-komennolla, päivittää myös `requirements,txt` tiedosto komennolla `pip freeze` > requirements,txt.

# Dokumentaatio ja muut lähteet

Seuraavassa taulukossa on joitakin sivustoja ja repositorioita, joista löytyy tietoa käytettävistä työkaluista

| Linkki | Sisältö |
|---|---|
https://wiki.qt.io/Qt_for_Python | PySide6:n viralliset Wiki-sivut




