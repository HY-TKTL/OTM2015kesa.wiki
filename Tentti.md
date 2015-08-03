##Ohjelmistotekniikan menetelmät Kesä 2014, tentti 01.09.2014

Vastaa tehtäviin 1, 2 ja 3 erillisille konsepteille. Kirjoita jokaiseen palauttamaasi konseptiin
kurssin nimi, kokeen päivämäärä, nimi ja opiskelijanumero.

Kokeessa saa olla mukana yksi (1) käsinkirjoitettu A4-kokoinen paperi muistiinpanoja.

Vastaukset palautetaan tehtäväkohtaisiin pinoihin. Vaikka jättäisit johonkin tehtävään
vastaamatta, tulee vastauspaperi siinäkin tapauksessa palauttaa.

### 1. (6p) 
Kirjoita molemmista kohdista noin yhden sivun mittainen essee, jossa selität termien merkityksen ja niiden suhteen toisiinsa. Kirjoita kokonaisia hyvin muotoiltuja lauseita, pelkillä ranskalaisilla viivoilla ei pisteitä ole luvassa.

a) Koodihaju, tekninen velka ja refaktorointi

b) Ohjelmiston kehitysvaiheet ja kuhunkin liittyvät UML-kaaviot



### 2. (9p)  Luokka- ja sekvenssikaavioita.

a) (3p) Bussit, ratikat ja junat ovat joukkoliikennevälineitä. Jokaisella joukkoliikennevälineellä on kuljettaja. Jokaisella joukkoliikennevälineellä on myös vaihteleva määrä matkakortinlukulaitteita, bussissa 1, ratikassa 3-5 ja junassa 2-12. Junissa on myös vähintään yksi konduktööri. Lipuntarkastajat käyvät joukkoliikennevälineissä tarkastamassa lippuja. Lipuntarkastaja, kuljettaja ja konduktööri ovat kaikki henkilökunnan jäseniä.
Mallinna tilanne luokkakaaviona.

b) (2+4p) Tehtäväpaperin lopusta löytyy katkelma Java-koodia. Takaisinmallinna koodi luokka- ja sekvenssikaaviona.

Piirrä sekvenssikaavioon kaikki pääohjelman aiheuttama toiminta rivin “Mittari mittari3 = new Mittari(viemari);” jälkeen. Voit siis olettaa että viemari ja mittarit 2-3 ovat jo olemassa. Tärkeintä kaaviossa on metodikutsujen seuranta, ei virtaavan veden määrän seuranta. HUOM: super tarkoittaa viittausta yläluokan metodiin.

Luokkakaavioon ei tarvitse merkitä metodeja eikä oliomuuttujia. Muista kuitenkin merkitä yhteyksien laatu, osallistumisrajoitteet ja suunnat tarkasti.

### 3 (9p) 

Tietojenkäsittelytieteenlaitos haluaa palautusautomaatti -verkkopalvelun, johon voidaan palauttaa mm. laskuharjoitustehtäviä. Järjestelmässä on kursseja (“Ohjelmistotekniikan menetelmät”), joilla on toteutuksia (“OTM, kesä 2014”). Kuhunkin kurssitoteutukseen kuuluu vaihteleva määrä tehtäväsarjoja (esim. “laskari 1”), joilla on viimeinen palautushetki eli deadline. Tehtäväsarjat koostuvat tehtävistä, joista tunnetaan ainakin tehtävänanto ja joskus myös mallivastaus. 

Opiskelijan kirjauduttua järjestelmään hän näkee listauksen niistä kurssitoteutuksista joille hän on ilmoittautunut. Valitsemalla kurssitoteutuksen, hän saa eteensä listan sen tehtävistä, tehtäväsarjoihin ryhmiteltyinä. Klikkaamalla tehtävää opiskelija näkee tehtävänannon sekä tekstikentän johon hän voi kirjoittaa vastauksensa. Painamalla “lähetä” -nappia opiskelija lähettää tekemänsä vastauksen järjestelmään, joka tallentaa sen. Mikäli opiskelija huomaa myöhemmin tehneensä virheen, voi hän palauttaa (ennen deadlinea) uuden vastauksen. Tämä myöhempi palautus ylikirjoittaa järjestelmässä oppilaan aiemmat vastaukset tämän tehtävän osalta.

Yliopiston johtosääntö sekä laki vaativat, että kullakin kurssitoteutuksella on vastuuopettaja. Vastuuopettaja voi lisätä, muokata ja poistaa tehtäviä ja tehtäväsarjoja. Vastuuopettaja voi myös katsoa kurssin oppilaiden vastauksia. Lisäksi käytännön syistä kurssitoteutuksilla on usein assistentteja, jotka käyvät deadlinen jälkeen tehtäviin liittyvät vastaukset läpi ja tekevät niille tarvittavat hallinnolliset toimet. Assistentit eivät voi muokata/poistaa kurssitoteutukset, sen tehtäviä tai tehtäväsarjoja. Vastuuopettaja voi lisätä ja poistaa kurssitoteutuskohtaisia assistentti-rooleja käyttäjille omien kurssitoteutuksiensa osalta.
    
