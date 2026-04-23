
https://www.aqara.com/en/blog/zigbee-vs-thread-vs-matter-whats-the-difference/

https://jyx.jyu.fi/bitstreams/73c10f20-14ab-4888-9644-e1e7ff8e36bd/download

# Zigbee-verkot: taajuudet / kanavat


Zigbee nimellä tunnettu pienitehoinen, lyhyen kantaman radioliikenteen standardi kuuluu _WPAN-standardi_ IEEE 802.15.4 perheeseen.
Sen verkko koostuu kolmesta pääkomponentista: `koordinaattoreista (co-ordinator), reitittimistä (router) ja päätelaitteista (end device).`

Ensimmäiset Zigbee-spesifikaatiot määrittelivät useita erillisiä Zigbee-laiteprofiileja muun muassa kotiautomaatioon, älymittaukseen sekä terveydenhuoltoon. Laitteiden käyttäminen vaatii yleensä yhteensopivan keskittimen 

Zigbee toimii ISM (Industrial, Scientific and Medical) taajuusalueella. Sen käyttö ei vaadi erillistä lupaa.

Zigbee verkkotopologiat 
Kolme eri verkkotopologiaa, jotka ovat tähti, puu ja verkko (mesh)

<img alt="Zigbee" src="https://github.com/user-attachments/assets/7e65be8e-f749-468c-9fcd-93f0e220f31a" />

## Zigbee
| Taajuuskaista (MHz) | Taajuusalue (MHz) | Modulaatiotekniikka| Siirtonopeus(Kbps) | Maa/Alue| Kanavien määrä|
|---|---|---|---|---|---|
868 |   868-868.6 | BPSK | 20 |  Europe | 1
915 | 902-928 | BPSK | 40 | USA and Australia | 1-10, 13 (North America)
2400 | 2400-2483.5 | OQPSK | 250 | Worldwide | 16


# Thread-verkot: taajuudet / kanavat
Thread on IEEE 802.15.4 -standardin päälle rakentuville IoT-laitteille suunniteltu alhaisen virrankulutuksen mesh-pohjainen verkkoprotokolla älykodin laitteille.

Se mahdollistaa laitteiden suoran kommunikoinnin ilman keskitettyä siltaa, mikä vähentää viivettä ja parantaa kattavuutta. Thread-verkko tarvitsee toimiakseen reunareitittimen (kuten Apple TV tai Google Nest), joka yhdistää verkon internetiin.
Threadin kehittäminen on lähtenyt ajatuksesta, että tarvitaan helposti käyttöönotettava, toimintavarma, hyvin skaalautuva, tietoturvallinen sekä täysin IP-pohjainen verkkoteknologia, joka on yhteensopiva minkä tahansa sovelluskerroksen toteutuksen kanssa.

IP-pohjaisuus on yksi Threadin merkittävimmistä eduista verrattaessa sitä muihin alhaisen virrankulutuksen WPAN-teknologioihin.

Thread tukee kahdentyyppisiä laitteita: Full Thread Device (FTD) ja Minimal Thread Device (MTD).

Thread ei ole Zigbeen tapaan uuden standardin määrittelevä teknologia, vaan Threadissa hyödynnetään tunnettuja IEEE- ja IETF (Internet Engineering Task Force) -standardeja.


