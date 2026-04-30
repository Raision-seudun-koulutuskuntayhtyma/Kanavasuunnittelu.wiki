# Tieto- ja viestintätekniikan kerroksen tukiasemat

Tieto- ja viestintätekniikan tiloissa on Rasekon tietoteknisten palveluiden ylläpitämänä tukiasemia, jotka käyttävät sekä 2,4 GHz että 5 GHz-verkkoja. Lisäksi tiloissa on satunnaisesti opiskelijoiden eri projekteihin rakentamia tilapäisiä langattomia verkkoja. Niitä käytettäessä on vältettävä 40 MHz kanavaleveyden käyttämistä interferenssin minimoimiseksi. Seuraavassa piirustuksessa on pysyvästi käytössä olevat tukiasemat sekä niiden käyttämät kanavat:

<img alt="WiFiEK4A2krs" src="https://github.com/Raision-seudun-koulutuskuntayhtyma/Kanavasuunnittelu/blob/main/img/WiFiEK4A2krs.png" />

_Raseko-verkon tukiasemien sijainnit ja kanavat_

Laboratorioverkkoa varten on tarkoitus muodostaa pysyvät tukiasemat, joille on määritelty oma virtuaalinen lähiverkko, josta päästään myös laboratorion lankaverkkoon. Ristiinkytkentätelineet, joihin on sijoitettu osaston kytkimet, ilmenevät seuraavasta piirustuksesta.

![Ristikytkentätelineiden sijainnit](https://github.com/Raision-seudun-koulutuskuntayhtyma/Kanavasuunnittelu/blob/main/img/Ristikykenn%C3%A4tEK4A2krs.png)

_Ristikytkentätelineiden sijainnit_

Suunnitellut uudet tukiasemat sijoitetaan siten, että ne aiheuttavat mahdollisimman vähän interferenssiä aiemmin asennetun pysyvän verkon kanssa. Tukiasemien lähetystehoa rajoitetaan ja kanavat valitaan siten, etteivät ne vaikuta lähitilojen langattomiin verkkoihin

![Laboratorioverkon uudet tukiasemat](https://github.com/Raision-seudun-koulutuskuntayhtyma/Kanavasuunnittelu/blob/main/img/UudetAPTiEK4A2krs.png)

_Laboratorioverkon uudet tukiasemat alennetulla lähetysteholla_

Raseko-verkon tukiasemien lähetystehoja voisi myös laskea tiloissa 206 ja 222 häiriöiden välttämiseksi. Tilojen 203 ja 214 lähetystehoja ei ole tarkoituksenmukaista pienentää, jolloin ne palvelevat kokous- ja HOKS-tilojen käyttäjiä. 

![Muutosten jälkeen](https://github.com/Raision-seudun-koulutuskuntayhtyma/Kanavasuunnittelu/blob/main/img/Tehomuutokset.png)

_Tilanne tehomuutosten jälkeen_

Lähtötilanne lähetystehojen asettamiseksi ilmenee seuraavasta kuvasta. Todelliset tehon tarpeet selviävät vasta paikalla tehtyjen mittausten perusteella. Luokan 219 laboratorioverkon tukiasema voisi todennäköiseti käyttää täyttä lähetystehoa.

![Alustava suunnitelma lähetystehoiksi](https://github.com/Raision-seudun-koulutuskuntayhtyma/Kanavasuunnittelu/blob/main/img/TehosuunnitelmaEK4A2krs.png)

_Alustavat lähetystehoasetukset_