Järjestelmän hyödyllisyyden kannalta on kriittistä, että sama käyttäjä voi olla eri roolissa eri kursseilla. Esimerkiksi joku opinnoissaan pidemmälle edennyt saattaa olla vastuuopettajana kurssilla Ohjelmistotekniikan menetelmät, assistenttina kurssilla Ohjelmistotuotanto ja opiskelijana kurssilla Ohjelmistoprojektien johtaminen ja ryhmädynamiikka.

Laitoksella on myös visio tulevaisuudesta, jossa järjestelmään lisättäisiin esimerkiksi opintovastaavana toimiva käyttäjä, joka voi luoda kursseja sekä kurssitoteutuksia ja asettaa niille vastuuopettajia. Opintovastaava saattaa myös olla jonkun kurssin opettaja! Tässä tehtävässä sinun ei tarvitse esittää opintovastaavaa tai hänen käyttötapauksiaan millään tavalla. Pyri kuitenkin mahdollisuuksien mukaan ottamaan tämä tuleva laajennustarve huomioon järjestelmää suunnitellessasi. 

a) (4p) Laadi kuvatusta tietojärjestelmästä karkean tason käyttötapausmalli, eli etsi käyttäjät ja käyttötapaukset. Määrittele kunkin käyttötapauksen kulku lyhyesti (maksimissaan rivi per käyttötapaus) tekstinä. Mainitse myös jokaisen käyttötapauksen yhteydessä siihen liittyvät käyttäjät sekä esiehdot. Piirrä myös käyttötapauskaavio.

b) (1p) Kuvaa yksi käyttötapauksista tarkemmalla tasolla, ns. Cockburnin käyttötapauspohjan tai luentomonisteen tekstuaalisten kuvausten tyyliin.

c) (4p) Laadi järjestelmän kuvauksen perusteella määrittelyvaiheen (eli kohdealueen) luokkakaavio. Merkitse yhteyksiin kytkentärajoitteet ja nimeä yhteydet ja yhteysroolit tarvittaessa. Ilmeisimmät attribuutit luokille kannattaa merkitä. Muista, että toiminnallisuutta ei kannata määrittelyvaiheen luokkamalliin laittaa!

####Tehtävään 2 (b) liittyvä ohjelmakoodi:

```
public class Main {

    public static void main(String[] args) {
        Viemari viemari = new Viemari();

        Mittari mittari2 = new Mittari(viemari);
        Mittari mittari3 = new Mittari(viemari);

        Haarauma haarauma2 = new Haarauma();
        haarauma2.lisaaHaaraan(mittari3);
        haarauma2.lisaaHaaraan(viemari);

        Haarauma haarauma1 = new Haarauma();
        haarauma1.lisaaHaaraan(mittari2);
        haarauma1.lisaaHaaraan(haarauma2);

        Mittari mittari1 = new Mittari(haarauma1);

        Putki lahde1 = new Putki(mittari1);

        lahde1.lisaaVirtausta(40.0);

        System.out.println("Mittari 2: " + mittari2.haeVirtaus());
        System.out.println("Mittari 3: " + mittari3.haeVirtaus());
    }  
}
```

```
public interface PutkistonOsa {

    void lisaaVirtausta(double virtaus);
}
```

```
import java.util.ArrayList;

public class Haarauma implements PutkistonOsa {

    private ArrayList<PutkistonOsa> osat;

    public Haarauma() {
        this.osat = new ArrayList();
    }
    
    public void lisaaHaaraan(PutkistonOsa osa){
        osat.add(osa);
    }
    
    @Override
    public void lisaaVirtausta(double virtaus) {
        double lisattavaVirtaus = virtaus / osat.size();
        for (PutkistonOsa putkistonOsa : osat) {
            putkistonOsa.lisaaVirtausta(lisattavaVirtaus);
        }
    }
}
```

```
public class Mittari extends Putki implements PutkistonOsa{

    private double kokonaisVirtaus = 0;

    public Mittari(PutkistonOsa osa) {
        super(osa);
    }

    @Override
    public void lisaaVirtausta(double virtaus) {
        teeMittaus(virtaus);
        super.lisaaVirtausta(virtaus);
    }
    
    public void teeMittaus(double virtaus){
        this.kokonaisVirtaus += virtaus;
    }

    public double haeVirtaus() {
        return kokonaisVirtaus;
    }
}
```

```
public class Putki implements PutkistonOsa {

    private PutkistonOsa osa;

    public Putki(PutkistonOsa osa) {
        this.osa = osa;
    }

    @Override
    public void lisaaVirtausta(double virtaus) {
        osa.lisaaVirtausta(virtaus);
    }
}
```

```
public class Viemari implements PutkistonOsa {

    @Override
    public void lisaaVirtausta(double virtaus) {
    }
}
```