[thread topology](https://threadgroup.org/BUILT-FOR-IOT/Smart-Home)

## Thread taajuuskaistat
| Keskitaajuus | Taajuusalue | Kaistanleveys| Kanavien määrä | Tiedonsiirtonopeus |
|---|---|---|---|---|
868.3 MHz | 868 - 868.6 MHz | 0.6 MHz | 1  | 250 Kbps
915 MHz | 902 - 928 MHz | 26 MHz | 1-10, 13  | 250 Kbps
2450 MHz | 2400 - 2500 MHz | 100 MHz | 16  | 250 Kbps 


| Käsite | Threadissä? | Selitys |
|---|---|---|
| ISM-kaista    | ✅           | 2.4 GHz radioalue    
| Access Point  | ❌           | Wi-Fi-käsite         
| Edge device   | ✅           | sensorit, lamput     
| Router        | ✅           | mesh-reititys        
| Border Router | ✅           | yhdistää internetiin 
| SSID          | ❌           | vain Wi-Fi   


| Key Factors | Zigbee | Thread |
|---|---|---|
| Operating OSI Layers | Physical & MAC | Physical & MAC
| Interoperability | Limited  to Zigbee-specific devices | Limited  to Thread-specific devices
| Topology | Mesh | Mesh
| Latency | Moderate | Low 
| Security and Authentication | AES-128 encryption, Zigbee Alliance Secure | Built-in support for secure commissioning
| Market Adoption | High – Widely adopted in smart home devices | Growing – Particularly the adoption in IoT
| Scalability | Good | Excellent
| Network and Mesh Management | Centralized coordinator | Self-healing mesh
| Cloud Integration | Optional – Requires additional gateway | Seamless with Native IPv6
| Power Performance for Application Packets | Good | Excellent
| IP Native Integration | None | Yes (IPv6-based protocol)
| Industry Forum Breadth & Size | Large (Zigbee Alliance) | Large (Thread Group)

# Mikä on Matter-standardi

https://www.bosch-smarthome.com/fi/fi/yhteensopivuus/matter-standard/
https://fi.wikipedia.org/wiki/Matter_(standardi)

Matter on isojen teknologia jättien, kuten Applen, Googlen, Amazonin, Samsung SmartThingsin ja Zigbee Alliancen muodostaman Connectivity Standards Alliancen (CSA) kehittämä
Matter-standardi on avoimen lähdekoodin hanke
Tarkoitus: Smart Home ympäristön yhdenmukaistaminen ja yksinkertaistaminen. Matter kehitettiin tätä varten.

Se mahdollistaa eri valmistajien laitteiden välisen viestinnän ja niiden yhdessä käyttämisen älykoti ympäristössä. Matter ei siis ole uusi Smart Home järjestelmä, vaan yhteinen kieli, jolla kaikki Matter yhteensopivat Smart Home laitteet kommunikoivat valmistajasta riippumatta.


yhdessä kehittämä stantardi jolla on tarkoitus hallita älykodin eri laitteita, se luotiin ajatuksella että eri yhtiöiden äly-laitteet voivat toimia useilla eri alustoilla ja useiden laitteiden kanssa

# yleistä

Kytketyt laitteet voivat viestiä keskenään talon sisäisesti ilman yhteyttä pilvipalveluun.

Matterin toiminta perustuu IP-protokollan käyttöön. Matter toimii Wi-Fin, Ethernetin ja mesh-verkkoprotokolla Threadin kautta. Thread on tarkoitettu vähän kaistanleveyttä vaativille laitteille, kuten hehkulamppuille tai antureille, ja Wi-Fi tai Ethernet on tarkoitettu suuremman kaistanleveyden laitteille, kuten suoratoistomediasoittimille ja kameroille. Matter käyttää Bluetooth LE:tä laitteiden asennuksessa

# Matter


https://www.aqara.com/en/blog/zigbee-vs-thread-vs-matter-whats-the-difference/

https://jyx.jyu.fi/bitstreams/73c10f20-14ab-4888-9644-e1e7ff8e36bd/download

# Zigbee-verkot: taajuudet / kanavat


Zigbee nimellä tunnettu pienitehoinen, lyhyen kantaman radioliikenteen standardi kuuluu _WPAN-standardi_ IEEE 802.15.4 perheeseen.
Sen verkko koostuu kolmesta pääkomponentista: `koordinaattoreista (co-ordinator), reitittimistä (router) ja päätelaitteista (end device).`

Ensimmäiset Zigbee-spesifikaatiot määrittelivät useita erillisiä Zigbee-laiteprofiileja muun muassa kotiautomaatioon, älymittaukseen sekä terveydenhuoltoon. Laitteiden käyttäminen vaatii yleensä yhteensopivan keskittimen 

Zigbee toimii ISM (Industrial, Scientific and Medical) taajuusalueella. Sen käyttö ei vaadi erillistä lupaa.

Zigbee verkkotopologiat 
Kolme eri verkkotopologiaa, jotka ovat tähti, puu ja verkko (mesh)

<img alt="Zigbee" src="https://github.com/user-attachments/assets/7e65be8e-f749-468c-9fcd-93f0e220f31a" />

## Zigbee
| Taajuuskaista (MHz) | Taajuusalue (MHz) | Modulaatiotekniikka| Siirtonopeus(Kbps) | Maa/Alue| Kanavien määrä|
|---|---|---|---|---|---|
868 |   868-868.6 | BPSK | 20 |  Europe | 1
915 | 902-928 | BPSK | 40 | USA and Australia | 1-10, 13 (North America)
2400 | 2400-2483.5 | OQPSK | 250 | Worldwide | 16


# Thread-verkot: taajuudet / kanavat
Thread on IEEE 802.15.4 -standardin päälle rakentuville IoT-laitteille suunniteltu alhaisen virrankulutuksen mesh-pohjainen verkkoprotokolla älykodin laitteille.

Se mahdollistaa laitteiden suoran kommunikoinnin ilman keskitettyä siltaa, mikä vähentää viivettä ja parantaa kattavuutta. Thread-verkko tarvitsee toimiakseen reunareitittimen (kuten Apple TV tai Google Nest), joka yhdistää verkon internetiin.
Threadin kehittäminen on lähtenyt ajatuksesta, että tarvitaan helposti käyttöönotettava, toimintavarma, hyvin skaalautuva, tietoturvallinen sekä täysin IP-pohjainen verkkoteknologia, joka on yhteensopiva minkä tahansa sovelluskerroksen toteutuksen kanssa.

IP-pohjaisuus on yksi Threadin merkittävimmistä eduista verrattaessa sitä muihin alhaisen virrankulutuksen WPAN-teknologioihin.

Thread tukee kahdentyyppisiä laitteita: Full Thread Device (FTD) ja Minimal Thread Device (MTD).

Thread ei ole Zigbeen tapaan uuden standardin määrittelevä teknologia, vaan Threadissa hyödynnetään tunnettuja IEEE- ja IETF (Internet Engineering Task Force) -standardeja.


[thread topology](https://threadgroup.org/BUILT-FOR-IOT/Smart-Home)

## Thread taajuuskaistat
| Keskitaajuus | Taajuusalue | Kaistanleveys| Kanavien määrä | Tiedonsiirtonopeus |
|---|---|---|---|---|
868.3 MHz | 868 - 868.6 MHz | 0.6 MHz | 1  | 250 Kbps
915 MHz | 902 - 928 MHz | 26 MHz | 1-10, 13  | 250 Kbps
2450 MHz | 2400 - 2500 MHz | 100 MHz | 16  | 250 Kbps 


| Käsite | Threadissä? | Selitys |
|---|---|---|
| ISM-kaista    | ✅           | 2.4 GHz radioalue    
| Access Point  | ❌           | Wi-Fi-käsite         
| Edge device   | ✅           | sensorit, lamput     
| Router        | ✅           | mesh-reititys        
| Border Router | ✅           | yhdistää internetiin 
| SSID          | ❌           | vain Wi-Fi   


| Key Factors | Zigbee | Thread |
|---|---|---|
| Operating OSI Layers | Physical & MAC | Physical & MAC
| Interoperability | Limited  to Zigbee-specific devices | Limited  to Thread-specific devices
| Topology | Mesh | Mesh
| Latency | Moderate | Low 
| Security and Authentication | AES-128 encryption, Zigbee Alliance Secure | Built-in support for secure commissioning
| Market Adoption | High – Widely adopted in smart home devices | Growing – Particularly the adoption in IoT
| Scalability | Good | Excellent
| Network and Mesh Management | Centralized coordinator | Self-healing mesh
| Cloud Integration | Optional – Requires additional gateway | Seamless with Native IPv6
| Power Performance for Application Packets | Good | Excellent
| IP Native Integration | None | Yes (IPv6-based protocol)
| Industry Forum Breadth & Size | Large (Zigbee Alliance) | Large (Thread Group)

# Mikä on Matter-standardi

https://www.bosch-smarthome.com/fi/fi/yhteensopivuus/matter-standard/
https://fi.wikipedia.org/wiki/Matter_(standardi)

Matter on isojen teknologia jättien, kuten Applen, Googlen, Amazonin, Samsung SmartThingsin ja Zigbee Alliancen muodostaman Connectivity Standards Alliancen (CSA) kehittämä
Matter-standardi on avoimen lähdekoodin hanke
Tarkoitus: Smart Home ympäristön yhdenmukaistaminen ja yksinkertaistaminen. Matter kehitettiin tätä varten.

Se mahdollistaa eri valmistajien laitteiden välisen viestinnän ja niiden yhdessä käyttämisen älykoti ympäristössä. Matter ei siis ole uusi Smart Home järjestelmä, vaan yhteinen kieli, jolla kaikki Matter yhteensopivat Smart Home laitteet kommunikoivat valmistajasta riippumatta.


yhdessä kehittämä stantardi jolla on tarkoitus hallita älykodin eri laitteita, se luotiin ajatuksella että eri yhtiöiden äly-laitteet voivat toimia useilla eri alustoilla ja useiden laitteiden kanssa

# yleistä

Kytketyt laitteet voivat viestiä keskenään talon sisäisesti ilman yhteyttä pilvipalveluun.

Matterin toiminta perustuu IP-protokollan käyttöön. Matter toimii Wi-Fin, Ethernetin ja mesh-verkkoprotokolla Threadin kautta. Thread on tarkoitettu vähän kaistanleveyttä vaativille laitteille, kuten hehkulamppuille tai antureille, ja Wi-Fi tai Ethernet on tarkoitettu suuremman kaistanleveyden laitteille, kuten suoratoistomediasoittimille ja kameroille. Matter käyttää Bluetooth LE:tä laitteiden asennuksessa
