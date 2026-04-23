# Kuuluvuuden arviointi

Erilaiset seinä- katto ja lattiarakenteet vaikuttavat langattomien verkkojen signaalin etenemiseen. Päästääntönä voi pitää sitä, että korkeampaa taajuutta käyttävien järjestelmien kuuluvuus heikkenee nopeammin kuin vastaavaa lähetystehoa käyttävä matalampitaajuinen signaali. Kuuluvuutta huonontavat seuraavat asiat:

* Vaimeneminen: signaalin teho laskee etäisyyden ja välissä olevien esteiden vaikutuksesta
* Heijastuminen: signaali heijastuu johtavista ja puolijohtavista pinnoista
* Sironta: signaali jakautuu useisiin "haaroihin" törmätessään tiettyihin seinämateriaaleihin ja rakenteisiin
* Interferenssi: signaaliin sekoittuu muita samalla taajuudella toimivia signaaleja, joskus signaali sekoittuu myös omien heijastustensa kanssa

2,4 GHz-taajuudella toimivien tukiasemien kanssa voi käyttää seuraavan taulukon arvoja:

| Materiaali | Vaimennus (dB)
| --- | --- |
Kerros (lattia + sisäkatto) | 30
Tiiliseinä, jossa ikkunoita | 2
Ikkunaton tiiliseinä | 3
Kevytbetoniharkkoseinä | 4
Muut seinämateriaalit | 6
Metalliovet | 12 

Laskentakaava 2,4 GHz yhteyden vaimennukselle:

40 + 20 log e + ak + bs

_e = etäisyys tukiasemaan_
_a = kerrosten määrä_
_k = kerroksen aiheuttama vaimennus (30 dB)_
_b = välissä olevien seinien määrä_
_s = seinän vaimennus, esim. 6dB_

Vaimennus ilmoitetaan negatiivisena lukuna ja vahvistus positiivisena. Tästä syystä mittausohjelma yleensä antavat arvoksi esim -70 db.