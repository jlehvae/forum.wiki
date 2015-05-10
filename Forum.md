## Käyttötarkoitus

Sivuston tarkoitus on toimia kommunikointivälineenä sitä käyttäville käyttäjille.

Sivustolla voi aloittaa uusia keskusteluita. Keskusteluihin voi lähettää viestejä. Viesteistä voi tykätä tai niitä voi vihata. Viestien tykkäyksistä ja vihauksista muut käyttäjät voivat päätellä onko viesti ollut muiden mielestä asiallinen.

## Käyttöohje

Sovelluksen käyttäjä voi olla joko kirjautunut tai kirjautumaton. Palveluun voi kirjautua sivun ylälaidasta löytyvän linkin "Sign in with Github" kautta. Kirjautuminen vaatii tunnuksen Githubiin.

### Kirjautumaton käyttäjä

Kirjautumattomalle käyttäjälle etusivu näyttää tältä:

![](https://github.com/jlehvae/forum/blob/master/frontpage.png)

Etusivulla on kaikki palvelusta löytyvät keskustelut listattuna. Ylimpänä listalla ovat viimeksi aktiivisina olleet keskustelut. Keskustelun otsikkoa (kuvassa "Demoefekti") painamalla pääsee lukemaan keskustelun viestejä. Keskustelun yhteydessä ilmoitetaan myös kuinka monta viestiä keskusteluun on lisätty (kuvassa "2 messages"), aikaleima milloin keskustelu on luotu, keskustelun aloittaja sekä keskustelun ensimmäinen viesti, jos keskustelussa on enemmän kuin nolla viestiä.

Keskustelun otsikkoa painamalla avautuu yksittäisen keskustelun sivu:

![](https://github.com/jlehvae/forum/blob/master/discussion.png)

Keskustelun sivulla näkyy keskustelun otsikko / aihe sivun ylälaidassa. Tämän alta löytyy kaikki keskusteluun lähetetyt viestit. Jokaisen viestin yhteydessä näytetään viestin kirjoittaneen käyttäjän avatar (sama kuin käyttäjän Githubissa oleva avatar) ja nimi, sekä tieto milloin viesti on lähetetty. Jokaiselta viestiltä löytyy myös tykkäyksiä. Tykkäys voi olla joko positiivinen (vihreässä laatikossa oleva numero) tai negatiivinen (punaisessa laatikossa oleva numero). Viestit on listattu siten, että vanhin viesti on ylimpänä ja uusin viesti alimpana.

### Kirjautunut käyttäjä

Kun käyttäjä kirjautuu palveluun, avautuu hänelle mahdollisuus aloittaa uusia keskusteluita. Tämä tapahtuu sivun headerista löytyvän pudotusvalikon alta tai etusivulta "New Discussion" -linkin kautta:

![](https://github.com/jlehvae/forum/blob/master/frontpage_signed.png)

Uuden keskustelun luonti on hyvin yksinkertaista. Sitä varten ei tarvitse syöttää kuin keskustelun aihe ja painaa nappia "Create Discussion":

![](https://github.com/jlehvae/forum/blob/master/new_discussion.png)

Keskustelun sivu kirjautuneelle käyttäjälle näyttää lähes samalta kuin kirjautumattomalle käyttäjälle. Pieniä poikkeuksia kuitenkin toiminnallisuudessa ja ulkoasussa löytyy. Kirjautunut käyttäjä voi positiivisia tai negatiivisia tykkäyksiä painamalla tykätä viesteistä. Tämän lisäksi keskustelun viimeisen viestin alta löytyy lomake, jonka avulla kirjautunut käyttäjä voi osallistua keskusteluun lisäämällä siihen uuden viestin:

![](https://github.com/jlehvae/forum/blob/master/discussion_signed.png)

## Datamalli

![](https://github.com/jlehvae/forum/blob/master/datamodel.png)

## Testausperiaate

Sovelluksen testit ajetaan Continuous Integration -periaatteen mukaisesti Travisissa aina, kun GitHubin master branchiin pushataan uusia committeja. Sovellus myös deployataan Herokuun mikäli jokainen testi menee onnistuneesti läpi.

Testien tuloksia voi tarkastella Traviksen kautta build-logista täältä: [jlehvae/forum](https://travis-ci.org/jlehvae/forum)

Testejä on yhteensä 27 kappaletta ja simplecov-gemin raportoima rivikattavuus on 100%.

### Yksikkötestit

Sovelluksesta on yksikkötestattu seuraavat modelit:
* Like
* Post
* Discussion
* User

Nämä neljä modelia ovat sovelluksen kannalta oleellisia komponentteja. Niiden yksikkötestit testaavat, että modelien luominen onnistuu sovelluksen vaatimalla tavalla ja että niitä ei voi luoda muilla tavoilla. Lisäksi testit testaavat, että modeleissa määritellyt validoinnit sekä muutama scope-apumetodi toimivat oikein.

### Funktionaaliset testit

Sovellukselle on kirjoitettu myös funktionaalisia testejä, jotka testaavat Likes-, Posts-, ja Discussions controllerien toimintaa. Testit testaavat seuraavia kirjautuneen käyttäjän toiminnallisuuksia sivustolla:
* Keskustelun luominen
* Uuden viestin lisääminen keskusteluun
* Viesteistä tykkääminen

Käyttäjän kirjautuminen on jätetty testien ulkopuolelle, sillä suurin osa logiikasta tapahtuu omniauth gemin ja GitHubin rajapintojen toimesta. Testejä ajettaessa käyttäjä kirjataan sisään palveluun luomalla uusi käyttäjä (User) ja lisäämällä se rack_sessioon käyttämällä rack_session_access gemiä.