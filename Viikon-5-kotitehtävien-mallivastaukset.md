#Tehtävät 1-6

[Linkki (pdf)](http://www.cs.helsinki.fi/u/ljleppan/otm-mallit/malli5.pdf)

#Tehtävä 7

![Kuva](http://www.cs.helsinki.fi/u/mluukkai/otm2012/map.png)

"HashMap":http://docs.oracle.com/javase/6/docs/api/java/util/HashMap.html, "TreeMap":http://docs.oracle.com/javase/6/docs/api/java/util/TreeMap.html ja "EnumMap":http://docs.oracle.com/javase/6/docs/api/java/util/EnumMap.html toteuttavat siis rajapinnan Map koska abstrakti yliluokka AbstractMap toteuttaa sen. Luokat toteuttavat myös kuvaan merkitsemättömät rajapinnat Serializable ja Cloneable. 

Rajapinta "Map":https://github.com/mluukkai/OTM2012/wiki/viikon-5-teht%C3%A4v%C3%A4n-7-esimerkkiratkaisu määrittelee "mappien" toiminnallisuuden, eli kaikki tallettavat avain-arvo-pareja, ja mahdollistavat mm. avainten sekä arvojen läpikäynnin.

Kaikki mapit eroavat huomattavasti sisäiseltä toteutukseltaan. Tehokkain kaikista on EnumMap, mutta se on myös rajoitetuin, avainten on oltava Enumeja. HashMap on keskimääräisissä tapauksissa hieman nopeampi kuin TreeMap. TreeMapin etuna on se, että avain-arvoparit tallentuvat treemapin sisälle avainten mukaan järjestettynä. Järjestys taas määrittyy avaimena olevan luokan luonnollisen järjestyksen, eli compareTo-metodin mukaan ellei treemapin konstruktorissa anneta erilaista järjestyskriteerioa.