# Kalorilaskuri – loki

Sovellus: https://jokkeek.github.io/kalorilaskuri/
Repo: https://github.com/jokkeek/kalorilaskuri

## 14.12.2026

### Klo 21.48 – Prototyyppi Clauden artifaktina
- Rakennettiin selaimessa toimiva kalorilaskuri yhtenä tiedostona (`index.html`). Käyttöliittymä on suomeksi ja suunniteltu ensisijaisesti mobiiliin.
- Välilehdet:
  - **Päivä**: rengasmittari jäljellä olevista kaloreista, makropalkit (proteiini, hiilihydraatit, rasva), kirjaukset aterioittain ja päivien selaus.
  - **Lisää**: viivakoodin skannaus tai käsin syöttö, haku omista tuotteista ja noin 30 yleisestä ruoasta, uuden tuotteen syöttö käsin.
  - **Paino**: punnitusten kirjaus, painokäyrä sekä muutos 7 päivässä ja alusta.
  - **Tavoite**: profiili (sukupuoli, ikä, pituus, paino, aktiivisuus, tavoite) ja kaloritavoite.
- Kaloritavoitteen kaava: Mifflin–St Jeor -perusaineenvaihdunta × aktiivisuuskerroin (1,2–1,9) ± tavoitteen muutos (−750…+500 kcal). Alaraja on 1 200 kcal naisille ja 1 500 kcal miehille. Oman kcal-tavoitteen voi myös syöttää itse.
- Makrotavoitteet: proteiinia 1,6 g painokiloa kohden, rasvasta 30 % energiasta, loput hiilihydraatteja.
- Julkaistiin Clauden artifaktina "Kalorilaskuri". Siellä tiedot tallentuvat Claude-tilille, ja Claude osaa lukea ravintoarvot pakkauksen kuvasta sekä arvioida annoksen tekstikuvauksesta.
- Rajoitus: artifaktin sivu ei saa käyttää kameraa suoraan eikä hakea tietoja Open Food Factsista. Siellä viivakoodi luetaan otetusta kuvasta.

### Klo 21.57 – Ohjeet oikeaan käyttöön
- Joel totesi, ettei sovellus ole hyödyllinen ilman kunnollista viivakoodin lukua ja tuotetietojen hakua.
- Ratkaisuksi valittiin GitHub Pages: sama `index.html` omassa osoitteessa, jolloin:
  - kamera aukeaa ja lukee viivakoodin videokuvasta jatkuvasti (selaimen BarcodeDetector tai ZXing-kirjasto 0.21.3)
  - tuotteen nimi ja ravintoarvot haetaan Open Food Factsista viivakoodin perusteella.
- Tällä tavalla tiedot tallentuvat puhelimen selaimeen (localStorage-avain `kalorilaskuri.v1`), eivätkä ne siirry laitteelta toiselle.

### Klo 22.06–22.26 – GitHub-repo
- Joel loi julkisen repon `jokkeek/kalorilaskuri`, latasi `index.html`:n ja laittoi GitHub Pagesin päälle (haara `main`, juurikansio).
- Joel yhdisti GitHub-tilinsä Claudeen ja lisäsi repon Claude-projektiin, jotta Claude voi tehdä muutoksia suoraan.
- Tarkistettiin, että repossa on uusin versio ja että Pages on päällä.

### Klo 22.29 – Tavoitepaino ja aika-arvio
- Tavoite-sivulle lisättiin tavoitepaino-kenttä ja kortti, joka näyttää jokaiselle tahdille (noin 0,25, 0,5 tai 0,75 kg viikossa):
  - päivän kalorimäärän
  - keston viikkoina tai kuukausina
  - arvioidun päivän, jolloin tavoite saavutetaan.
- Kortin rivistä voi valita tahdin tavoitteeksi. Jos tavoitepaino on nykyistä suurempi, kortti näyttää painonnousun tahdit.
- Arvio perustuu siihen, että noin 7 700 kcal vastaa kiloa ja että kulutus pysyy samana.
- Paino-sivun käyrään lisättiin tavoiteviiva, ja sivu näyttää, montako kiloa tavoitteeseen on jäljellä.
- Muutos vietiin `main`-haaraan (commit 95864be).

