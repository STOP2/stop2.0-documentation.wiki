- Kehitetään sovellus jolla voi pyytää bussia pysähtymään halutulla pysäkillä
    - Aluksi toimii GPS:llä, myöhemmin mahdollisesti iBeacon-lähettimillä
- Kuljettajan päätelaite projekti on kesken, ei pysty vielä kehittämään
    - Ehkä myöhemmin voidaan kokeilla testibussissa
- Kuljettajan käyttöliittymä on HTML5 sovellus
    - Tieto siitä kuinka moni on nousemassa/jäämässä voisi olla hyödyllinen
- Tarvitsee keksiä tapa estää järjestelmän spämmääminen pysähtymis-pyynnöillä
    - HSL kortteihin liittyvä OAuth-todennus 

    - [Google Eddystone](https://github.com/google/eddystone) (proof of presence)
- HSL alkanut käyttämään Docker-containereita deployauksessa
- Mobiilikäyttöliittymää voisi tehdä Reittioppaan avoimen lähdekoodin päälle
- Lähimmät pysäkit haetaan GPS:llä
    - GPS:ssä tarkkuus voi olla ongelma

    - Haetaan lähimmät pysäkit ja käyttäjä valitsee oikean?

    - Bussissa voi käyttää bussin paikannusta HSL:n rajapintojen kautta
- Mahdollisia käyttäjiä rajoittuneet ihmiset, turistit, lapset, kuljettajat
    - Bussi voi pysähtyä pidemmäksi aikaa tarvittaessa
    - Kuljettaja kuittaa ottaneensa matkustajat kyytiin?
- Kerätään tilastoja sovelluksen käytöstä
- Vuoden sisällä kaikissa busseissa iBeacon-lähettimet
- "Melkein" reaaliaikaisessa tiedonsiirrossa käyttäjän laitteen, backendin ja kuljettajan laitteen välillä voi tulla ongelmia
    - Jotkut yhteyksistä kannattaa tehdä MQTT:llä