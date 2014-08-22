#Tehtävät 1-6

[Linkki (pdf)](http://www.cs.helsinki.fi/u/ljleppan/otm-mallit/malli5.pdf)

#Tehtävä 7

![Kuva](http://www.cs.helsinki.fi/u/mluukkai/otm2012/map.png)

[HashMap](http://docs.oracle.com/javase/8/docs/api/java/util/HashMap.html), [TreeMap](http://docs.oracle.com/javase/8/docs/api/java/util/TreeMap.html) ja [EnumMap](http://docs.oracle.com/javase/8/docs/api/java/util/EnumMap.html) toteuttavat siis rajapinnan [Map](http://docs.oracle.com/javase/8/docs/api/java/util/Map.html) koska abstrakti yliluokka [AbstractMap](http://docs.oracle.com/javase/8/docs/api/java/util/AbstractMap.html) toteuttaa sen. Luokat toteuttavat myös kuvaan merkitsemättömät rajapinnat [Serializable](http://docs.oracle.com/javase/8/docs/api/java/io/Serializable.html) ja [Cloneable](http://docs.oracle.com/javase/8/docs/api/java/lang/Cloneable.html). 

Rajapinta Map määrittelee "mappien" toiminnallisuuden, eli kaikki tallettavat avain-arvo-pareja, ja mahdollistavat mm. avainten sekä arvojen läpikäynnin.

Kaikki mapit eroavat huomattavasti sisäiseltä toteutukseltaan. Tehokkain kaikista on EnumMap, mutta se on myös rajoitetuin, avainten on oltava Enumeja. HashMap on keskimääräisissä tapauksissa hieman nopeampi kuin TreeMap. TreeMapin etuna on se, että avain-arvoparit tallentuvat treemapin sisälle avainten mukaan järjestettynä. Järjestys taas määrittyy avaimena olevan luokan luonnollisen järjestyksen, eli compareTo-metodin mukaan ellei treemapin konstruktorissa anneta erilaista järjestyskriteerioa.