## 18.12.2026
- Joel testasi kameraskannauksen puhelimella GitHub Pages -versiossa: toimii.
- **Varmuuskopio**: Tavoite-sivulla on kortti, jolla tiedot viedään JSON-tiedostoksi (puhelimessa jakovalikon kautta, koneella lataus) ja palautetaan tiedostosta. Tuonti näyttää ensin sisällön ja korvaa tiedot vasta vahvistuksen jälkeen. Päivä-sivu muistuttaa, jos varmuuskopiota ei ole tai edellinen on yli viikon vanha.
- **Nopeampi kirjaaminen**: Lisää-sivun lista näyttää ensin suosikit (tähti), sitten viimeksi käytetyt ja lopuksi yleiset ruoat. +-painike lisää tuotteen samalla määrällä kuin viimeksi, ateria valitaan kellonajan mukaan.
- **Kopiointi**: Päivä-sivulla voi kopioida edellisen päivän yksittäisen aterian tai koko päivän. Kopioinnin voi kumota 15 sekunnin ajan.
- **Päivitykset**: aloitusnäytön kuvakkeesta avattua sovellusta ei voi päivittää iPhonella vetämällä. Sovellus tarkistaa nyt itse, onko uusi versio saatavilla, aina kun se avataan tai tuodaan esiin, ja näyttää silloin Päivitä nyt -palkin. Tavoite-sivulla on Tarkista päivitykset -painike ja versionumero. GitHub Pages pitää sivua välimuistissa noin 10 minuuttia, joten uusi versio näkyy viimeistään sen jälkeen.
- **Ostoskori**: Lisää-sivulla ruoat (lomakkeelta, skannauksesta tai +-painikkeella) menevät nyt koriin, eikä sivu vaihdu Päivä-sivulle. Kori näkyy alareunassa: ruokien määrä ja kalorit, ja avattuna jokaisen ruoan grammat ja ateria muokattavina sekä poisto. Tallenna-painike siirtää kaikki ruoat valitun päivän kirjauksiin ja palaa Päivä-sivulle. Kori säilyy, vaikka sovellus suljettaisiin välillä. (Versio 2026-12-18.4)
- **Ateriakohtaiset tavoitteet** (versio 2026-12-18.5):
  - Tavoite-sivulla on Ateriarytmi-kortti. Jokaisen aterian voi ottaa käyttöön tai poistaa ja säätää sen osuutta 5 %:n askelin. Oletusjako on aamiainen 25, lounas 30, päivällinen 30, iltapala 10 ja välipalat 5 %. Jos osuudet eivät ole yhteensä 100 %, ne skaalataan automaattisesti.
  - Pois jätetyn tai tänään ohitetun aterian osuus jaetaan muille aterioille samassa suhteessa.
  - Tavoitteet mukautuvat: kun ateriaan on kirjattu ruokaa, se lasketaan syödyksi. Jäljellä olevat kalorit ja makrot jaetaan syömättömille aterioille niiden osuuksien suhteessa.
  - Päivä-sivulla jokainen ateria on oma korttinsa (syöty / tavoite kcal ja edistymispalkki). Avattuna kortti näyttää makrot aterian tavoitetta vasten, ruoat makroineen, painikkeen ruoan lisäämiseen juuri sille aterialle sekä Ohita tänään -valinnan.
