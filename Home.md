# PySide - Työpöytäsovellusten ohjelmointi Pythonilla

Pythonilla voi tehdä työpöytäsovelluksia eri kirjastoilla. Eräs tällainen
kirjasto on PySide, joka mahdollistaa Qt-kirjaston käyttämisen
Python-koodista käsin.

PySiden kotisivut löytyvät osoitteesta:
* https://wiki.qt.io/Qt_for_Python


## Asennus

1. Tee GitHubiin uusi projekti osoitteesta https://github.com valitsemalla "New" (tai suoraan osoitteesta https://github.com/new)
   * Keksi joku kiva nimi projektille, esim. "pysideprojekti"
   * Valitse .gitignore-pohjaksi Python
2. Kloonaa projekti koneellesi valitsemalla vihreä "Code"-nappi ja sieltä "Open with GitHub Destop"
3. Klikkaa GitHub Destopissa "Clone"-nappia
4. Avaa projekti GitHub Desktopista VSCode:een
5. Tee projektiin `main.py` -niminen tiedosto (vielä tyhjä)
6. Asenna virtuaaliympäristö
   * Avaa uusi terminaali
   * Kirjoita komento: `python3 -m venv venv`
7. Aktoivoi virtuaaliympäristö
   * Klikkaa alareunasta sinisestä palkista Python tekstiä ja valitse interpreter pathiksi `.\venv\Scritps\python.exe`
8. Avaa uusi terminaali
   * Tarkista että uusi terminaali aukeaa virtuaaliympäristöön
     - Tämän näkee rivin alussa olevasta `(venv)`-tekstistä
9. Asenna pyside6 virtuaaliympäristöön komennolla: `pip install pyside6`
10. Asenna VSCodeen lisäosa Qt for Python (Shuang Wu)
    * Valitse extensions ikoni vasemmasta reunasta (viides ylhäältä)
    * Etsi "qt python"
    * Klikkaa "Install"
11. Asettele lisäosan UIC-komento uusiksi
    * Klikkaa lisäosan sivulta hammasratasikonia (Uninstall napin oikealla puolella)
    * Valitse Extension Settings
    * Mene kohtaan "Qt For Python › Uic: Args"
    * Klikkaa kynän kuvaa (OK ja Cancel-napit tulevat näkyviin)
    * Vaihda tekstin paikalle:
      * `-o "${workspaceFolder}${pathSeparator}${fileBasenameNoExtension}_ui.py"`

## Käyttöliittymän tekeminen Designer-ohjelmalla

Qt:n mukana tulee käyttöliittymän rakentamiseen tarkoitettu työkalu nimeltä Qt Designer.

Käynnistä Qt Designer kirjoittamalla terminaali-ikkunaan komento `pyside6-designer`
* Huom. pitää olla virtuaaliympäristö aktiivisena. Näet tämän `(venv)`-tekstistä.
* Huom2. Ohjelma jää yleensä VSCoden alle, joten se pitää valita vielä erikseen
  tehtäväpalkista. Vihreä D-ikooni.

Kun olet tehnyt käyttöliittämän Qt Designerilla, niin tallenna se tiedostoon.
Designer asettaa käyttöliittymätiedostolle päätteeksi `.ui`.  Näistä puhutaan siten
nimellä UI-tiedosto.

### VSCode:n asettaminen avaamaan UI-tiedostot

Klikkaa VSCodessa UI-tiedostoa oikealla hiiren napilla ja valitse
"Edit Form (Qt Designer UI File)".
 * VSCode ei löydä Qt Designeria ja kysyy kolme eri valintaa "Set Tool Path" ja "Install ..."
 * Valitse "Set Tool Path"
 * Etsi tiedostoista virtuaaliympäristösi `venv` ja sen alta `Scripts` ja valitse sieltä `pyside6-designer`