- **Ulkoasu** (versio 2026-12-18.6): Joel vertasi kuutta värivaihtoehtoa ja valitsi C:n "Valkoinen ja minttu". Taustana on valkoinen pohja, ja yläosa ja alapalkki ovat valkoisia ohuen rajaviivan kanssa. Rengasmittari on minttua (#7cc49a) ja pääväri vihreä (#3d9a66). Makropalkit ovat pastellisävyisiä: sininen, keltainen ja korallinpunainen. Painikkeet ovat vaalean mintun sävyisiä, ja kori on valkoinen kortti. Tumma tila on toteutettu samoilla sävyillä.
- **Yläreuna ja ateriakortit** (versio 2026-12-18.7):
  - iPhonen aloitusnäyttösovelluksessa yläreuna näytti sumealta, koska iOS sumentaa tilarivin alla olevan alueen. Sivu käyttää nyt koko näytön alaa (viewport-fit=cover), ja otsikko on siirretty tilarivin ja sumean alueen alapuolelle.
  - Päivä-sivun alareunan Lisää ruoka -painike poistettiin. Jokaisen ateriakortin oikeassa reunassa on nyt +-painike, joka avaa Lisää-sivun valmiiksi kyseiselle aterialle. Kortin muusta kohdasta painaminen avaa ruoat ja makrot kuten ennenkin. Kalorit näkyvät pienemmällä fontilla aterian nimen alla.
- **Korjauskierros** (versio 2026-12-18.8):
  - Arvojen rajat: ikä 13–100 v, pituus 120–230 cm, paino ja tavoitepaino 30–300 kg, oma kcal-tavoite 1 000–6 000. Virheellinen kenttä näkyy punaisena ja sen alla on selitys. Virheellisiä arvoja ei voi tallentaa, eikä laskelma käytä niitä.
  - Päivämäärää painamalla avautuu kalenteri. Päivät, joille on kirjauksia, on merkitty pisteellä, ja tulevia päiviä ei voi valita.
  - Yläreunan tekstit siirrettiin alemmas iPhonen sumeasta alueesta, ja alareunaan lisättiin tilaa, jotta sivun viimeinen sisältö ei jää alapalkin alle.
  - Kameranäkymään lisättiin Taskulamppu-painike. Jos selain ei anna ohjata taskulamppua, sovellus neuvoo käyttämään ohjauskeskuksen taskulamppua.
  - Lisää-sivulla "Syötä uusi tuote käsin" on nyt hakukentän alla ennen listaa. Kun haetaan, listan lopussa on "Lisää 'haku' itse" -painike, ja jos osumia ei ole, painike näkyy heti.
  - Tavoite-sivu jaettiin avattaviin osioihin: Tiedot, Tavoite (tavoitepaino, aktiivisuus, tahti, aika-arviot, oma kcal), Ateriarytmi, Tietojen varmuuskopio ja Päivitykset. Jokaisen osion otsikon alla on lyhyt yhteenveto.
- **Tavoitetyypit, proteiini ja vyötärö** (versio 2026-12-18.9):
  - Sivujen nimet vaihdettiin: Päivä → Päiväkirja ja Tavoite → Profiili.
  - Profiilin Tavoite-osiossa valitaan tavoitetyyppi:

    | Tyyppi | Kalorit | Proteiini | Rasva |
    |---|---|---|---|
    | Laihdutus | −250 / −500 / −750 | 2,0 g/kg | 30 % |
    | Kehonmuokkaus | −250 | 2,2 g/kg | 25 % |
    | Ylläpito | ±0 | 1,6 g/kg | 30 % |
    | Lihaskasvu | +250 / +400 | 2,0 g/kg | 25 % |
    | Painonnousu | +300 / +500 | 1,6 g/kg | 30 % |

    Hiilihydraatit ovat loput kaloreista. Vanhat asetukset muunnetaan automaattisesti: miinus on laihdutus, nolla ylläpito ja plus painonnousu.
  - Proteiinia voi säätää itse 0,1 g/kg:n askelin (0,8–3,5 g/kg), ja automaattisen arvon voi palauttaa. Jos BMI on yli 30, proteiini lasketaan tavoitepainon mukaan, tai jos tavoitepainoa ei ole, painon mukaan, joka vastaa BMI:tä 27.
  - Aika-arvion selitys riippuu suunnasta: laihdutuksessa kulutus pienenee, nousussa kasvaa. Lihaskasvussa kerrotaan lisäksi, että osa painonnoususta on lihasta. Kehonmuokkauksessa aika-arviota ei näytetä, vaan tilalla on vinkki seurata vyötäröä ja voimatasoja. Jos tavoitepaino ja tavoitetyyppi ovat ristiriidassa, sovellus huomauttaa siitä.
  - Paino-sivulla voi kirjata vyötärönympäryksen (40–200 cm) painon kanssa tai yksinään. Listassa näkyvät molemmat, ja yläosassa näkyy viimeisin vyötärö ja muutos alusta.

## Avoimet asiat
- Suomalaisia tuotteita puuttuu Open Food Factsista. Tällainen tuote syötetään kerran käsin, ja sen jälkeen sovellus muistaa sen viivakoodin perusteella.
- GitHub Pages -versiossa tietoja ei voi varmuuskopioida eikä synkronoida laitteiden välillä.
